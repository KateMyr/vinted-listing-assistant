# Vinted Listing Assistant

Give the assistant a photo of two pairs of trousers, then a close-up of each label. Get one bundle listing, a price suggestion and an ordered photo list. Come back tomorrow with a clearer label and it can update the same listing.

![Example photo grouping and resulting listing](docs/bundle-example.svg)

## Try it in Codex

1. Download this repository from GitHub using **Code → Download ZIP** and extract it, or clone it. If you received the source archive, extract it directly.
2. Open the extracted project folder in Codex. The project includes the skill in `.agents/skills/vinted-listing-assistant/`. To use it in all your local projects, copy that one skill folder into `~/.agents/skills/`.
3. Attach one overview photo and one label photo. Paste the prompt below. A Codex host that can view images is required. The first run works with attachments alone.

> Use $vinted-listing-assistant. I sell on Vinted NL in euros. Write in Dutch, except for books, which should use the book’s language. Treat items I photograph together as one bundle. Prepare my attached photos for listing.

**Try it without personal photos.** Attach the two illustrated sample cards from the docs folder, [overview](docs/demo-overview.png) and [label](docs/demo-label.png). Use the prompt above and add “Both pairs are in good used condition. My target price for the set is €8.” Expect one Dutch pack for two pairs, size 74, with the overview first. The cards are synthetic teaching examples. Use your own photos for real listings.

**Using ChatGPT with skill import?** Ask it to install the included skill folder, or use the shared skill in your directory. In a chat without skill support, attach the SKILL.md and references/ledger.md files and ask it to follow them. This last option gives you a manual session.

## Make it yours

| Choice | Example |
| --- | --- |
| Source | Uploads for one batch, or a private Google Drive folder accessible to your assistant |
| Language | Dutch for clothing, Russian for Russian-language books |
| Grouping | One overview containing multiple items means one set |
| Pricing | Supply asking prices for similar items or give a target price |
| Offers | Up to 10% off the original book price and 15% for clothing, if those are your limits |
| State | A private writable sheet or local file shared across runs |
| Schedule | An optional daily scan at 09:00 in your own timezone |

For repeat runs, give the assistant your private folder and ledger locations. Import any existing listings or pending submissions first. Keep both locations outside the public repository. If the host cannot save state, take the exported ledger into the next chat.

## Schedule preparation

After one successful manual run, use this prompt in a host with scheduling, photo access and access to your saved skill and ledger. Replace the bracketed values.

> Every day at [time] in [IANA timezone], use Vinted Listing Assistant to check [private folder]. Read preferences and resume from [private ledger]. Prepare new or changed packs, collect missing details, and report access failures. Skip the notification after a successful scan with no changes.

Verify the first run by opening its result and ledger. Upload the same photos again. The next scan should create zero new rows. You can paste the same prompt without the schedule for a manual scan.

## What happens after a draft?

Copy the pack into Vinted, upload the original item photos in the suggested order and post it. Give the assistant the resulting link or status. A submission marked processing can be reconciled later. The included skill also drafts offer replies. Vinted NL restricts external software unless Vinted allows its use, so this release provides a manual marketplace handoff. [Vinted terms](https://www.vinted.nl/terms-and-conditions)

![How a listing moves from photo review to publication](docs/listing-states.svg)

## Lessons from the original workflow

| Observation | Improvement in this version |
| --- | --- |
| Listing rules accumulated in chat and in a daily prompt. | Reuse the same skill for an immediate scan and a scheduled run. Store each seller’s choices privately. |
| A sideways photo or unreadable size delayed some clothing listings. | Order and orient photos, ask one focused question per ambiguous item, and finish the other packs. |
| A submission could still be processing when a batch was interrupted. | Track status per item and reconcile uncertain submissions before retrying. |
| Some photographs showed sets alongside individual detail shots. | Link detail shots to the overview and assign one price to the whole set. |
| A personal condition assumption and discount limits suited one wardrobe. | Make these choices seller-specific and let visible damage override a default. |

**Troubleshooting.** If the skill is missing, open the repository root containing the hidden .agents folder in a fresh Codex session. If a cloud run cannot read local photos or a ledger, use storage it can actually access. If there are no comparable prices, supply a target or request a clearly labelled estimate. If the seller has already posted an item, supply its link before resuming.

Independent community project. [Codex skill documentation](https://developers.openai.com/codex/skills/)
