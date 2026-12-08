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
| Almost everything is "?" on an offer | It is a summary card: its source did not bring the full description. It should no longer happen with InfoJobs; InfoJobs offers stored with the previous Actor stay summarized until you repeat the search without “Solo novedades”. |
| The fit doesn't reflect an offer that does match | The evaluation works on words. Add synonyms with `|` to the requirement (`CRM|Salesforce`). |
| The overview is empty | There are no offers with a full description in the sample; include Indeed or LinkedIn. |
| The Map tab tells you to install a package | `gir1.2-shumate-1.0` is missing: `sudo apt install gir1.2-shumate-1.0` and restart Grepleo. |
| The map looks grey or has no images | No connection, or OpenStreetMap does not answer: the points stay in place and the images arrive when the network is back. |
| Points are missing and it says “could not keep looking” | Nominatim did not answer or limited the requests: what was found is stored; open the tab again later and it continues. |
| It opens in English or Spanish unexpectedly | **Preferences → Language**, then restart (done automatically on accept). |
| It does not open, or the window closes and the application keeps running | A stuck process may remain and keep the single instance: launching the application again only notifies that process and no window appears. Close it with `pkill -f '^grepleo -m grepleo'` and open it again. Before that, if you can, ask it to dump what it is doing with `pkill -USR1 -f '^grepleo -m grepleo'`: it is written to the log. |
| The application closes abruptly | Look at the end of `~/.local/share/grepleo/grepleo.log`: a *Fatal Python error: Segmentation fault* with its trace says where it crashed. When reporting, attach those lines. |
| A failure you cannot see | Errors are saved in `~/.local/share/grepleo/grepleo.log` (launched from the menu, its error output would go to `/dev/null`). When reporting a failure, attach the last lines. From a terminal (`grepleo`) errors appear in it. |
| The accent stays floating and the letter is lost (IBus and GTK 4) | Fixed in 0.1.1: upgrade. |
| I cannot type in Japanese, Chinese or Korean | If the session uses `GTK_IM_MODULE=ibus`, Grepleo uses GTK's built-in input method, so IBus engines do not work inside the application. Accents, ñ, Compose and layout switching do. |
| Odd theme or icons | **Preferences → Theme** (System, Light, Dark). |

To report a bug, open an [issue](https://github.com/seguidodoblado/grepleo/issues) with the version (**About
Grepleo**) and the message. Don't paste your token. See also: [Usage guide](en-01-5-usage-guide).
