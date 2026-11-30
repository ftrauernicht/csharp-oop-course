🇬🇧 English | 🇩🇪 [Deutsch](SECURITY.de.md)

# Security

## Reporting a vulnerability

Please **not as a public issue.** Use GitHub's private report instead:
*Security → Report a vulnerability*. The feature is enabled on this
repository, and what you write there is visible only to me.

This is a course for beginners, not a product with an on-call rota. A reply
may take a few days. You get a thank you regardless.

## Which states are maintained

Only `main` and the most recent release.

## Attack surface

Very small. The sample code under [`courses/`](courses/) is console programs
that run on the learner's own machine: no service, no network, no
authentication, no third-party data.

What matters here is something else: **what the course teaches.** It is built
to be handed over as-is — you send someone the link and they begin. Beginners
adopt what is written here without checking it.

So a real report is: the course presents an unsafe practice as the right one.
Credentials in source, a SQL query built by string concatenation, or a
swallowed exception as the recommended approach. A finding like that weighs
more than a hole in a tool only I use.

A sample kept deliberately simple, leaving out a check that real software would
need, is **not** a vulnerability — provided the text says so. If it does not
say so, that is precisely the report.

## What is already in place

| Measure | Where |
|---|---|
| Build, links and bilingual file pairs on every pull request | `.github/workflows/ci.yml` |
| Dependabot weekly, security alerts, private reporting | `.github/dependabot.yml`, repository settings |
