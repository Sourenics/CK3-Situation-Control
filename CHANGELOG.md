# Changelog

## 1.2.3

- Updated for CK3 1.21.1. The game no longer counts new buildings in castles and cities towards the Iberian Struggle, so the five options that fired those two catalysts are gone: Opportunity towards Hostility and towards Conciliation, Hostility towards Compromise, Compromise towards Opportunity and Conciliation towards Compromise. Without this update, those options added no points.
- The other 55 Iberian Struggle options were checked against 1.21.1 and still match their phase and points. The catalysts and points of The Christian Church, the Dynastic Cycle and the Iranian Intermezzo are unchanged in 1.21.1.

## 1.2.2

- Updated for CK3 1.21 (*Silk & Silver*). In the Iberian Struggle, the catalyst for improving the development of a county of a different faith or culture is now the 1.21 one for prosperity, with the same points. Without this update, that option did nothing and filled `error.log` with errors.
- Every other catalyst, point value and phase was checked against 1.21 and is unchanged.

## 1.2.1

- Fixed the catalyst pages overflowing the event window: with many catalysts, the last options (such as "Close") fell outside the window and the description was hidden.
- Catalyst pages now show up to 5 catalysts each. "More catalysts…" cycles through the pages and returns to the first one after the last, so the separate "Previous catalysts…" option is no longer needed.
- Shorter hint at the top of the catalyst pages, so the current phase, target and intensity stay visible.

## 1.2.0

- Full Spanish translation of the mod's own texts (menus, descriptions, tooltips and message settings).
- Localization files for French, German, Russian, Polish, Korean, Simplified Chinese and Japanese, showing the English texts, so no raw keys appear in those languages.

## 1.1.0

- Catalyst filter verified against the game's `common/` and `events/` folders: each catalyst is classified by where the game actually fires it.
- Added 18 character-driven catalysts that were wrongly excluded. They include titles bestowed by the Head of Faith, theocratic dynasties, Great Holy Wars against Christians, civil wars, pagan raids, Mass Rite Conversion, movements gaining power, Grand Secretariat autonomy and coronation outcomes.
- Removed 2 catalysts the game fires passively when a county changes faith ("Jerusalem is no longer Christian", "A Christian holy site is no longer Christian").
- Added a license notice inside the mod folder.

## 1.0.0

- First public release.
- Supports The Christian Church, the Dynastic Cycle, the Iberian Struggle and the Iranian Intermezzo.
- Official game names for phases and catalysts, exact point values and phase thresholds.
- Silent mode for situations, and a dedicated "Situation Control" message category for struggle notifications.
