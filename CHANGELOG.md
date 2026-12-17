# Changelog

## 0.4.0 (2026-12-17)

- Sync with the latest OpenAPI spec (v1.2):
  - **News** and **Disclosure** get optional **Start Date** / **End Date** filters.
  - Stock multi-timeframe chart is renamed **Stock Multi Timeframe Chart** (stock codes only); its operation value is unchanged, so existing workflows keep working.
  - Financial report **Type** no longer offers `Q4` (removed by the API).
  - Updated parameter descriptions (new history limits for timeframes, price diary/seasonal, financial periods, trade dates).

## 0.3.0 (2026-11-28)

- Add **Stock Footprint**, **Stock Large Orders** and **Stock Candle Brokers** operations (Stock Price & Trade), generated from the latest OpenAPI spec.

## 0.2.1 (2026-11-18)

- Invezgo Trigger now registers itself: activating the workflow sets the account webhook through `/users/webhook` and stores the signing secret; deactivating disables it. The credential's **Webhook Secret** field is removed.
- All parameter descriptions are now in English (translated in `scripts/translations.json`; the generator fails on an untranslated description).
- README is English only.

## 0.2.0 (2026-11-15)

- Add **Invezgo Trigger** node: receives Invezgo webhook events (`update.*`, `alert.*`, `quota.*`, `test.ping`), verifies the `X-Invezgo-Signature` HMAC and 5-minute timestamp window, and can filter by event.
- Add optional **Webhook Secret** field to the Invezgo API credential.
- Re-checked node operations against the latest OpenAPI spec (v1.2): no changes.
