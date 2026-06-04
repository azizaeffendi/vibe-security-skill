<div align="center">

# 🔐 Vibe Security

### Agent Skill for AI Coding Assistants

*Catch the security vulnerabilities that AI introduces — before they ship.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-brightgreen.svg?style=for-the-badge)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-7C3AED.svg?style=for-the-badge&logo=anthropic)](https://claude.ai/code)
[![OpenAI Codex](https://img.shields.io/badge/OpenAI%20Codex-Compatible-00A67E.svg?style=for-the-badge&logo=openai)](https://openai.com/codex)

<br/>

</div>

---

## 🧠 What Is This?

**Vibe Security** is an agent skill that audits your codebase for security vulnerabilities that AI coding assistants commonly introduce — especially in fast-paced, AI-assisted ("vibe-coded") projects.

AI tools are incredible at building features quickly. But they consistently get security wrong:

| ❌ What AI Gets Wrong | 💥 Real-World Consequence |
|----------------------|--------------------------|
| Hardcoding API keys | Secrets extracted from public repo |
| Skipping Supabase RLS | Entire database readable by anyone |
| Trusting client-submitted prices | Attackers buy anything for $0.01 |
| Using `jwt.decode()` instead of `jwt.verify()` | Authentication completely bypassed |
| Storing tokens in `localStorage` | Trivially stolen via XSS |
| Sending AI API keys to the frontend | Billing account drained |

This skill gives your AI assistant the knowledge to **catch and prevent** these patterns automatically.

---

## 📦 Installation

### Claude Code

```bash
npx skills add https://github.com/azizaeffendi/vibe-security-skill --skill vibe-security
```

> If `npx` is not available, install Node.js first:
> - **macOS:** `brew install node`
> - **Windows/Linux:** Download from [nodejs.org](https://nodejs.org)

### OpenAI Codex

```bash
npx skills add https://github.com/azizaeffendi/vibe-security-skill --skill vibe-security
```

Select **Codex** when prompted for the agent platform.

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/azizaeffendi/vibe-security-skill.git

# Project-level (applies to one project only)
cp -r vibe-security-skill/vibe-security/ .claude/skills/vibe-security/

# Global (applies to all your projects)
cp -r vibe-security-skill/vibe-security/ ~/.claude/skills/vibe-security/
```

---

## 🚀 Usage

### Claude Code

Use the slash command for a full security audit:

```
/vibe-security
```

Or ask naturally — the skill activates automatically:

```
"Check my code for security issues"
"Is this auth flow safe?"
"Audit my Supabase RLS policies"
"Can someone hack this checkout flow?"
"Review this for vulnerabilities"
```

### OpenAI Codex

```
$vibe-security
```

> [!TIP]
> The skill also activates **automatically** when you write or review code that touches authentication, payments, database access, API keys, or user data — even without an explicit command.

---

## 🛡️ What It Checks

<table>
<thead>
<tr>
<th>Category</th>
<th>What It Catches</th>
<th>Key Platforms</th>
</tr>
</thead>
<tbody>
<tr>
<td>🔑 <strong>Secrets & Env Vars</strong></td>
<td>Hardcoded API keys, secrets leaked via <code>NEXT_PUBLIC_</code> / <code>VITE_</code> / <code>EXPO_PUBLIC_</code>, missing <code>.gitignore</code></td>
<td>All frameworks</td>
</tr>
<tr>
<td>🗄️ <strong>Database Security</strong></td>
<td>Disabled RLS, <code>USING (true)</code> policies, missing <code>WITH CHECK</code>, exposed sensitive fields, <code>allow: if true</code> rules</td>
<td>Supabase, Firebase, Convex</td>
</tr>
<tr>
<td>🔐 <strong>Authentication</strong></td>
<td><code>jwt.decode()</code> without verify, middleware-only auth, unprotected Server Actions, tokens in <code>localStorage</code></td>
<td>Next.js, JWT, OAuth</td>
</tr>
<tr>
<td>🚦 <strong>Rate Limiting</strong></td>
<td>Missing limits on auth/AI/email endpoints, client-tamperable rate counters, no billing caps</td>
<td>Upstash Redis</td>
</tr>
<tr>
<td>💳 <strong>Payments</strong></td>
<td>Client-submitted prices, missing webhook signature verification, stale subscription status checks</td>
<td>Stripe</td>
</tr>
<tr>
<td>📱 <strong>Mobile Security</strong></td>
<td>API keys in JS bundle, <code>AsyncStorage</code> for tokens, unsafe deep links, weak biometric auth</td>
<td>React Native, Expo</td>
</tr>
<tr>
<td>🤖 <strong>AI / LLM Integration</strong></td>
<td>Exposed AI API keys, no spending caps, prompt injection vectors, unsafe LLM output rendering</td>
<td>OpenAI, Anthropic, Gemini</td>
</tr>
<tr>
<td>🚀 <strong>Deployment</strong></td>
<td>Debug mode in production, exposed source maps, missing security headers, <code>.git</code> directory accessible</td>
<td>Vercel, AWS, GCP</td>
</tr>
<tr>
<td>🛢️ <strong>Data Access</strong></td>
<td>SQL injection, Prisma operator injection, <code>$queryRawUnsafe</code>, mass assignment vulnerabilities</td>
<td>Prisma, PostgreSQL, MySQL</td>
</tr>
</tbody>
</table>

---

## 🏗️ How It Works

The skill loads only the reference files **relevant to your tech stack**. Using Supabase? It checks RLS. Using Stripe? It checks payment flows. No wasted context.

```
vibe-security/
├── SKILL.md                       ← Core skill definition & audit process
└── references/
    ├── secrets-and-env.md         ← API keys, env var prefixes, .gitignore
    ├── database-security.md       ← Supabase RLS, Firebase rules, Convex auth
    ├── authentication.md          ← JWT, middleware, Server Actions, sessions
    ├── rate-limiting.md           ← Rate limits & abuse prevention
    ├── payments.md                ← Stripe, webhooks, price validation
    ├── mobile.md                  ← React Native / Expo security
    ├── ai-integration.md          ← LLM key protection, prompt injection
    ├── deployment.md              ← Production config, security headers
    └── data-access.md             ← SQL injection, ORM safety
```

> [!IMPORTANT]
> **The core principle:** Never trust the client. Every price, user ID, role, subscription status, and rate limit counter must be validated server-side. If it exists only in the browser or request body, an attacker controls it.

---

## 📋 Example Output

When you run `/vibe-security`, the skill produces structured findings organized by severity:

```
#### 🔴 Critical

`lib/supabase.ts:3` — service_role key exposed in client bundle

The service_role key bypasses all Row-Level Security. Anyone can
extract it from the browser bundle and read, write, or delete
every row in your database.

  Before  const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_SERVICE_KEY!)
  After   const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!)

#### 🟠 High

`app/api/checkout/route.ts:15` — price taken from client request body

An attacker can purchase at any price (including $0.01) by
modifying the request. Prices must be looked up server-side.
```

---

## 🤝 Contributing

Contributions are welcome! This is a community resource. If you have found a security anti-pattern that AI assistants keep introducing, please add it.

- Found a new vulnerability pattern? → [Open an Issue](https://github.com/azizaeffendi/vibe-security-skill/issues/new?template=new_vulnerability_pattern.md)
- Found incorrect guidance? → [Report a Bug](https://github.com/azizaeffendi/vibe-security-skill/issues/new?template=bug_report.md)
- Want to add a new platform? → [Request a Feature](https://github.com/azizaeffendi/vibe-security-skill/issues/new?template=feature_request.md)

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

Made with ❤️ by [azizaeffendi](https://github.com/azizaeffendi)

*If this skill helped you catch a vulnerability, consider giving it a ⭐*

</div>
