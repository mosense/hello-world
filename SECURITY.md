# Security Policy

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability, please follow these steps:

1. **Do NOT** open a public issue
2. Report the vulnerability privately through one of these methods:
   - Use GitHub's Security Advisory feature (preferred)
   - Email the repository maintainers directly
3. Include detailed information:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

## Security Best Practices

### For Contributors

When contributing to this repository, please ensure:

- ❌ **NEVER** commit secrets, API keys, passwords, or credentials
- ❌ **NEVER** hardcode sensitive information in code or documentation
- ✅ **ALWAYS** use environment variables for sensitive data
- ✅ **ALWAYS** add secret files to `.gitignore`
- ✅ **ALWAYS** review your changes before committing to ensure no secrets are included

### Handling Secrets

1. **Environment Variables**: Store all secrets in environment variables
2. **Secret Files**: Ensure `.env` and similar files are in `.gitignore`
3. **Secret Management**: Use proper secret management solutions for production:
   - AWS Secrets Manager
   - Azure Key Vault
   - Google Cloud Secret Manager
   - HashiCorp Vault
   - GitHub Secrets (for CI/CD workflows)

### Before Committing

Run these checks:
```bash
# Check for potential secrets in staged files (basic check)
git diff --cached | grep -i -E "(password|secret|api[_\-]?key|token|private[_\-]?key|access[_\-]?key|auth)"

# Review files that will be committed
git status

# Ensure .env files are not staged
git ls-files --cached | grep -E '\.env'

# For better secret detection, use dedicated tools:
# - git-secrets: https://github.com/awslabs/git-secrets
# - truffleHog: https://github.com/trufflesecurity/trufflehog
# - detect-secrets: https://github.com/Yelp/detect-secrets
```

## Dependency Security

- Keep dependencies up to date
- Regularly check for security advisories
- Use tools like `npm audit`, `pip-audit`, or `snyk` to scan for vulnerabilities

## Supported Versions

Security updates are provided for the latest version of this repository.

| Version | Supported          |
| ------- | ------------------ |
| Latest  | ✅ Yes             |
| Older   | ❌ No              |

## Security Updates

Security patches will be released as soon as possible after a vulnerability is confirmed.
