# Security Policy

## Supported Versions

Label Site Generator v5 is in maintenance mode. **Security fixes are provided until 31 December 2027.** After that date, v5 receives no further updates.

| Version | Supported          |
|---------|--------------------|
| 5.2.x (latest) | ✅ Bugfixes and security fixes until 31 December 2027 |
| < 5.2   | ❌ Please upgrade to the latest 5.2.x |
| 4.x     | ❌ No longer supported |
| 3.x     | ❌ No longer supported |
| 2.x     | ❌ No longer supported |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Instead, please report vulnerabilities privately via one of these methods:

1. **GitHub Security Advisories** (preferred): Go to [Security → Advisories → New draft advisory](https://github.com/falkmerten/label-site-generator/security/advisories/new) on this repository.
2. **Email**: Send details to the repository maintainer with the subject line `[SECURITY] Label Site Generator`.

### What to include

- Description of the vulnerability
- Steps to reproduce
- Affected version(s)
- Potential impact
- Suggested fix (if any)

### Response timeline

- **Acknowledgement**: within 48 hours
- **Initial assessment**: within 7 days
- **Fix release**: as soon as practical, typically within 14 days for critical issues

### What happens next

1. We confirm receipt and assess severity
2. We develop and test a fix on a private branch
3. We release a patched version and publish a security advisory
4. You are credited in the advisory (unless you prefer anonymity)

## Scope

This policy covers the Label Site Generator codebase, including:

- Server-side Node.js code (`src/`, `generate.js`)
- HTML templates (`templates/`)
- Client-side JavaScript rendered into the static site
- Credential handling (`.env` configuration)

Out of scope:

- Third-party APIs (Bandcamp, Spotify, Last.fm, Discogs, etc.)
- Self-hosted newsletter systems (Sendy, Listmonk, Keila) — report to their respective maintainers
- Infrastructure configuration (AWS, Nginx) — these are user-managed

## Security Measures

The project implements the following security practices:

- **HTML sanitization**: All user-generated content (Markdown, news articles, Ghost CMS posts) is sanitized via DOMPurify before rendering
- **Credential isolation**: All API keys and secrets are stored in `.env` (gitignored), never committed
- **Input validation**: Artist/album names normalized via NFD decomposition; slug generation strips non-alphanumeric characters
- **No secrets in page HTML**: API keys stay server-side. Since v5.2.6 the Sendy admin API key is no longer included in the signup form (earlier versions published it — generate a new Sendy API key if you used Sendy before v5.2.6)
- **No subscriber enumeration**: the signup form gives the same reply whether or not an address is already subscribed
- **Newsletter anti-spam**: Triple protection — display:none honeypot field + off-screen honeypot field + JavaScript timing check (3s minimum)
- **Code scanning**: CodeQL analysis runs on every push and pull request to `master`, and weekly
- **Dependencies**: `npm audit` findings are fixed in patch releases
- **No eval/exec**: No dynamic code execution from user input
