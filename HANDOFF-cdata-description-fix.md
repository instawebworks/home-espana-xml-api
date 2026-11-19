# Handoff: CDATA description fix (home-espana-xml-api)

2026-11-03 · Emranul Hassan

## Summary

Property descriptions in the outgoing XML feeds showed as `{'_cdata':' ... '}` with literal `\n`, `\u2022` and `&#13;&#13;`. Code fix is pushed to `main` (commit `47ea3b7`), 13 products are cleaned in CRM and DB, and 72 other DB records are still affected.

**Root cause:** the source feed `propertyportalmarketing.com/xml/homeespana-merge-5.xml` started wrapping `<desc><en>` (and es/fr/nl) in `<![CDATA[...]]>`. xml-js parses CDATA as `{ _cdata }`, not `{ _text }`. The sync line `valueFromXML?._text || valueFromXML` then sent the whole object to Zoho, which stored it as a JSON string in `Full_description`. A Zoho workflow translated it (German, Spanish, Dutch, Polish) with the wrapper kept, and Zoho built `xml_data` from those fields.

The feed text also uses literal `&#13;` entities inside CDATA as paragraph markers. These are text, not real line breaks.

## Code fix

Commit `47ea3b7` on `main` (pushed 2026-11-03) changes only `routes/xml/index.js`. The fix covers `/syncproperties`, `/syncpropertiesnew` and `/syncpropertyportalmarketing`.

- **CDATA read:** the default value line is now `cleanXmlText(valueFromXML?._text ?? valueFromXML?._cdata ?? valueFromXML)`.
- **New helper `cleanXmlText`** (top of file): turns `&#13;`, `&#xd;` and `\r` into `\n`, trims trailing spaces before line breaks, and caps runs at `\n\n`. Paragraphs get one blank line between them, the same format as records that were never affected.
- **Verified:** live feed ref `SVM37529` gives `"...El Valle Golf Resort\n\nWe are pleased to present..."`, and `node --check` passes.

Deploy runs through Vercel's GitHub integration (`vercel.json` has `github.enabled: true`), but it has not been confirmed: `gh` is not logged in and the Vercel CLI is not installed here.

## Data fixes done

13 products were cleaned in Zoho CRM (Products module) on 2026-11-03. Each update ran with `trigger: ["workflow"]`, so Zoho re-translated and pushed fresh `xml_data` to the DB. All 13 were checked afterwards: no `_cdata`, no `&#13;`, and line breaks present in `<desc>`.

| Product | CRM record id | Fields cleaned |
| --- | --- | --- |
| MH-30SVM37529 | 408043000186060455 | en, de, es, nl, pl |
| MH-30SVM751031 | 408043000186055379 | en, de, es, nl, pl |
| MH-30SVM5151 | 408043000186020461 | en, de, es, nl, pl |
| MH-30SVM47347 | 408043000186029666 | en, de, es, nl, pl |
| MH-30SVM5150 | 408043000185991404 | en, de, es, nl, pl |
| MH-30SVM51048 | 408043000186014455 | en, de, es, nl, pl |
| MH-30SVM51041 | 408043000185951512 | en, de, es, nl |
| MH-30SVM751032 | 408043000186015670 | en, de, es, nl |
| MH-30SVM51049 | 408043000186023457 | en, de, es, nl |
| MH-30SVM51045 | 408043000186029616 | en, de, nl |
| MH-30SVM751034 | 408043000186008399 | en, de, nl |
| MH-30CEH291026 | 408043000186015724 | en, de, nl |
| MH-30CEH2910261 | 408043000186014403 | en, de, nl |

Field key: en = `Full_description`, de = `Full_desc_German`, es = `Full_desc_Spanish`, nl = `Full_desc_Dutch`, pl = `Full_desc_Polish_Long`. A field not listed had no `_cdata` and was left alone.

Re-translation changed some wording, for example German "viel Tageslicht" became "das reichlich einfallende Tageslicht".

MH-30SVM751634 and MH-30SVM751757 were on the request list but were already clean (Live rows), so they were not changed. Each also has an older Archived DB row using `&lt;br /&gt;`; archived rows are not in the feeds.

## Open items

- [ ] Confirm the Vercel production deploy of `47ea3b7` is live. If a scheduled sync runs before the deploy, the old code breaks descriptions again.
- [ ] Decide on the 72 other DB records that still contain `{'_cdata'`. The next `/syncpropertyportalmarketing` run after the deploy should fix those from that feed; others can be fixed now with `fix-crm.js`.
- [ ] Check `NCB-664348EX` (Archived, March 2026): it has `_cdata` too but likely came from a different source, so the sync will not fix it.
- [ ] Optional: `cleanXmlText` does not strip `&amp;nbsp;` or leading spaces in feed text (seen in the Spanish text for SVM37529).
- [ ] Find where the sync schedule lives. It is not in this repo (`vercel.json` has no crons), likely a Zoho schedule.

Related bugs already listed in `todo.md`: `crmJSON = {}` is never filled in, so every field is re-sent on every sync run (item A).

## Scripts and backups

All files are in the session scratchpad on the dev machine: `C:\Users\EMRANU~1\AppData\Local\Temp\claude\cb1e2e50e72c3f31\f57b4eb9-fb0a-4505-9e08-c7fe658616ae\scratchpad\`. This is a temp folder, so copy anything worth keeping.

| File | Purpose |
| --- | --- |
| `fix-crm.js` | Cleans the 5 description fields of one CRM Products record; dry run unless `--apply` |
| `fix-desc.js` | Cleans `xml_data` for one product directly in the DB; dry run unless `--apply` |
| `<recordId>.crm.backup.json` | Original CRM field values, one per updated record |
| `MH-30SVM37529.xml_data.backup.xml` | Original DB `xml_data` for the first test record |
| `targets.txt`, `todo.txt`, `log-<product>.txt` | Product to record-id map and per-product run logs |

Re-run for one more product:

```
node fix-crm.js "C:/dev/GitHub/home-espana-xml-api" <crmRecordId>           # preview
node fix-crm.js "C:/dev/GitHub/home-espana-xml-api" <crmRecordId> --apply   # write
```

The CRM record id is `crm_record_id` in the DB `properties` table. Both scripts read `.env` from the repo (`ACCESS_TOKEN_URL`, `EASY_PLUGINZ__DB_URL`). After a CRM update, wait for Zoho's push and check the DB row; use `fix-desc.js` only if `xml_data` still has `_cdata`.

---

# Handoff: Urbimed Region, garage and parking rules

2026-11-19 · Emranul Hassan

## Summary

The client (Tony Little) reported three problems with `<feed_agent>Urbimed</feed_agent>` properties. Region and the garage/parking mapping are fixed in code and pushed to `main`; the photos problem is not started.

| # | Client issue | State |
| --- | --- | --- |
| 1 | Photos not copied to the Bunny server (links still point at `www.urbimed.com`) | Open, to be checked later |
| 2 | Region not populated | Fixed in code, live records updated |
| 3 | `<feature>garage</feature>` and `<feature>parking</feature>` causing website issues | Fixed in code, see rules below |

## Code changes

Commits `955418f` and `3dd0766` on `main` (pushed 2026-11-19) change only `routes/xml/index.js`, in `/syncpropertyportalmarketing`, for Urbimed properties only.

- **Region:** always set to `COSTA BLANCA NORTH`. The feed only gives `<province>Alicante</province>` and this handler never mapped Region. The client wrote "NORTH COSTA BLANCA"; the CRM picklist value is `COSTA BLANCA NORTH`.
- **garage:** `<feature>garage</feature>` now sets `Garage = "Private"` (was `"YES"`). The `garage` entry was removed from `urbimedFeatureMap`.
- **parking:** `<feature>parking</feature>` is ignored, so `Parking` is not set. Before, the generic feature loop set it to `"NO"`. The client first asked for `Parking = "Garage"` and then, in a second email the same day, asked for the feature to be ignored.

Only `node --check` was run. The sync was not run end to end and the Vercel deploy is not confirmed.

## Live records

There are 7 Live Urbimed products in CRM (Products module, `Product_Name` starts with `NCBK-01UV-`). Three were updated on 2026-11-19 with `trigger: ["workflow"]`:

| Product | CRM record id | Change |
| --- | --- | --- |
| NCBK-01UV-Alborcer | 408043000167412091 | Region set to `COSTA BLANCA NORTH` |
| NCBK-01UV-Catalunya | 408043000181083028 | Region set to `COSTA BLANCA NORTH` |
| NCBK-01UV-Ifach | 408043000167486090 | Garage set to `Private` |

Values after the update:

| Product | Region | Garage | Parking |
| --- | --- | --- | --- |
| NCBK-01UV-Alborcer | COSTA BLANCA NORTH | Private | Garage |
| NCBK-01UV-Alcipe | COSTA BLANCA NORTH | Private | Garage |
| NCBK-01UV-Sorolla | COSTA BLANCA NORTH | Private | Garage |
| NCBK-01UV-Ifach | COSTA BLANCA NORTH | Private | empty |
| NCBK-01UV-Hebe | COSTA BLANCA NORTH | empty | Off Road |
| NCBK-01UV-Catalunya | COSTA BLANCA NORTH | empty | empty |
| NCBK-01UV-Rigel | COSTA BLANCA NORTH | empty | empty |

The `Parking` values on Alborcer, Alcipe, Sorolla and Hebe, and `Garage = "Private"` on Alborcer and Sorolla (their feed entries have no `garage` feature), were set by hand in CRM on the morning of 2026-11-19. They were left as they are on purpose. The sync never clears a field, so they stay until someone changes them.

## Open items

- [ ] Photos to Bunny. This repo writes the feed image URLs straight into `Photos` for every agent and has no Bunny code, so the copy happens somewhere downstream (likely a Zoho function on `Property_Update_Log`) and is not running for Urbimed. Not investigated.
- [ ] Confirm the Vercel production deploy of `955418f` and `3dd0766`.
- [ ] Check that the website and the DB `xml_data` picked up the three CRM updates.

## Notes for next time

- `Feed_Agent` is not a field on Products, so records cannot be searched by it. Find Urbimed records with COQL on `Product_Name like 'NCBK-01UV-%'`. Older archived ones use `NCBK-01-UV-`.
- In the current feed there are 9 Urbimed properties; 2 have `<price>0</price>` (UV-Jucar, UV-Centaure) and are skipped by the sync.
- The CRM access used here comes from `ACCESS_TOKEN_URL` in `.env`. The Zoho CRM MCP connectors in Claude point at a different org.
