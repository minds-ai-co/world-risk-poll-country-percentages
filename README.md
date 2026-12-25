# World Risk Poll: answer percentages per country, 2019 to 2025

Country-level answer percentages for the Lloyd's Register Foundation World Risk Poll, waves 2019, 2021, 2023 and 2025: 545 country surveys, 31,271 country-question results.

**Source:** Lloyd's Register Foundation World Risk Poll, https://github.com/lrfoundation/world_risk_poll_data. Copyright © Lloyd's Register Foundation. Fieldwork by Gallup. Licensed under CC BY-SA 4.0.

**What was changed:** Minds computed the weighted share of each answer per country and question from the respondent files. No respondent-level data is included. Income, employment and demographic items are left out, and so are questions with fewer than 30 respondents or without published wording.

**Licence of these files:** Creative Commons Attribution-ShareAlike 4.0 International, https://creativecommons.org/licenses/by-sa/4.0/. You may use, adapt and share them, including commercially, if you name the source and share adaptations under the same licence. Provided as is, without warranty. Lloyd's Register Foundation does not endorse this work.

## Files
- `surveys.csv`: one row per country and wave, with fieldwork dates, sample size, population and notes on limits.
- `percentages-2019.csv`, `-2021`, `-2023`, `-2025`: one row per answer. `share` is a fraction of 1, `respondents` is the unweighted number of people with an answer, `asked_of` names the group if not everyone was asked. `survey_id` links to `surveys.csv`.

Answers in parentheses were volunteered, not read out. Text such as `[country]` is a fill-in kept as printed in the questionnaire.
