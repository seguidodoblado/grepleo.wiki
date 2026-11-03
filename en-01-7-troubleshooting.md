# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "The Apify token is missing" | There is no token yet. Add it in **Preferences** and press **Check connection**. |
| "No keyring available" | A secret service is missing. Install and start GNOME Keyring (`gnome-keyring`) or KWallet and log in again. |
| "The Apify token is not valid" (401) | Mistyped or revoked token. Copy a new one from *Settings → API & Integrations* in Apify. |
| Error 402 or "no balance" | The plan's monthly credit is used up. Wait for the next cycle or upgrade the plan in Apify. |
| "Apify limits requests" (429) | Too many searches in a row. Wait a little. |
| "The search took too long" (408) | Apify cut the run. Reduce offers per source or repeat the search. |
| A source returns nothing | The Actors are community ones and may change or stop working. Try the other sources and check the Actor on Apify. |
| Almost everything is "?" on InfoJobs | Expected: InfoJobs only gives a summary card, without the full description. |
| The fit doesn't reflect an offer that does match | The evaluation works on words. Add synonyms with `|` to the requirement (`CRM|Salesforce`). |
| The overview is empty | There are no offers with a full description in the sample; include Indeed or LinkedIn. |
| It opens in English or Spanish unexpectedly | **Preferences → Language**, then restart (done automatically on accept). |
| Odd theme or icons | **Preferences → Theme** (System, Light, Dark). |

To report a bug, open an [issue](https://github.com/seguidodoblado/grepleo/issues) with the version (**About
Grepleo**) and the message. Don't paste your token. See also: [Usage guide](en-01-5-usage-guide).
