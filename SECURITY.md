# Security Policy

## Reporting a Vulnerability in This Skill

If you find that this skill provides **incorrect or dangerous security guidance** — for example, a recommended pattern that is itself insecure — please report it so it can be fixed before other developers apply the wrong advice.

### How to Report

Open a [GitHub Issue](https://github.com/azizaeffendi/vibe-security-skill/issues) using the **Bug Report** template and label it `security-guidance-error`.

Include:
- The file and line(s) containing the incorrect guidance
- Why the guidance is wrong or dangerous
- What the correct guidance should be
- A code example if applicable

### What to Expect

Issues flagged as incorrect security guidance are treated as high priority. A correction will be published as quickly as possible.

---

## Scope

This repository contains documentation and agent skill configuration only — no executable application code, no servers, no user data. There is no attack surface in the traditional sense.

The security concern here is the **accuracy of the guidance itself**: if the skill tells a developer to do something insecure, that is the vulnerability.
