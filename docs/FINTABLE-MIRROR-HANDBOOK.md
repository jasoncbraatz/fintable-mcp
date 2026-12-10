# Fintable mirror handbook (jasonwalk -> Fintable rules)

UPDATED 2026-12-05 by architect-fintableSync-01. Supersedes the pasted preamble of Sep 2026.

## What this is for
BraatzBooks tenant `jasonwalk` is the SSOT for Jason's books. Fintable (same Plaid feeds) is kept as an
OUTSIDE MIRROR: it proves the Plaid transactions arrive and that categories agree. The job: every
transaction Fintable shows as Uncategorized gets a Fintable rule that gives it the category jasonwalk
already gave it. No approval round-trip is needed (Jason 2026-12-05); jasonwalk decides, Fintable follows.

## The loop
1. Fintable: list Uncategorized for a 12-month window:
   `https://fintable.io/dash/v2/transactions?cid=uncategorized&from=YYYY-MM-DD&to=YYYY-MM-DD`
   (redirects to `/w/ws_<workspace>/transactions?...`; 20 per page, button wire:click `nextPage('page')`).
   "Filtered total" + "N transactions" is the receipt. Zero = done.
2. jasonwalk: read the category for those rows. READ-ONLY, on feynman through darlish:
   `cd ~/repos/braatzio-plan && v3/vault/remote-psql.sh -d "dbname=vault_jasonwalk options='-c coax.tenant=jasonwalk -c default_transaction_read_only=on'" -X -A -c "<sql>"`
   Table `ledger.c_ledger`: `posted_on, amount_cents, description` (CLEANED name, e.g. "Murphy USA"),
   `provider_description` (the RAW Plaid text Fintable shows, e.g. "MURPHY EXPRESS 8614"), `category`,
   `category_engine` (rule|model|human|misc), `in_books`. Match Fintable rows on
   `provider_description ~* '<text>'`, or on `(posted_on, amount_cents)` when the text differs.
   Never write to the vault from this job. Never a bare REFRESH. Rulings go through `v4/tools/apply-ruling.py`.
3. Fintable: one Description rule per merchant (shortest stable distinctive substring of the RAW text),
   category = jasonwalk's. Preview, check the count, save.
4. Re-list Uncategorized. Append what was added to `docs/receipts/fintable-rules-added-YYYYMMDD.tsv`.

## When jasonwalk has no category: the question goes to Jason (Wizard-of-Oz, Jason 2026-12-09T14:35Z)
A Fintable row whose jasonwalk line has no category is a borderline question. Jason is the human seat for every
tenant during Wizard-of-Oz mode. The keeper asks him, and only through this door:
1. Page ONLY a row the classifier TRIED AND ABSTAINED on: the jasonwalk line is in books, `category` is empty, and
   `ledger.autocode_decisions` holds an ABSTAIN for its a_id (rules lens and/or the L7 model). A row nobody tried yet
   (no decision row) waits for the next sync; it is not a question yet. Never guess a category and never write one.
2. Page through `~/Scripts/pager.py send --class hand` (key `fintable-keeper:<a_id>`, `--source scheduledClaude:fintable-mirror-keeper`,
   the four permit questions filled), so it lands in HANDS WAITING FOR JASON. One page per row, no bundles of rows.
3. Plain words to the human seat: payee, date, amount, and THE CLASSIFIER'S LEAN (its guesses and the reason it gave
   in `autocode_decisions`), e.g. "SNAP FINANCE, Dec 8, -$111.54: the classifier leaned Credit Card Payments
   (like Sezzle and Prosper) but was not sure. What is it?" Write categories as supercategory:category
   (`Owners Draw:Credit Card Payments`); say "supercategory", never "class". No internal names, no lens numbers, no relay through anyone else.
4. HIS REPLY IS THE ANSWER: it is applied on jasonwalk through `v4/tools/apply-ruling.py` (dry run, then `--commit`;
   the batch id is the undo), then the Fintable rule follows from jasonwalk as in the loop above. Close the page
   with `pager.py close <n> --verdict fixed`.
The product's own ask-the-owner machine (text-owner / text-reply) is kept, asleep behind the mode; this door does
not replace it.

## How Fintable matching works (unchanged, still true)
- Case-insensitive substring of the description. No ML. Punctuation and spacing count:
  'Disney Plus' misses `DisneyPLUS`; 'AT&T' misses `ATT*BILL PAYMENT`; 'USPS PO' misses `USPS.COM CLICKNSHIP`.
- Strip dates, POS prefixes (TST*, RF *, DD *), store numbers (#657, 8614, - 5170), state codes, apostrophes.
- Rules run top to bottom, LAST match wins; a short substring added later overrides earlier rules.
- Avoid substrings under ~5 chars unless the preview count proves them (`DCMC` fine; `UPS` saved 2026-12-05
  with 1 match in all history, but it would also catch UPSTART / GROUPS / CUPS: re-check it if a diff appears).
- Preview counts ALL matching history (categorized rows too) and shows only the first 10.
- Saving applies to all matching history and the future; manual category choices are kept.
- Rules are read-only once made. To change one: delete and recreate (delete does not un-categorize).
- $0.00 Authorization rows and refunds match the same substring; harmless.
- Shopify Balance may show doubled rows; Ally and the card feeds are 1:1.

## UI (verified 2026-12-05, built-in browser pane, viewport 800x453)
- Rules: `https://fintable.io/dash/v2/categorizer?tab=rules` -> `/w/ws_<workspace>/categorizer?tab=rules`.
- "New rule" -> modal "New rule" with "Description" preselected -> "Continue" -> "Description contains"
  textbox + "Categorize as" dropdown -> "Preview matches" -> "Review matches / Matched N transaction(s)"
  -> "Save and apply rule". New rules land at the END of the list (so they win).
- Livewire components: `livepage-rules`, `modal-rule` (fields text, cid, ruleType, step), `modal-run-rule`.
- GOTCHA: `[role=option]` exists TWICE per category (the page's "All categories" filter has a hidden twin).
  Click only the visible one (`e.offsetParent`), and require exactly one.
- GOTCHA: type the substring with real keystrokes (computer.type). form_input skips validation.
- GOTCHA: with the pane hidden, in-page timers are throttled: an async JS helper that awaits setTimeout
  blew the 50 s tool deadline. Do the waits with the browser tool's own `wait`, keep JS calls synchronous.
- GOTCHA: a batch of ~45 actions is the ceiling (about 3 rules); longer batches get cut mid-rule.
- GOTCHA: make JS helpers THROW on a bad state so the batch stops; a helper that only returns "ABORTED"
  lets the following blind clicks and keystrokes land on the page.
- Coordinates at 800x453: textbox (400,197), dropdown (400,268). Re-screenshot if the pane is resized.
- Don't read the whole rules page as text; pull lines containing ` » ` instead.
- "Apply all" and "Re-Sync" sit next to "New rule": never click them.

## Helpers (paste once per page load)
```js
window.__btn=(re)=>{const b=[...document.querySelectorAll('button')].filter(e=>re.test(e.innerText.trim())&&e.offsetParent);if(!b.length)return 'NOBTN';b[b.length-1].click();return 'clicked'};
window.__opt=(name)=>{const o=[...document.querySelectorAll('[role=option]')].filter(e=>e.innerText.trim()===name&&e.offsetParent);if(o.length!==1)return 'OPTS:'+o.length;o[0].scrollIntoView({block:'center'});o[0].click();return 'clicked'};
window.__modal=()=>{let b=[...document.querySelectorAll('button')].find(e=>/Save and apply rule/.test(e.innerText)&&e.offsetParent);if(!b)return 'NO SAVE BTN';let n=b;while(n&&!/Review matches/.test(n.innerText))n=n.parentElement;return n?n.innerText.replace(/\n+/g,' ; ').slice(0,1500):'NOMODAL'};
// guarded versions throw; __save(n) saves only when "Matched n transaction" is on screen
const die=m=>{window.__abort=m;throw new Error(m)};
window.__b=(re)=>{if(window.__abort)throw new Error('ABORTED');if(__btn(re)==='NOBTN')die('NOBTN '+re);return 'ok'};
window.__o=(n)=>{if(window.__abort)throw new Error('ABORTED');const r=__opt(n);if(r!=='clicked')die('OPT '+n+' '+r);return 'ok'};
window.__save=(n)=>{if(window.__abort)throw new Error('ABORTED');const t=__modal();const m=t.match(/» (.+?) ; Matched (\d+) transaction/);if(!m||+m[2]!==n)die('MISMATCH want '+n+' :: '+t);__btn(/^Save and apply rule$/);return 'SAVED '+t.split(' ; ')[2]+' = '+m[2]};
```
Per rule: `__b(/^New rule$/)` wait 2 -> `__b(/^Continue$/)` wait 2 -> click textbox -> type -> click dropdown
wait 2 -> `__o('<Category>')` wait 1 -> `__b(/^Preview matches$/)` wait 3 -> `__save(<expected N>)` wait 4.
Expected N = how many Uncategorized rows carry that merchant. A mismatch stops the batch: read it.

## Categories (Fintable, 2026-12-05) and where they differ from jasonwalk
- COGS: COGS
- Expense: Assistant Expense, Business Debt Payback, Business Utilities, Delivery Service Expense,
  Designer Expense, Driver Expense, HR Expense, Marketing, Rents, SaaS, Supplies, Tax, License & Fees
- Income: Income, Interest Income, Misc Income, Outside Owner Income
- Owners Draw: Anie, Auto Insurance, Computing, Crafts, Credit Card Payments, Dance Class Expense,
  Entertainment, Gifts, Groceries & Dining, Health Insurance, Home Maintenance, Insurance, Medical & Vets,
  Mortgage, Property Taxes, Savings, Utilities, Vehicle Expense, Home Improvement, Miscellaneous
- Transfer: Transfer Bucket
- DIFFERENCE: `Miscellaneous` sits under Owners Draw in Fintable but under header `expense` in jasonwalk
  (migration 079_autocode_misc). Category names agree; only the group differs. Jason's call.
- If jasonwalk uses a category Fintable lacks: Categories tab -> "New category" -> Name -> Group (pick the
  EXISTING group from the autocomplete) -> "Create category".

## Doors into Fintable
- **Official MCP connector `Fintable` (https://fintable.io/mcp), connected on feynman's account 2026-12-05. USE THIS FIRST.**
  Tools are `mcp__Fintable__*`. Default workspace = "jason c braatz's Primary Workspace"
  (`ws_01KZRRNGPJM1YWS7621Z869E46`); a second one, "Stephanie Braatz", exists: never touch it from this job.
  Measured 2026-12-05 (reads only):
  - Uncategorized: `list_transactions {category_ids:["uncategorized"], date_from:"YYYY-MM-DD", limit:500}`.
    Rows carry `id`, `date`, `amount`, `description` (the raw text rules match), `merchant`, `category`,
    `category_manual_override`.
  - Preview a substring: `list_transactions {q:"<substring>"}` and count the rows (q also searches `merchant`,
    so read the descriptions). This replaces the UI's "Preview matches".
  - `get_categorizer_status {include:"coverage"}` -> total / categorized / uncategorized / manual_override.
  - Category ids: `list_categories` (e.g. Supplies = `supplies_m2XD9FYZKp`).
  - Write: `create_rule {type:"simple", text:"<substring, 3-128 chars>", category_id:"<id>"}`. UNLIKE the UI's
    save, this queues a FULL ordered all-rules pass plus destination exports (poll `get_categorizer_status`
    until `settled`). Full passes are routine (version 731 on 2026-12-05), but compare coverage before/after.
    EXERCISED 2026-12-05 13:20Z with a canary rule (`ZZ-KEEPER-CANARY-7f3a9c41e2b85d06` -> Miscellaneous,
    id a3637c57-e025-403b-8611-19e357aca54a, priority 304; matches nothing, leave it): pass 732 settled in
    under a minute, coverage identical, and `list_transactions {order:"updated", updated_since:...}` showed
    ZERO transactions touched. A full pass over the current rulebook is a no-op on settled history.
    The Airtable destination export was queued by it (still pending a minute later).
  - Never call: `delete_*`, `bulk_categorize` with dry_run=false, `get_integrations` (it is not read-only),
    `feedback`, `start_sync`, workspace/invitation tools, `update_account`.
- Built-in browser session (what the 20 rules of 2026-12-05 used): RETIRED as a door for the keeper
  (Jason 2026-12-05: a backup that can expire is not a backup). The UI notes above are history.
- `jasoncbraatz/fintable-mcp` (this repo): Livewire writer with post-verify, needs FINTABLE_COOKIES.

## State on 2026-12-05
303 rules (299 simple incl. the canary + 4 advanced). Uncategorized over 2025-12-05..2026-12-05: 0.
jasonwalk had 0 uncategorized of 5,515 in-books rows in the same window.
Fintable via MCP: 10,043 transactions, 10,043 categorized, 14 manual overrides.
