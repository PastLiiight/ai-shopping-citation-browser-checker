# AI Search & AI Shopping Citation Browser Checker

Zero-upload, single-file, 100% browser-local deterministic auditor for **ChatGPT Shopping**, **Perplexity**, **Claude**, and **Alexa for Shopping** citation readiness on **Shopify**, **Next.js**, **Webflow**, and B2B SaaS storefronts.

Run it instantly in your browser (zero bytes uploaded, offline-capable after page load):

**Live Tool:** https://pastlight.dev/ai-check.html

---

## Why This Exists

Storefronts and SaaS sites frequently become invisible to AI search engines and agentic shopping assistants for verifiable engineering reasons: accidental `robots.txt` blocks on `OAI-SearchBot` / `PerplexityBot` / `ClaudeBot`, client-only SPA walls that render 0 static words without JS hydration, missing `OfferShippingDetails` / `MerchantReturnPolicy` JSON-LD required by shopping agents, or the silent Shopify `/api/mcp` empty-array `[]` policy bug.

`index.html` executes deterministically in ~1 ms inside browser RAM using an RFC 9309 `robots.txt` parser, inert `DOMParser` HTML inspection (zero external image/script fetches), deep Schema.org `@graph` JSON-LD flattening, and a tailored 1-click copyable JSON-LD & `robots.txt` patch generator.

---

## 4-Pillar Deterministic Checks (0–100 Score)

| Pillar | Weight | Deterministic Checks | What It Catches |
|---|---|---|---|
| **1. Crawler Access (`robots.txt`)** | 25 pts | `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, `Sitemap:` | Blanket `User-agent: *` or explicit AI crawler `Disallow: /` walls; missing `Sitemap:` discovery directives |
| **2. No-JS Readability** | 25 pts | Static visible character/word volume, SPA shell detection (`#root`/`#app`/`#__next`), `<title>`, `<h1>`, `<meta name="robots">` | Client-only JS hydration walls (`<120` static chars or `"Enable JavaScript"` fallbacks); accidental `noindex` / `noai` directives |
| **3. Structured Commerce Schema** | 25 pts | JSON-LD syntax validity, `Product`/`Service` + `Offer` (`price`, `priceCurrency`, `availability`, `sku`/`gtin`), `OfferShippingDetails`, `MerchantReturnPolicy` | Malformed JSON-LD blocks; missing pricing, stock, shipping, and return policy graphs required by ChatGPT Shopping & Alexa for Shopping |
| **4. AI Policy & Trust Signals** | 25 pts | `Organization` + `sameAs` links, `FAQPage`, `<link rel="canonical">`, Shopify `/api/mcp` JSON payload | Missing brand authority graph & structured Q&A; missing canonical URLs; Shopify `POST /api/mcp` returning empty `[]` unpublished policies |

---

## Run Locally (100% Offline)

No build step, no Node dependencies, zero network calls during scanning:

```bash
git clone https://github.com/PastLiiight/ai-shopping-citation-browser-checker.git
cd ai-shopping-citation-browser-checker
python3 -m http.server 8080
```

Open `http://localhost:8080` (or open `index.html` directly). Click **Load Failing Storefront Sample** (<35/100) and **Load AI-Ready Storefront Sample** (100/100) to inspect both failing and passing diagnostics plus the auto-generated JSON-LD patch.

---

## Need Live Multi-Page Remediation in 48 Hours?

- **48-Hour AI Citation & Agentic Shopping Engineering Sprint:** https://pastlight.dev/ai-citation.html — unblock AI crawlers, eliminate zero-JS SPA content loss, ship `/llms.txt`, unify commerce JSON-LD, and verify live `/api/mcp` policy responses.
- **Shopify Native Liquid ADA + AI Catalog Schema Cleanup:** https://pastlight.dev/ada-audit.html — native Shopify WCAG 2.1 AA code fixes (zero overlay widgets) bundled with Product/Offer JSON-LD & catalog hygiene.
- **Enterprise Self-Hosted Streamable-HTTP Docker MCP & Offline IDE Gates:** Need a private multi-team MCP server with OAuth & audit logging (`$490` MCP Security Audit / `$1,800–$3,500` self-hosted Docker build, zero production data access) or team offline licensing? See https://pastlight.dev/ai-rescue.html · https://pastlight.dev/ and our 8-plugin zero-port local MCP suite at https://github.com/PastLiiight/local-precommit-mcp-gates.
- **Companion Free Zero-Upload Browser Checkers:**
  - Supabase RLS & AI-App Security Checker: https://pastlight.dev/rls-check.html ([GitHub MIT Repo](https://github.com/PastLiiight/supabase-rls-browser-checker))
  - ADA Title II & PDF/UA Accessibility Checker: https://pastlight.dev/pdf-check.html

---

## Disclaimer & License

Deterministic crawler-access, zero-JS HTML, Schema.org, and `/api/mcp` engineering check only — never claims or guarantees `#1` LLM placement or probabilistic model rankings.

Released under the [MIT License](LICENSE).
