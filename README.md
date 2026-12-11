# SAST Evidence — DeepDetect AI (Case Study 8)

**TTTN3133 Secure Programming** · Static Application Security Testing evidence for all six flaws.

This repository holds the raw SAST scan output, the custom rules, and screenshots
for each flaw. The full analysis and false-positive triage are in the group report.

## Tools Used
- **Bandit** — Python security linter (flaws 1, 2, 4, 5)
- **Semgrep** — pattern/taint static analyser for Java and custom checks (flaws 3, 5, 6)
- Custom Semgrep rules were written where the free rulesets had no matching rule:
  `sqli-java.yml`, `jwt-python.yml`, `csrf-java.yml`.

## How the scans were run
```bash
# Python (Bandit)
bandit -r . -f html -o bandit_flawN.html

# Java / custom rules (Semgrep)
semgrep --config <rule>.yml . --output semgrep_flawN.txt
# or the community ruleset:
semgrep --config p/python .     # Python
semgrep --config p/java .       # Java
```
All scans reported **0 lines skipped (#nosec)** — no findings were suppressed.

## Summary of Findings

| Flaw | Finding | Tool / Rule | Severity | CWE |
|---|---|---|---|---|
| 1 | pickle.loads() RCE | Bandit B301 | Medium | CWE-502 |
| 1 | Import of pickle | Bandit B403 | Low | CWE-502 |
| 2 | IDOR (no object authz) | Manual review (SAST 0 findings) | High | CWE-639 |
| 3 | SQL injection | Semgrep custom `java-jdbc-sql-injection` | High | CWE-89 |
| 4 | Command injection (shell=True) | Bandit B602 | High | CWE-78 |
| 4 | SSRF (no URL validation) | Manual review | High | CWE-918 |
| 5 | JWT signature not verified | Semgrep custom `python-jwt-verify-disabled` | High | CWE-347 |
| 5 | Hardcoded secret | Bandit B105 | Low | CWE-259 |
| 6 | CSRF bypass (ignoringAntMatchers) | Semgrep custom `spring-csrf-disabled-or-ignored` | High | CWE-352 |

## False Positives (filtered)
- **Flaw 4 — B603 / B607** on the secure code: dismissed. The secure version validates
  the URL (scheme/host allowlist + private-IP block) and calls the tool with a fixed
  argument list and `shell=False`, so no injection is possible.
- **B404** (import subprocess): informational import warning, not a vulnerability.

## Notes
- IDOR (flaw 2) and SSRF (flaw 4) are business-logic weaknesses that automated SAST
  cannot detect; they were found by manual review and the severity was assessed by the team.
- Every secure implementation was re-scanned and produced no exploitable findings.

## Folder Structure
```
flaw1/  bandit_flaw1.html
flaw2/  bandit_flaw2.html (0 findings), note.md
flaw3/  sqli-java.yml, semgrep_flaw3 screenshot/txt
flaw4/  bandit_flaw4.html, semgrep_flaw4.txt
flaw5/  bandit_flaw5.html, jwt-python.yml, semgrep_flaw5 screenshot/txt
flaw6/  csrf-java.yml, semgrep_flaw6 screenshot/txt
```
