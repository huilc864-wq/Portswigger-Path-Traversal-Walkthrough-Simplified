# Path Traversal – PortSwigger Solutions

## Apprentice

### Lab 1: Basic Path Traversal

**Payload:**
```text
../../../etc/passwd
```

**Explanation:**
- `../` moves one directory up.
- Repeating it navigates outside the intended directory.
- `/etc/passwd` is the target Linux file.

---

## Practitioner

### Lab 2: Absolute Path

**Payload:**
```text
/etc/passwd
```

**Explanation:**
- Uses the absolute file path instead of a relative path.
- Attempts to access `/etc/passwd` directly.

### Lab 3: Nested Traversal Sequences

**Payload:**
```text
....//....//....//etc/passwd
```

**Explanation:**
- Uses `....//` instead of the standard `../`.
- Can bypass filters that remove `../` only once.
- After filtering, the remaining sequence can form `../`.

### Lab 4: Double URL Encoding

**Payload:**
```text
..%252f..%252f..%252f/etc/passwd
```

**Explanation:**
- `%252f` is the double-encoded form of `/`.
- First decoding: `%252f` becomes `%2f`.
- Second decoding: `%2f` becomes `/`.
- Can bypass filters that inspect the parameter before the second decoding.

### Lab 5: Absolute Path with Directory Prefix

**Payload:**
```text
/var/www/images/../../../etc/passwd
```

**Explanation:**
- Starts with the expected image directory.
- Uses `../` to navigate backwards through the directory structure.
- Eventually reaches `/etc/passwd`.

### Lab 6: Null Byte Extension Bypass

**Payload:**
```text
../../../etc/passwd%00.png
```

**Explanation:**
- `%00` represents a null byte.
- Historically, some file-handling functions treated the null byte as the end of a filename.
- This could bypass checks that require a `.png` extension.
- This technique depends on the underlying language and runtime. Modern environments generally mitigate this behavior.

---

## Key Takeaways

1. `../` – Moves one directory up.
2. Absolute path – Specifies the complete file path.
3. Nested traversal – Attempts to bypass simple traversal filters.
4. Double encoding – Attempts to bypass filters through multiple decoding stages.
5. Directory prefix – Combines a trusted-looking path with traversal sequences.
6. Null byte – Historically bypassed filename extension restrictions.

**Main Lesson:** Path traversal vulnerabilities occur when applications fail to properly validate and restrict user-controlled file paths.
