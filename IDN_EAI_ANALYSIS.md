# IDN/EAI Compatibility Analysis for Stalwart Mail Server

## Executive Summary

This analysis identifies potential Internationalized Domain Name (IDN) and Email Address Internationalization (EAI, RFC 6530-6532) compatibility issues and enhancement opportunities in the Stalwart Mail Server codebase.

## Current Implementation Status

### What's Working Well

1. **IDN Domain Support**: The codebase has basic IDN domain support using the `idna` crate:
   - `sanitize_domain()` converts Unicode domains to ASCII (Punycode) using `idna::domain_to_ascii()`
   - `to_ascii_domain()` trait method provides similar functionality
   - Tests verify IDN domains like "straß6.de" → "xn--stra6-oqa.de"

2. **SMTPUTF8 Extension Handling**: The server tracks SMTPUTF8 capability:
   - `MAIL_SMTPUTF8` flag is used throughout the SMTP stack
   - Outbound sessions check for UTF-8 capability before sending
   - Spam filter analyzes UTF-8 encoding in headers

3. **Email Sanitization**: `sanitize_email()` function:
   - Converts domain parts to ASCII/Punycode
   - Lowercases both local and domain parts
   - Validates domain structure

## Critical Pitfalls Identified

### 1. **Local Part Unicode Handling (HIGH PRIORITY)**

**Issue**: The current `sanitize_email()` function rejects Unicode characters in the local part:

```rust
// In /workspace/crates/utils/src/lib.rs:262-272
_ => {
    if ch.is_uppercase() {
        for ch in ch.to_lowercase() {
            result.push(ch);
        }
    } else if ch.is_alphanumeric() {
        result.push(ch);
    } else {
        return None;  // ← Rejects Unicode!
    }
}
```

**Impact**: 
- Cannot accept valid EAI addresses like `用户@example.com` or `пользователь@пример.рф`
- Violates RFC 6530-6532 which allows UTF-8 in local parts when SMTPUTF8 is negotiated
- Limits international user adoption

**Recommendation**: 
- When SMTPUTF8 is negotiated, preserve Unicode in local parts
- Store both original UTF-8 and ASCII-normalized versions for comparison
- Implement proper Unicode normalization (NFC/NFKC)

### 2. **Case Folding Issues with Unicode (MEDIUM-HIGH PRIORITY)**

**Issue**: Simple `to_lowercase()` doesn't handle all Unicode case folding correctly:

```rust
// In /workspace/crates/utils/src/lib.rs:162-166
for ch in local.chars() {
    for ch in ch.to_lowercase() {
        address.push(ch);
    }
}
```

**Impact**:
- Some Unicode characters have complex case folding rules (e.g., German ß → ss)
- May cause authentication failures or duplicate account issues
- RFC 6533 recommends Unicode Normalization Form C (NFC)

**Recommendation**:
- Use `unicode_casefold` crate for proper case folding
- Apply NFC normalization before storage/comparison
- Document case sensitivity behavior for international addresses

### 3. **IDNA Standard Compliance (MEDIUM PRIORITY)**

**Issue**: Using `idna::domain_to_ascii()` without specifying IDNA2008 vs IDNA2003:

```rust
// Multiple locations use default idna behavior
idna::domain_to_ascii(domain).ok()?
```

**Impact**:
- IDNA2008 has different validation rules than IDNA2003
- Some domains valid in one standard may be invalid in another
- May cause interoperability issues with other mail systems

**Recommendation**:
- Explicitly use IDNA2008 with UTS46 compatibility processing
- Consider using `idna` crate with specific flags:
  ```rust
  use idna::{Config, Idna};
  let config = Config::default().use_std3_ascii_rules(true);
  let idna = Idna::new(config)?;
  ```

### 4. **Domain Validation After Conversion (MEDIUM PRIORITY)**

**Issue**: Domain validation happens after ASCII conversion:

```rust
// In sanitize_email(), lines 324-334
if domain_is_ascii {
    is_valid_domain(&result[domain_start..]).then_some(result)
} else {
    let domain = idna::domain_to_ascii(&result[domain_start..]).ok()?;
    if !is_valid_domain(&domain) {  // ← Validates Punycode, not Unicode
        return None;
    }
    // ...
}
```

**Impact**:
- May reject valid IDN domains that convert to technically-valid-but-unusual Punycode
- Doesn't catch homograph attacks before conversion
- PSL checking on Punycode may not work as expected

**Recommendation**:
- Validate Unicode domain before conversion
- Check for mixed-script confusables (homograph detection)
- Apply PSL checks to both Unicode and ASCII forms

### 5. **Storage Consistency (MEDIUM PRIORITY)**

**Issue**: Unclear whether addresses are stored in UTF-8 or ASCII form:

```rust
// In /workspace/crates/common/src/auth/mod.rs
pub struct EmailAddress {
    pub local_part: Box<str>,
    pub domain_id: u32,
}
```

**Impact**:
- If stored as ASCII, original UTF-8 form is lost (bad for display)
- If stored as UTF-8, comparison operations need normalization
- May cause issues with IMAP/JMAP search and filtering

**Recommendation**:
- Store both normalized ASCII (for comparison/routing) and UTF-8 (for display)
- Document canonical form used in each storage layer
- Ensure consistent normalization across all entry points

### 6. **Header Encoding for International Addresses (LOW-MEDIUM PRIORITY)**

**Issue**: No visible handling of RFC 2047/5322 header encoding for addresses:

**Impact**:
- When displaying/sending addresses with Unicode, proper encoding is needed
- May cause display issues in email clients
- Could violate RFC 5322 requirements

**Recommendation**:
- Implement proper header encoding for From/To/Cc headers
- Use `mail-auth` crate's encoding capabilities
- Test with various email clients

### 7. **Directory/LDAP Integration (MEDIUM PRIORITY)**

**Issue**: LDAP/SQL directory lookups may not handle Unicode properly:

```rust
// In /workspace/crates/directory/src/backend/sql/lookup.rs
&& let Some(email) = sanitize_email(address)
```

**Impact**:
- Users with Unicode addresses may not be found in directory
- Authentication failures for international users
- Mailing list expansion issues

**Recommendation**:
- Ensure directory queries use normalized forms
- Support UTF-8 in directory schema
- Test LDAP queries with international characters

### 8. **Sieve Filtering with Unicode (LOW-MEDIUM PRIORITY)**

**Issue**: Sieve scripts may not handle Unicode addresses correctly:

**Impact**:
- Filter rules may not match international addresses
- Vacation responders may fail to send to Unicode addresses
- Forwarding rules may break

**Recommendation**:
- Extend Sieve implementation for EAI (RFC 6533)
- Test common Sieve operations with Unicode
- Document Unicode behavior in Sieve scripts

### 9. **JMAP/IMAP Search and Sorting (LOW PRIORITY)**

**Issue**: Search and sort operations on international addresses:

**Impact**:
- Users may not find messages from/to international addresses
- Sorting may not respect locale-specific rules
- Thread matching may fail

**Recommendation**:
- Implement locale-aware sorting
- Support Unicode-aware search
- Consider collation settings per user

### 10. **Error Messages and Logging (LOW PRIORITY)**

**Issue**: Error messages may not display Unicode addresses correctly:

**Impact**:
- Debugging difficult with mangled addresses in logs
- User-facing errors may be confusing
- Security audit trails incomplete

**Recommendation**:
- Log both ASCII and UTF-8 forms where appropriate
- Ensure error messages preserve Unicode
- Implement proper escaping for log safety

## Enhancement Recommendations

### Short-Term (Quick Wins)

1. **Add EAI Configuration Flag**: Allow administrators to enable/disable EAI support
2. **Improve Documentation**: Document current Unicode support limitations
3. **Add Test Cases**: Expand test suite with international addresses
4. **Logging Improvements**: Better Unicode handling in logs

### Medium-Term

1. **Full EAI Support**: Implement RFC 6530-6532 compliance
2. **Unicode Normalization**: Add NFC/NFKC normalization
3. **Homograph Detection**: Prevent confusable domain attacks
4. **Directory Integration**: Ensure full Unicode support in lookups

### Long-Term

1. **Locale-Aware Operations**: Sorting, searching, comparison
2. **Advanced Sieve Extensions**: Full EAI support in scripting
3. **UI/UX Improvements**: Better display of international addresses
4. **Compliance Testing**: Regular testing against IDN/EAI test suites

## Code Locations Requiring Attention

### Critical Files

1. `/workspace/crates/utils/src/lib.rs` - `sanitize_email()`, `sanitize_domain()`
2. `/workspace/crates/common/src/auth/mod.rs` - `EmailAddress` struct
3. `/workspace/crates/smtp/src/inbound/mail.rs` - MAIL FROM handling
4. `/workspace/crates/smtp/src/inbound/rcpt.rs` - RCPT TO handling
5. `/workspace/crates/directory/src/backend/sql/lookup.rs` - Directory lookups

### Supporting Files

6. `/workspace/crates/jmap/src/submission/set.rs` - JMAP submission
7. `/workspace/crates/services/src/task_manager/alarm.rs` - Notifications
8. `/workspace/crates/spam-filter/src/analysis/` - Spam analysis modules

## Testing Recommendations

Create comprehensive test cases for:

1. **Basic IDN Domains**: münchen.de, 例子.com, рф.ru
2. **EAI Local Parts**: 用户@, пользователь@, utilisateur@
3. **Mixed Scripts**: Test confusable detection
4. **Edge Cases**: Zero-width characters, emoji, right-to-left text
5. **Normalization**: NFC vs NFD forms
6. **Interoperability**: Test with other mail servers (Postfix, Exim, Exchange)

## Standards References

- **RFC 6530**: Overview and Framework for Internationalized Email
- **RFC 6531**: SMTP Extension for Internationalized Email
- **RFC 6532**: Internationalized Email Headers
- **RFC 6533**: Internationalized Delivery Status Notifications
- **RFC 5890-5893**: Internationalized Domain Names for Applications (IDNA)
- **UTS #46**: Unicode IDNA Compatibility Processing

## Conclusion

The Stalwart Mail Server has a solid foundation for IDN support but needs enhancements for full EAI compliance. The most critical issue is the rejection of Unicode in local parts, which should be addressed first. A phased approach starting with configuration options and documentation, followed by full EAI implementation, would minimize risk while improving international support.
