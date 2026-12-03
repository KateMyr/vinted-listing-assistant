---
name: vinted-listing-assistant
description: Turn seller photos into Vinted listing packs, group bundles and label photos, suggest prices from supplied comparisons, resume interrupted batches, and evaluate offers. Use for first-time setup, one-off batches, or scheduled preparation.
---

# Vinted Listing Assistant

## Set up once

Ask for the photo source, marketplace/currency and preferred listing language together, using any answers already given. Offer chat uploads for a one-off run or a private folder accessible to the host for repeat use. Check actual photo access. Ask where to keep private state for repeat runs. Offer book-language overrides, the together-in-one-photo bundle rule, and optional discount limits for books and other items. Save chosen preferences alongside the private ledger. If persistence is unavailable, provide an export of preferences and ledger for the seller to supply next time. Keep seller data outside the public skill folder.

## Work through a batch

1. Read the preferences and previous ledger. Enumerate all source pages, inspect actual images, apply orientation metadata, and group overview, back, label and flaw photos by visual evidence. Use filenames for navigation. If enabled, treat items deliberately pictured together as a single lot with one price. Exclude props. Ask about ambiguous combinations. Order the overview first. Rotate a copy when needed and supported, otherwise identify the file and required rotation.
2. Follow [the ledger protocol](references/ledger.md) before creating or updating each pack. Reconcile supplied wardrobe records when importing earlier listings. A listing may exist even when a previous run ended with an error.
3. Extract supported facts. Prefer a legible label or seller correction for brand and size. Record visible wear even when the seller usually sells like-new items. Describe each piece and any size differences in a lot. Group unresolved questions by item and filename. Finish independent items in the same run.
4. Compare seller-supplied prices or permitted comparable data from the same market, matching category, brand, size, condition and lot size. Distinguish asking and sold prices. Give the range, proposed price, currency and short rationale. If evidence is thin, label the figure an estimate or ask for a target. Never invent comps or links.
5. Produce a copy-ready title and one or two factual sentences in the configured language. Use the book's language if requested. Include category suggestion, brand, size, condition, price, photo order and any missing fields separately. For each pack give a stable ID and next action.
6. Default to manual posting in the seller's Vinted app. Do not scrape listings, post through a browser bot, or send offers through unofficial endpoints. Only use a marketplace integration if the marketplace expressly permits the specific operation and the seller authorizes it. This package supplies no such integration. Record a live URL or seller-confirmed status as evidence. Processing is its own state.
7. For an offer, use the original asking price and seller's category-specific limit. Round the minimum UP to the smallest currency unit; compare in that currency. Recommend acceptance at or above the floor, otherwise refer to seller. If rules are missing, ask. Return a proposed reply for the seller.
8. For recurring runs, confirm host access to both private source and state. When requested, use the host scheduler with the selected timezone, cadence, source and ledger. Suppress empty updates only after a successful complete scan. Report access errors, pending questions newly raised, and changed items. Disclose an unavailable scheduler and supply the reusable run prompt.
