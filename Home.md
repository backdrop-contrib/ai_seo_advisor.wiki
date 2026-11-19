## AI SEO Advisor

Check pages for issues such as missing descriptions, weak heading structure, and images without alt text. Editors can also request AI suggestions and review their saved reports.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and AI and Entity Plus. Configure a chat model for AI suggestions. Local checks can run without a configured model.

## Set up and try it

1. Open `admin/config/ai/ai-seo` and select the content types to analyze. Configure a chat model if editors should receive AI suggestions.
2. Grant **Analyze content SEO with AI** to users running reports and **View AI SEO reports** to users reviewing them.
3. Review the report profiles at `admin/config/ai/ai-seo/report-types`. Edit or add a profile if you need different prompts.
4. Open a supported node’s **SEO Reports** tab, choose a report type, and run **Analyze SEO**. Review the local checks and any AI suggestions before editing the page.

## Key features
- Rules-based SEO checks with tunable thresholds and per-check weights (config stored in `ai_seo_advisor.settings`).
- AI suggestions via the contrib `ai` module using `ai_chat()` — any configured AI provider works.
- Report Types: named analysis profiles with custom prompts, managed at `admin/config/ai/ai-seo/report-types`.
- Saved reports: each analysis run is stored as an `ai_seo_report` entity, viewable and deletable from the SEO tab.
- AJAX **Analyze SEO** button on the SEO tab (`node/%node/ai-seo`).
- Optional custom system prompt and `log_ai_input` debug toggle in settings.

## Important config keys and places to look
- Settings form: `ai_seo_advisor_settings_form()` in `ai_seo_advisor.admin.inc` — controls enabled content types, AI model, custom system prompt, and `log_ai_input`.
- Settings storage: `ai_seo_advisor.settings` (Backdrop config API).
- Admin path: `admin/config/ai/ai-seo` (settings) and `admin/config/ai/ai-seo/report-types` (report types).
- Main logic functions:
  - `ai_seo_advisor_analyze()` in `ai_seo_advisor.reports.inc` — rules engine, returns score, status, and per-check results.
  - `ai_seo_advisor_generate_ai_suggestions()` in `ai_seo_advisor.reports.inc` — sends content to AI via `ai_chat()`, returns structured suggestions.
  - `ai_seo_advisor_analyze_form()` in `ai_seo_advisor.pages.inc` — AJAX form on the SEO tab.
  - `ai_seo_advisor_reports_page()` in `ai_seo_advisor.pages.inc` — renders saved reports list on the SEO tab.

## Developer notes and conventions
- AI calls are gated by `module_exists('ai')`. Rules-only checks run regardless.
- AI integration uses `ai_chat()` from the contrib `ai` module — no provider-specific class is called directly.
- Report Types drive the AI prompt per analysis run. A fallback prompt is used when no report type is selected.
- When no token limit is supplied, the suggestions function uses 16,000 tokens for reasoning models and 3,000 for other models.
- Parsing strategy: prefer `DOMDocument` where available, with regex fallbacks.

## Security and privacy
- Do not enable `log_ai_input` on production sites — it may log sanitized content containing private information. Enable only on development when troubleshooting.
- AI features send (sanitized) content to the configured AI provider endpoint. Ensure you have an appropriate privacy policy and user consent before enabling on production.

## Troubleshooting

- If the tab is missing, check the content type and report permissions.
- If local checks appear without AI suggestions, check the selected provider and chat model, then review site logs.
- If reports are queued, check the AI Async job status when that module is enabled.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_seo_advisor/issues)
