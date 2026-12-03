# Hend Scorekeeper v32

Changes:
- IndexedDB primary save with localStorage backup.
- Autosaves every 2 seconds and when the app is closed/paused.
- Manual Save button.
- More Details now says minimum win level needed each remaining round.
- Winner is shown immediately after the 9th round is scored.
- Final winner stays visible in Standings.

GitHub:
Replace/upload index.html, manifest.json, service-worker.js, and icons folder.

## Android APK (android/ folder)
Copy of the iPhone "حاسبة الهاند" layout. Built by GitHub Actions; download `HendCalculator.apk` from Releases.

Scoring:
| Type | Value | Winner |
|---|---|---|
| هند | 200 | −60 |
| جوكر / كلر | 400 | −120 |
| جوكر كلر | 800 | −240 |
| جوكرين كلر | 1200 | −360 |
| جوكرين حكم | 1600 | −480 |
| تخليصة | 100 | −30 |

- Winner gets −30% of the value. Other players pay the full value.
- A player who laid down (نزول) pays cards-in-hand × (value ÷ 100).
- Win from another player's card: that player pays +50.
- 9 rounds. Lowest total wins.
