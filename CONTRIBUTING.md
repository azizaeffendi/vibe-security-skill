# Contributing to Vibe Security

Contributions, corrections, and improvements are welcome. This skill is a community resource for making AI-generated code safer. If you have found a security anti-pattern that AI assistants keep introducing, please add it.

---

## How to Contribute

1. **Fork** this repository
2. **Create a branch** for your changes (`git checkout -b pattern/supabase-storage-rls`)
3. **Make your changes** following the guidelines below
4. **Submit a pull request** with a clear description of what changed and why

Use the provided PR template — it guides you through the key details reviewers need.

---

## What to Contribute

- **New vulnerability patterns** — Found a security anti-pattern that AI assistants commonly introduce? Add it to the relevant reference file or create a new one.
- **Better code examples** — Clearer before/after samples help the agent understand what to flag and how to fix it.
- **Corrections** — If something is wrong or outdated, please fix it. Incorrect security guidance is treated as a high-priority bug.
- **New platform coverage** — The skill currently covers Supabase, Firebase, Convex, Stripe, Next.js, and React Native. If you have security patterns for other platforms commonly used in vibe-coded apps, add them.
- **Real-world cases** — If you have seen a specific vulnerability in the wild that AI assistants keep introducing, that is exactly what this skill is for.

---

## Guidelines

**Keep it concise.** Markdown should be scannable. Use short sentences and code examples over long explanations.

**Explain the attacker impact.** Do not just say "don't do X" — explain what an attacker can do if X is in production. This helps the agent understand severity and make better judgments.

**Focus on AI-generated patterns.** This is not a general security checklist. Focus on mistakes that AI coding assistants specifically and repeatedly make.

**Test your changes.** If possible, verify that an AI assistant actually catches the issue with your updated instructions.

**One topic per reference file.** If you are adding a new category, create a new file in `references/` and add a corresponding step to the audit process in `SKILL.md`.

---

## Adding a New Reference File

1. Create `vibe-security/references/your-category.md`
2. Follow the structure used in existing reference files: context → vulnerable pattern (with code) → secure pattern (with code) → detection tips
3. Add a step for it in `vibe-security/SKILL.md` under the Audit Process section
4. Add a line for it in the References section at the bottom of `SKILL.md`
5. Add a row to the "What It Checks" table in `README.md`

---

## Code of Conduct

Be kind, be constructive, be helpful. We are all here to make vibe-coded apps safer.

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
