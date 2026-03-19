# ⚔ Java & Spring Security Vulnerabilities

> **100 real-world security vulnerabilities** every Java developer should know — with vulnerable code examples and secure fixes, side by side.

🔗 **Live site:** [View on GitHub Pages](https://johnpaul-raphael.github.io/java-spring-security-vulnerabilities)

---

## What's Inside

A fully interactive, single-file reference covering **100 critical Java and Spring security issues** across 6 categories:

| Category | Count | Examples |
|---|---|---|
| 🔴 **Injection** | 20 | SQL Injection, XXE, Log4Shell, SSTI, SpEL, LDAP |
| 🔵 **Auth** | 15 | JWT attacks, CSRF, IDOR, Session Fixation, OAuth2 |
| 🟣 **Crypto** | 15 | Weak hashing, AES/ECB, Insecure deserialization, TLS |
| 🟢 **Config** | 20 | Actuator exposure, Path Traversal, Mass Assignment |
| 🟡 **Data** | 20 | SSRF, PII exposure, BOLA, Persistent XSS |
| 🟠 **DoS** | 10 | ReDoS, Zip Slip, Rate limiting, XML Bomb |

**Severity breakdown:** 32 Critical · 38 High · 22 Medium · 8 Low

---

## Features

- 🔍 **Search** across titles, categories, severity, and description text
- 🎯 **Filter by category** with one click
- 🔽 **Expand/Collapse** individual cards or all at once
- 💡 **Two-line explanation** per vulnerability
- 🔴 **Vulnerable code** and 🟢 **Secure fix** shown side by side
- 📱 **Fully responsive** — works on mobile
- ⚡ **Zero dependencies** — single HTML file, works offline

---

## Usage

### Option 1 — View online
Visit the [GitHub Pages site](https://johnpaul-raphael.github.io/java-spring-security-vulnerabilities).

### Option 2 — Run locally
```bash
git clone https://github.com/johnpaul-raphael/java-spring-security-vulnerabilities.git
cd java-spring-security-vulnerabilities
open index.html   # macOS
# or: xdg-open index.html  (Linux)
# or: start index.html     (Windows)
```

No build step. No npm install. Just open the file.

---

## Vulnerabilities Covered (Sample)

- SQL Injection via string concatenation (PreparedStatement fix)
- JWT `none` algorithm attack
- Log4Shell / JNDI injection (CVE-2021-44228)
- Server-Side Template Injection (SSTI)
- XML External Entity (XXE) injection
- Spring Actuator endpoints exposed
- Insecure Java object deserialization
- AES/ECB mode encryption
- Zip Slip archive traversal
- SSRF via user-supplied URLs
- Broken Object Level Authorization (BOLA/IDOR)
- Jackson default typing gadget chain
- Password reset token prediction
- GraphQL query depth attacks
- ...and 86 more

---

## Contributing

Contributions welcome! To add a vulnerability or fix:

1. Fork the repo
2. Edit `index.html` — find the `VULNS` JSON array in the `<script type="application/json">` block
3. Add your entry following the existing format:
```json
{
  "id": 101,
  "t": "Vulnerability title",
  "c": "Injection",
  "s": "High",
  "d": "Two-line explanation of the vulnerability and the fix.",
  "bad": "// vulnerable code here",
  "fix": "// secure fix here"
}
```
4. Open a Pull Request

Categories: `Injection` · `Auth` · `Crypto` · `Config` · `Data` · `DoS`  
Severity: `Critical` · `High` · `Medium` · `Low`

---

## References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE/MITRE](https://cwe.mitre.org/)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [NIST Guidelines](https://www.nist.gov/cyberframework)

---

## License

MIT License — free to use, share, and build upon.

---

<p align="center">
  Made for the Java security community · Star ⭐ if you find it useful
</p>
