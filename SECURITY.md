# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [robots.txt](https://github.com/robots-dot-txt/robots.txt/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A matching bug that says a crawler may visit a page the robots.txt blocks (or the other way round), in a way that could expose private pages or hide public ones.
- Input (a robots.txt file or URL) that makes the parser hang or use excessive memory.
- A way to make the CLI read or write files it shouldn't.

## Important limitation

robots.txt is a request, not access control: bad bots ignore it. Don't rely on it to protect private pages.
`check` and `fetchRobots` fetch URLs you give them; don't point them at internal addresses from a server that accepts URLs from users.
