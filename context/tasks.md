# Tasks

Update this file whenever a task starts, finishes, is parked or is dropped. Date format `YYYY-MM-DD`.

## Ongoing
- _(none)_. The flow is built end to end through the final screen (as of 2026-10-16).

## Open questions (waiting on the owner)
| Since | Question | Context |
|---|---|---|
| 2026-11-21 | First screen: live matches while typing (type-and-search) instead of Enter-only? | Built in the prototype (2026-12-01): search starts after a 350 ms pause at 3+ characters; Enter or the arrow still searches at once. Wireframe: `~/Downloads/AI Onboarding Reviews - Type Search Wireframes/`. Done. |
| 2026-11-18 | Google pill path: should "I'll do it later" on the form keep them connected (built) or behave like the skip-auth path? And should the Facebook pill get the same flow? | |
| 2026-11-18 | Facebook: what does "I'll do it later" in the inbox lead to? | Built as: skip to social posts (agent). Figma shows the button only on the Facebook inbox. |
| 2026-11-18 | Facebook numbers (100 today, next 150) are placeholders | Engineering to confirm Meta returns recommendation counts. |
| 2026-11-16 | Skip-auth inbox: what should "Connect Google Account" (banner + reply note) do? | The reply action now opens the note (2026-11-18); the link isn't wired. |
| 2026-11-16 | Skip-auth path on a **new business** (create path): it currently goes listings → opt-in → "first 100 reviews". Is that right, given there are no reviews to show? | |
| 2026-10-16 | Create-profile path: the steps still say "Found 9 gaps in your business profile" and the milestone says "We have fixed 9 profile gaps!". Should new businesses get their own wording? | Connect is now Google sign-in. |
| 2026-10-16 | Should the create screen have a way back to the search results? | Figma has none; the header link is the only exit. |
| 2026-10-16 | Should the left QR-code chip say "Google" (built) or "Facebook" (as in Figma)? | Figma shows the Google icon labelled "Facebook", which looks like a slip. |
| 2026-10-16 | Real copy for the **QR Code** and **Feedback Form** card **descriptions** | The CTAs are final (Figma 10774:19150) and hover-only. The descriptions are still agent-written, because Figma repeats the Quick Review Request text. |
| 2026-10-16 | Exact **reply (↳) icon** from Figma | A hand-drawn SVG (`assets/reply.svg`) is used until the owner shares the node. |

## On hold / backlog
| Since | Task | Notes |
|---|---|---|
| 2026-11-18 | Facebook "new Page, no reviews yet" scenario | Owner will design it in Figma; reuses "Start collecting recommendations" (Figma 8854:32265). |
| 2026-10-15 | Search with no category word (e.g. "Third Wave") gets the category **"Local Business"** | `parseQuery` falls back when no `CATEGORIES` regex matches. Possible fixes: infer from known brand names, or default to the most common category. The owner hasn't asked for a fix yet. |
| 2026-10-15 | Wire **Go to Dashboard**, **Send First Review Request** and the tool-card links | No destinations defined in Figma. |
| 2026-10-15 | Reviews and the widget AI summary are always café-themed | Fine for the café demo. Would need per-category content for other business types. |

## Done (recent first)
- 2026-11-18: Overlay reply editor on both inboxes (Facebook 8882:71943, Google 8882:73241).
- 2026-11-18: Search returns Google listings only; Facebook only via the pill; Facebook skipped-auth last step removed (kept for a future "new Page" scenario).
- 2026-11-18: Facebook pill path (mirrors the Google pill).
- 2026-11-18: Google pill path: sign-in → Connect GBP modal → AI steps → form with Publish Changes & Continue / I'll do it later → connected flow.
- 2026-11-18: Facebook inbox header spacing fixed.
- 2026-11-18: Facebook result path: Connect Facebook (Page picker stand-in) → listings → Facebook inbox (Recommends tags, I'll do it later) → replies → automate → posts → widget → "Get 50 more recommendations" last step. Skipped auth → "Start collecting recommendations" (Go to Dashboard only).
- 2026-11-18: Read-only inbox: reply opens a "To view & manage replies, Connect Google Account" note under the card.
- 2026-11-16: Brand Context tab: Contact Information + Business Description (500 max) inputs, Save.
- 2026-11-16: Skip-auth path: "I'll do it later" on the form → drafted fixes → listings (no auth) → 5 recent reviews read-only → 2 posts → final. Form button now "Connect Google & Continue".
- 2026-10-21: Category detection fixed (whole words; "space" no longer reads as "spa") + Coworking Space category.
- 2026-10-21: Search box submit icon button (disabled when empty, brand when typed).
- 2026-10-17: Milestone check grows gently and draws its tick. Text and progress timing stay as they were.
- 2026-10-16: Tool-card description + CTA back to hover-only (keeps the new icons and copy).
- 2026-10-16: Final-screen tool cards: Figma icons and copy (Download QR Code, Preview Feedback Form); applies to the new-business final too.
- 2026-10-16: No form flash after Connect / Google sign-in; the toast shows on the next step.
- 2026-10-16: Google sign-in account = business name + profile email + letter avatar.
- 2026-10-16: New business: Google sign-in instead of the Connect modal → listings → Opt-in → "Get your first 100 5 Star Reviews" final screen.
- 2026-10-16: Create profile: city/state/PIN/lat-lng from an address lookup; website empty for new profiles.
- 2026-10-16: "I don't see my business" → Create a new profile screen → same flow (steps, form, Connect, publishers).
- 2026-10-16: Send Replies → Automate Replies transition rebuilt (cascade, beat, cards drop away, Automate rises in under the fixed writing-style card). Real-time feel not yet seen in the preview pane (it froze); the order was verified.
- 2026-10-16: "Back to results" hidden after connecting GBP (both paths).
- 2026-10-16: Restored the Writing Style + Automate Replies step (10677:35306) after the temporary replied state; Save and Continue → social posts.
- 2026-10-16: Agent docs: `AGENTS.md`, `CLAUDE.md`, `context/`, `.vercelignore`.
- 2026-10-16: Rating star pops in at 1.0 and travels with the bar fill; heading highlight moved behind the text baseline.
- 2026-10-16: Replied state: review and reply truncated to 1 line each, "Read more" only when cut off, ↳ icon.
- 2026-10-16: Send Replies → temporary Replied state (the auto-skip past Automate Replies was reversed the same day; see above).
- 2026-10-16: AI Summary card: removed the gradient (plain white).
- 2026-10-16: Share Now disabled = 40% opacity on the whole split button.
- 2026-10-16: Final-screen tool cards rebuilt in HTML/CSS (no screenshots).
- 2026-10-15: Social Posts, select-all state, Website Widget and Final screens built and wired.
- 2026-10-15: Reviews inbox (loading, drafts), writing-style modal with regenerate skeleton.
- Earlier: Connect GBP, publishers, opt-in; Missing filter, auto lat/lng, live map; AI reasoning notes; keyword- and any-city search; card-flight transition; profile form.

## Rejected (don't redo)
| Date | Idea | Why |
|---|---|---|
| ~2026-10-05 | `index-v2.html` "easier" business-select transition | The owner preferred the original transition. One-file rule since then. |
| ~2026-10-05 | Alternative copy options for "Choose another business" (first rounds) | Settled on "Back to results". |
| 2026-10-16 | PNG screenshots of the final-screen card illustrations | The owner asked for real HTML/CSS. |
| 2026-10-16 | Gradient background on the AI Summary card | Figma 10758:17434 is plain white. |
| 2026-10-16 | 2-line clamp for replied reviews | The owner wants 1 line for both review and reply. |
| 2026-10-16 | Tool-card description + CTA always visible | The owner wants them on hover only. |
| 2026-10-17 | Milestone check with ripple ring + strong pop | Felt sudden, not polished. |
| 2026-10-17 | Blur-in on the milestone text | The owner doesn't like blur. |
| 2026-10-17 | Slide-in and clip-wipe for the milestone text; 200ms lead-in; progress fill delayed after the check | The owner wants the text and bar as they were; only the check animates. |
| 2026-10-16 | Pale-blue (`#C5DBFA`) disabled Share Now | Replaced by 40% opacity of the brand button. |
