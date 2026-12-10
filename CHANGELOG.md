# Changelog

## 1.1.0 - 2026-12-10 - Payment methods, deletes and paging fixes
- Fix pagination: lists and reports now send Reddit's `page.size` and `page.token`. Reddit ignored `page_size`, so `limit` had no effect and pages were not followed.
- Add `reddit_get_funding_instruments`, which lists the account's payment methods.
- `reddit_create_campaign` and `reddit_update_campaign` accept `funding_instrument_id`, checked against the account. A new campaign without one is billed to the account's only servable payment method, else the one most of its campaigns use; the preview announces it and the result names it. A tie or no servable method chooses nothing and says so.
- Add `reddit_delete_campaign`, `reddit_delete_ad_group` and `reddit_delete_ad`. Each reads the object first, previews, and sets `configured_status` to `DELETED` only with `confirm: true`. A campaign must have been archived for three hours, and an ad group or ad unchanged for three hours.
- Campaign, ad group and ad updates accept `configured_status: ARCHIVED`.
- `reddit_get_targeting_options` filters geolocations, languages, interests, devices and carriers by name, ignoring accents and case, and pages every list with `limit` and `next_cursor`.
- A confirmed request that Reddit refuses with a 4xx answer, other than a timeout or the rate limit, is reported with `code`, `applied: false` and `outcome: "rejected"`.
- `reddit_create_ad_group` sets `start_time` to now when it is omitted.
- `reddit_get_insights` explains how Reddit counts UTC days: the whole day of `endsAt` is included, and a single day needs the `DATE` breakdown.
- `AD_EFFECTIVE_STATUS` leaves the reporting catalog, because Reddit reports do not return it. Read it from `reddit_get_ads`.
- Update the lockfile to `hono` 4.13.24, `@hono/node-server` 2.1.11 and `cross-spawn` 7.1.2, which fix the advisories GHSA-ghv9-86vm-4v8m, GHSA-jpvv-r467-5p4w and GHSA-4m76-xfj5-7975 among others. `npm audit --omit=dev` reports no vulnerability again.

## 1.0.2 - 2026-11-08 - Maintainer metadata update
- List the getmcpads team as maintainer in `package.json`, the README and `SOURCE_SYNC.md`.
- No change to tools, parameters, descriptions or runtime behaviour.

## 1.0.1 - 2026-10-26 - Zod 4 security update
- Update `zod` to 4.6.7. Every Zod release before 4.6.6 is covered by the high-severity advisory GHSA-mrhx-c7xc-m3w5: validating an oversized constrained collection can exhaust memory, and no Zod 3 release carries the fix. `npm audit --omit=dev` reports no vulnerability again.
- Keep the Zod 3 validation behaviour. A parameter default is still validated and completed before use, so an omitted object must still supply its required fields.
- Keep each parameter's own description when the parameter is optional or has a default. Zod 4 stores a description on the wrapped schema only, so the shared fallback description could otherwise replace it.
- `reddit_get_insights` still names the rejected value when a metric or breakdown is unknown.
- Tool names, parameters and descriptions published over MCP are unchanged. `server-card.json` is regenerated with Zod 4's JSON Schema output, which spells some constraints differently.

## 1.0.0 - 2026-10-23 - First standalone release
- Port the native Reddit Ads API v3 tools of getmcpads with their names, schemas and ownership checks: 31 read tools and 22 write tools, plus two resources.
- Validate write payloads locally against Reddit's own schemas, pinned on 2026-09-11.
- Require an explicit ad account allowlist, default to read-only and preview every write. Campaigns, ad groups and ads are created paused.
- Renew access tokens in memory from a refresh token, never on disk.
- Use fixed Reddit hosts, no redirects, timeouts, bounded responses and credential redaction, without automatic write retries.
- Require a Node.js release with the October 2026 security fixes and check Node 22, 24 and 26 in CI.
- No hosted creative UI, alerts, exports or MCP Apps integrations.
