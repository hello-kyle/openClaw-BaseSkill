---
name: agent-tools
description: A digital Swiss-army knife of small utilities the LLM does not handle reliably out of the box — exact arithmetic, date math, regex testing, URL parsing, JSON validation, base64, hashing, UUIDs, timezone conversion. Use whenever the task needs a deterministic, verifiable answer to a small mechanical question.
---

# agent-tools

LLMs are bad at exact arithmetic, calendar math, regex, and anything that requires byte-level precision. `agent-tools` exposes a small palette of reliable utilities so the agent can offload these to deterministic code instead of guessing.

## When to use

Trigger this skill when the user asks for:

- Exact arithmetic on more than ~6-digit numbers, percentages, or ratios.
- Date math ("what is 47 business days from Tuesday?").
- Timezone conversion.
- Regex matching or replacement on real data.
- JSON validation or pretty-printing.
- URL or query-string parsing.
- Encoding: base64, URL-encode, JWT decode (no signature verification).
- Hashing: MD5, SHA-1, SHA-256.
- UUID generation.
- Diffing two short strings.

## When NOT to use

- For free-form reasoning, summarization, or writing.
- For anything that needs a real database or network call — use the appropriate MCP.

## Available utilities

| Utility | Purpose |
|---|---|
| `calc` | Exact arithmetic. Pass an expression, get the result. |
| `date` | Date math, ISO parsing, business-day arithmetic, "humanize" output. |
| `tz` | Convert between named timezones. |
| `regex.test` | Apply a regex to a sample and return matches with capture groups. |
| `regex.replace` | Apply a regex replacement. |
| `json.validate` | Parse JSON and return errors with line/column. |
| `json.format` | Pretty-print or minify. |
| `url.parse` | Decompose a URL into scheme, host, path, query, fragment. |
| `encode` / `decode` | base64, base64url, hex, url-encode. |
| `hash` | md5 / sha1 / sha256 / sha512 of a string or file. |
| `uuid` | v4 (default), v7, or v5 with namespace + name. |
| `diff` | Line-level diff of two strings. |

## Workflow

1. **Recognize the offload.** If any input to your reasoning is a number > ~6 digits, a date, a regex, or a serialized blob, stop and call a utility.
2. **Call once.** Pass the exact arguments. Do not paraphrase the user's numbers.
3. **Use the result.** Quote the utility's output verbatim in your reply; do not "round" or "approximate".
4. **Show your work.** When the user might want to verify, include the tool name and inputs.

## Examples

**User:** "We charge $19.99/month with a 23% annual discount. What does that come to per year?"
→ `calc("19.99 * 12 * (1 - 0.23)")` → `184.7076`. Reply: "$184.71/year."

**User:** "Convert `2026-04-15T14:00:00-04:00` to JST and to UTC."
→ `tz("2026-04-15T14:00:00-04:00", "Asia/Tokyo")` and `tz(..., "UTC")`.

**User:** "Is this a valid JWT? `<token>`"
→ `decode.jwt(token)` — surface header and payload, note that signature is not verified.

## Pitfalls

- **Doing math in prose.** If you wrote out the multiplication step-by-step, you should have called `calc` instead.
- **Trusting your own date arithmetic.** Always use `date` for anything beyond "add one day".
- **Regex by eyeball.** Always test the regex against the actual sample before claiming it works.
