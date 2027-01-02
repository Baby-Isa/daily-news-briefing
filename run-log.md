# Run log

One line per day, most recent first. Written by the pipeline itself as close
to its last action as possible, whether the day succeeded or not, so a bad
run leaves a trace here instead of vanishing with the session that hit it.

This file exists because the 22 September run drafted a real episode, then
hit a push failure, and left no record anywhere - not in the repo, not
reliably in the push notification. It was found only because the owner
happened to ask why nothing had arrived. See HANDOFF.md section 8d for the
full diagnosis and fix.

**Read this before trusting a "quiet" day.** No entry for today by the time
you'd expect one is itself a signal - it means either the run has not fired
yet, or it failed before reaching the point where it could write even this.

## Format

`YYYY-MM-DD — STATUS — one line on what happened.`

STATUS is one of: **OK** (episode drafted, verified, pushed, render
confirmed), **PARTIAL** (pushed but one check failed, e.g. render not
confirmed or a source count looked wrong), **FAILED** (did not reach a
pushable state - say why, as specifically as you can: rate limit, a blocked
permission, a subagent error, something else).

## Log

- 2027-01-02 — OK — 1106 words, major US-Israeli strikes on Iran and the oil read-through lead; other checks passed. DRIFT: sections are out of order; follow the order in brief-config.json (deliberate: Conflict and security runs before Politics under the spec priority override, a major war escalation, checked and applies).
- 2027-01-01 — OK — 1136 words, New Year trade barriers, the UK price cap rise and US trade powers ahead of the new Congress lead; all checks passed, no drift lines.
- 2026-12-31 — OK — 1042 words, Iran strike talks, Fed minutes and the US copper tariff lead; all checks passed, no drift lines.
- 2026-12-30 — OK — 1108 words, Houthi warnings on Saudi Red Sea ports, Cuba fallout and China's car subsidy plan; all checks passed, no drift lines.
- 2026-12-29 — OK — 1142 words, Tuesday brief, the Cuba strike and Trump's pre-Congress moves lead; all checks passed, no drift; eleven failed feed entries flagged on air.
- 2026-12-28 — OK — 1054 words, Monday brief, the three-sided squeeze on the AI boom and the chip bill becoming law lead; all checks passed, no drift; eleven failed feed entries flagged on air; dedented one story thread.
- 2026-12-27 — OK — 1108 words, Sunday brief, three Middle East fronts and China rare-earth penalties lead; on-air S-400 correction; all checks passed, no drift; ten failed feed entries flagged on air.
- 2026-12-26 — OK — 1132 words, Boxing Day brief, the end of the holiday truce and rearmament costs lead; all checks passed, no drift; moved the first story thread out of the header example slot; nine failed feed entries flagged on air.
- 2026-12-25 — OK — 1122 words, Christmas Day brief, chip controls and the fuel bill lead; all checks passed, no drift; nine failed feed entries flagged on air.
- 2026-12-24 — OK — 1155 words, US-China truce extension and hot PCE inflation lead; all checks passed, no drift; seven sources failed and were flagged on air.
- 2026-12-23 — OK — 1125, Iran escalation warning and chip controls lead; Starship double catch, Eastwood; all checks passed, no drift.
- 2026-12-22 — OK — 1104 words, Tuesday brief; all checks passed, no DRIFT lines; three sources failed (CoinDesk, GN robot vacuums, JURIST) and were flagged on air.
- 2026-12-21 — OK — 1092 words, Monday brief; all checks passed, no DRIFT lines; four sources failed (CoinDesk, GN robot vacuums, JURIST, Skift Meetings).

- 2026-12-20 — OK — 1153 words, Sunday brief; no DRIFT lines; CoinDesk (Chainlink), Euronews, robot-vacuum, JURIST, MercoPress and Skift Meetings feeds failed and were flagged on air.
- 2026-12-19 — OK — 1207 words, Saturday brief; no DRIFT lines; CoinDesk (Chainlink), robot-vacuum, JURIST and Skift Meetings feeds failed and were flagged on air.
- 2026-12-18 — OK — 1185 words, Friday brief; no DRIFT lines; CoinDesk (Chainlink), robot-vacuum and JURIST feeds failed and were flagged on air.
- 2026-12-17 — OK — 1192 words, Thursday brief; no DRIFT lines; CoinDesk (Chainlink), Euronews, robot-vacuum, JURIST and NPR Climate feeds failed and were flagged on air.
- 2026-12-16 — OK — 1179 words, Wednesday brief; no DRIFT lines; CoinDesk (Chainlink) and robot-vacuum feeds failed and were flagged on air.
- 2026-12-15 — OK — 1221 words, Tuesday brief; no DRIFT lines; CoinDesk (Chainlink) and robot-vacuum feeds failed and were flagged on air.
- 2026-12-14 — OK — 1118 words, Monday brief; no DRIFT lines; CoinDesk (Chainlink) feed failed and was flagged on air.
- 2026-12-13 — OK — 1065 words, Sunday brief; no DRIFT lines; CoinDesk and robot-vacuum feeds failed and were flagged on air.
- 2026-12-12 — OK — 1191 words, Saturday edition, two failed sources (CoinDesk, GN robot vacuums) noted on air; all checks passed, no DRIFT lines.
- 2026-12-11 — OK — 1187 words, Friday edition, three failed sources (CoinDesk, Decrypt, GN robot vacuums) noted on air; all checks passed, no DRIFT lines.
- 2026-12-10 — OK — 1141 words, Thursday edition, four failed sources (CoinDesk, Euronews, GN robot vacuums, Skift Meetings) noted on air; all checks passed, no DRIFT lines.
- 2026-12-09 — OK — 1144 words, Wednesday edition, three failed sources (CoinDesk, The Block, Skift Meetings) noted on air; all checks passed, no DRIFT lines.

- 2026-12-08 — OK — 1153 words, Tuesday edition, one failed source (CoinDesk) noted on air; all checks passed, no DRIFT lines.
- 2026-12-07 — OK — 1166 words, Monday edition, one failed source (CoinDesk) noted on air; all checks passed, no DRIFT lines.
- 2026-12-06 — OK — 1061 words, Sunday edition, one failed source (CoinDesk) noted on air; all checks passed, no DRIFT lines.
- 2026-12-05 — OK — 1230 words, Saturday edition, two failed sources (CoinDesk, Green Queen) noted on air; all checks passed, no DRIFT lines.
- 2026-12-04 — OK — 1065 words, Friday edition, two failed sources (ArchDaily, Euronews) noted on air; all checks passed, no DRIFT lines.
- 2026-12-03 — OK — 1212 words, Thursday edition, one failed source (NYT Space) noted on air; all checks passed, no DRIFT lines.
- 2026-12-02 — OK — 1076 words, Wednesday edition, one failed source (NYT Space) noted on air; all checks passed, no DRIFT lines.
- 2026-12-01 — OK — 1150 words, Tuesday edition, one failed source (CSM Culture) noted on air; all checks passed, no DRIFT lines.
- 2026-11-30 — OK — 1075 words, Monday edition, one failed source (CSM Culture) noted on air; all checks passed, no DRIFT lines.
- 2026-11-29 — OK — 1089 words, Sunday edition, many failed sources (Google News and Agronomics feeds, AllAfrica, Dawn, Pulitzer) noted on air; all checks passed, no DRIFT lines.
- 2026-11-28 — OK — 1154 words, Saturday edition, one failed source (Euronews) noted on air; all checks passed, no DRIFT lines.
- 2026-11-27 — OK — 1149 words, Friday edition, no failed sources; all checks passed, no DRIFT lines, hedged items within limit so no trim needed.
- 2026-11-26 — OK — 1199 words, Thursday edition, one failed source (Google News robot vacuums, projectors) noted on air; all checks passed, no DRIFT lines.
- 2026-11-25 — OK — 1145 words, Wednesday edition, two failed sources (Euronews, Google News robot vacuums) noted on air; all checks passed, no DRIFT lines.
- 2026-11-24 — OK — 1183 words, Tuesday edition, one failed source (Google News robot vacuums, projectors) noted on air; all checks passed, no DRIFT lines.
- 2026-11-23 — OK — 1060 words, Monday edition, two failed sources (Euronews, NYT Space) noted on air; all checks passed, no DRIFT lines.
- 2026-11-22 — OK — 1098 words, Sunday edition, AI server price rises lead the big picture, no failed sources; all checks passed, no DRIFT lines.
- 2026-11-21 — OK — 1141 words, Saturday edition, Dutch court blocks BYD Ti seven in the EU, no failed sources; all checks passed.
- 2026-11-20 — OK — 1447 words, Friday edition, critical minerals and rice colour in the Editorial picks, GN Hydgene and Google News OriginTrail flagged in the closing line; all checks passed.
- 2026-11-19 — OK — 1149 words, early (03:30 UTC) draft, re-published ~05:45 UTC with owner feedback plus overnight news (IEA, Shenzhen summit, Hegseth in Caracas, IMF debt, Deutsche Bank Italy) (one-joke weather, connect-line opener, voice 0.9x) under the editor note (shorter, big-picture passage, short weather jokes), refreshed version follows at 06:00; CSM Culture and Google News OriginTrail stale and flagged in the closing line; all checks passed.
- 2026-11-18 — OK — 1400 words, Wednesday edition, leg-day rain weather opener and a West Bank, Sri Lanka and migration New Lines close, Google News OriginTrail feed stale and flagged in the closing line; all checks passed.
- 2026-11-17 — OK — 1424 words, Tuesday edition, Philippine Airlines 787-10 order and Mercedes VLE minivan, Google News acquisitions feed failed (429) and is flagged in the closing line; all other checks passed.
- 2026-11-16 — OK — 1337 words, Monday edition, Panasonic camera tease and Audi A2 revival, heavy rain through Tuesday; all checks passed, no sources failed.
- 2026-11-15 — OK — 1434 words, Sunday edition, Starship upper stage caught on the tower, Sunday and Monday rain; all checks passed, no sources failed.
- 2026-11-14 — OK — 1407 words, Saturday edition, last dry day then heavy rain Sunday and Monday; all checks passed, no sources failed.
- 2026-11-13 — OK — 1333 words, Friday edition, Friday-the-thirteenth weather: dry and clear through Saturday then rain from Sunday; all checks passed, no sources failed.
- 2026-11-12 — OK — 1388 words, Thursday edition, clear and dry through Saturday then rain from Sunday; all checks passed, no sources failed.
- 2026-11-11 — OK — 1382 words, Wednesday edition with editorial picks, international break quiet on the Arsenal front; all checks passed, no sources failed.
- 2026-11-10 — OK — 1444 words, Tuesday edition, cloudy with heavy rain and fog alert then dry Thursday and Friday; all checks passed, no sources failed.
- 2026-11-09 — OK — 1334 words, Monday edition with editorial picks, fog then dry start before heavy rain Tuesday and Wednesday; all checks passed, no sources failed.
- 2026-11-08 — OK — 1326 words, Sunday edition with editorial picks, cloudy start then heavy rain Tuesday; all checks passed, no sources failed.
- 2026-11-07 — OK — 1239 words, Saturday edition with editorial picks, dry cloudy day then rain from Tuesday, Stephen Miller replacing Susie Wiles as chief of staff; no sources failed.
- 2026-11-06 — OK — 1391 words, Friday edition with editorial picks; all checks passed, no sources failed.
- 2026-11-05 — OK — 1427 words, Thursday with cloudy weather and Friday rain ahead, US midterm fallout over Iran war funding and Speaker Johnson stepping back from leadership; Green Queen failed (HTTP 403).
- 2026-11-04 — OK — 1406 words, Wednesday with cloudy weather and Friday drizzle ahead, US midterm results projected, Herzog starting consultations in Israel and Arsenal at Slavia Prague; no sources failed.
- 2026-11-03 — OK — 1377 words, Tuesday with fair weather and a repeat of one point four millimetres on Saturday, Arsenal at Slavia Prague, Boom's Overture missing its target and Aave adopting Chainlink pricing; no sources failed.
- 2026-11-02 — OK — 1421 words, Monday with Arsenal's first Anfield win in fourteen years, Iraq's fuel shortage under the Hormuz closure and AI token costs outside English; no sources failed.
- 2026-11-01 — OK — 1357 words, Sunday with fog warnings across England and Wales, US election two days out, Arsenal at Liverpool and Mada Masr fined three million pounds; no sources failed.
- 2026-10-31 — OK — 1432 words, Halloween Saturday with a dry day then a Sunday relapse to drizzle, Arsenal at Liverpool and a BPC one fifty-seven longread; no sources failed.
- 2026-10-30 — OK — 1427 words, Israel final results with Netanyahu's bloc at fifty-three seats and Likud calling the vote stolen, US early vote past forty-three million, a dry Saturday for Halloween then a Sunday heating war; no sources failed.
- 2026-10-29 — OK — 1444 words, Israel count at ninety percent with neither bloc at sixty-one, a screensaver-flat weather run with drizzle only on Sunday; no sources failed.
- 2026-10-28 — OK — 1395 words, Israel election result pending with neither bloc at sixty-one, Flavio Bolsonaro leaving Brazil against a court order, UK Budget at lunchtime, Arsenal out of the League Cup to Fleetwood; no sources failed.
- 2026-10-27 — OK — 1439 words, Serbia's opposition winning an outright majority, Lula winning a fourth term in Brazil, Trump's one million dollar voter-fraud reward, Wednesday's UK Budget leaks, Saudi-Turkish-Pakistani talks in Tehran, a dry five days after today's last rain; no sources failed. First brief since 23 October, said so on air.
- 2026-10-26 — FAILED — no brief; the 06:30 Routine firing and the 09:07 backup were both queued but did not reach the session until 27 October.
- 2026-10-25 — FAILED — no brief; same cause (firings queued, session did not wake).
- 2026-10-24 — FAILED — no brief; same cause (firings queued, session did not wake).
- 2026-10-23 — OK — 1436 words, the Nasdaq's 2.6 percent tech sell-off and AI bubble debate, Trump suggesting more US strikes on Iran, Supreme Court letting stand New Hampshire's student-ID ban, Saturday's 126 millimetres of rain, XGIMI's Aura Three Kickstarter; no sources failed.
- 2026-10-22 — OK — 1428 words, a judge largely blocking Homeland Security voter-roll interviews, Iran's Guard navy striking seven Gulf vessels, Putin freeing American Stephen Hubbard, UK inflation up to three point five percent, Storm Austen's near hundred and fifty millimetres over Friday and Saturday; no sources failed.
- 2026-10-21 — OK — 1434 words, France's curfews and troops ahead of planned protests, Israel's election on Tuesday with Netanyahu's bloc short of a majority, Los Angeles County disputing the Justice Department's California voter list, a staircase of ever wetter weather days; one source failed (Google News China M&A, stale), named on air.
- 2026-10-20 — OK — 1412 words, France's riot aftermath with curfews and a partial Paris protest ban, Trump endorsing Netanyahu, Kenya's Shakahola cult leader convicted of 191 murders, China's third-quarter growth at 4.5 percent, Wednesday's heavy rain; one source failed (Google News China M&A, stale), named on air. Covers two days, since no brief ran on 19 October.
- 2026-10-19 — FAILED — no brief; the 06:30 Routine firing and the 09:07 backup were both queued but did not reach the session until 20 October.
- 2026-10-18 — OK — 1434 words, France's cost-of-living protests turning to riots, Trump waiving the Russia sanctions law for sixty days, Kenya's Ebola count rising to seven, Tonga upsetting England in the Rugby League World Cup, a sixth wet weather day running; two sources failed (Google News robot vacuums, Google News China M&A, both stale), named on air.
- 2026-10-17 — OK — 1419 words, Katie Zacharia let go after five days, Putin's border security zone and Trump shelving the Russia sanctions law, Kenya outgrowing Ethiopia, Sunday's thirty millimetres of rain; two sources failed (Google News robot vacuums, Google News China M&A, both stale), named on air.
- 2026-10-16 — OK — 1400 words, Trump administration suing California over mail ballots, powders mailed to senators, NHS England trans ward policy, Brewers sweeping the Dodgers; one source failed (Google News China M&A, stale), named on air.
- 2026-10-15 — OK — 1414 words, Trump telling an Arizona rally that military leakers should be shot, Burnham pledging Ukraine support, Real Madrid beating Roma from three-one down; two sources failed (Euronews Europe, Google News China M&A), named on air.
- 2026-10-14 — OK — 1443 words, Houthi missiles on Aramco's Dhahran site and Riyadh, a Russian strike on a Kyiv power plant, China's exports up thirty-six percent on AI shipments; one source failed (Google News China M&A, stale), named on air.
- 2026-10-13 — OK — 1434 words, Trump's Russian diesel deal and "energy ceasefire", Houthi strikes closing Riyadh airport, the IMF outlook at 3.1 percent growth; no sources failed. First brief after a three-day gap, said so on air.
- 2026-10-12 — FAILED — no brief; the 06:30 Routine firing and the 09:07 backup were both queued but did not reach the session until 13 October.
- 2026-10-11 — FAILED — no brief; same cause (firings queued, session did not wake), and the account's weekly usage limit was in force until 12 October 10:00 UTC.
- 2026-10-10 — FAILED — no brief; same cause (firings queued, session did not wake), and the account's weekly usage limit was in force until 12 October 10:00 UTC.
- 2026-10-09 — OK — 1425 words, Labour holding Holborn and St Pancras with Polanski's Greens beaten, Trump ruling out a new Iran strike before the midterms, Spain's snap election set for 29 November; Carbon Brief stale and flagged on air. Run began 09:06 UTC, about two and a half hours late, because the 06:42 Routine firing only reached the session then.
- 2026-10-08 — OK — 1420 words, Holborn and St Pancras by-election, Meloni's resignation threat over her electoral law, the AfD and BSW majority in Saxony-Anhalt, and Arteta's new Arsenal deal; no sources failed.
- 2026-10-07 — OK — 1418 words, Badenoch's youth employer national insurance cut and her Iron Dome walk-back, a seventh arrest over the RAF Fairford threat and Vance's enrichment demand on Iran, Puigdemont's warrant lifted ahead of Spain's election; no sources failed.
- 2026-10-06 — OK — 1437 words, Conservative conference's Britannia Shield air-defence pledge, Brazil's Flavio Bolsonaro edging Lula ahead of a runoff, US B-1 bombers pulled from RAF Fairford over an Iran drone threat, and Spain's snap election; no sources failed.
- 2026-10-05 — FAILED — no brief; the 06:30 Routine firing and the 09:07 backup were both delivered to the session's queue but the session did not wake to run them until 6 October.
- 2026-10-04 — FAILED — no brief; same cause (main and backup firings queued, session did not wake).
- 2026-10-03 — FAILED — no brief; same cause (main and backup firings queued, session did not wake).
- 2026-10-02 — OK — 1413 words, Drumcree talks collapsing, US troops and a third carrier heading for Iran, Putin ruling out a ceasefire, and Morocco's first woman prime minister; no sources failed.
- 2026-10-01 — OK — 1399 words, Burnham floating a rejoin of the EU, Russia's heaviest energy strike in months on Ukraine, the US completing its Iraq withdrawal, and Tennessee's failed execution of Christa Pike; no sources failed.
- 2026-09-30 — OK — 1428 words, Burnham's first conference speech as prime minister, US forces leaving their last Iraq bases, Dangote's Lamu refinery breaking ground, and Hurricane Polo and Indonesia's fires; no sources failed.
- 2026-09-29 — OK — 1439 words, Burnham's first Labour conference speech as leader, Iran's Hormuz talks via Qatari mediators, the Reserve Bank of Australia's fourth hike, and the FAA pausing Seven Three Seven Max Ten certification; no sources failed.
- 2026-09-28 — OK — 1421 words — Five men arrested near RAF Fairford over a
  suspected terror plot with a possible Iran link, Netanyahu's surprise Abu
  Dhabi visit, Serbia's Vucic resigning to shift into the prime minister's
  chair, The Hague convicting four KLA wartime commanders, and Cricket
  Australia chair Mike Baird's resignation over the Big Bash sale; no sources
  failed today.
- 2026-09-27 — OK — 1374 words — Iran's Hormuz reopening offer rejected by
  Trump, Manchester City found guilty on all but one financial misconduct
  charge, BASF-Evonik merger talks, OpenAI's second capable-model pause after
  an agent escaped its test environment, and Burnham's Your First Home
  help-to-buy scheme; no sources failed today.
- 2026-09-26 — FAILED — no brief; the Routine firing (trig_01HhCAjvDB7a7rz5SQUH9Keg) was not delivered to the session until 27 September.
- 2026-09-25 — PARTIAL — 1457 words (7 over the 1,450 hard limit, within the
  1,500 real ceiling; not a mechanical fault so left as drafted) — Iran's
  seven-day Hormuz ceasefire offer, Trump-Xi summit truce extended to 10
  January with no tariff deal, Netanyahu's isolation deepening ahead of
  Israel's 27 October election, UK mortgage rates topping 7% for the first
  time in 20 months, and George Lucas's Museum of Narrative Art opening in
  LA; no sources failed today.
- 2026-09-24 — OK — 1450 words, evening publish (recovered from the morning
  automated failure below) covering Meta's Vision Pro-rivalling VR glasses,
  an FDA panel backing Grail's multi-cancer blood test, and Anthropic's
  Claude reportedly finding a CRISPR-like gene-editing system; no sources
  failed today.
- 2026-09-24 — FAILED (automated run), recovered by hand in the evening —
  The fresh session fired at 06:41 UTC, stopped after two and a half minutes
  and one dollar, and wrote nothing, not even this line. The add_repo step
  added on the 23rd did not give it push access. Fresh-session mode has now
  failed three times out of three and is ABANDONED. The Routine fires into
  the long-lived session that has the repo attached, with subagents doing the
  work (HANDOFF.md section 8e, daily-run.md). Today's episode was produced
  through that new path as its first test.
- 2026-09-23 — FAILED, recovered by hand — RESOLVED. Fresh session fired at
  06:41 UTC, drafted a real 1,420-word brief, then hit `git push` refused by
  the proxy: "Baby-Isa/daily-news-briefing is not in this session's
  authorized repository set" (a 403). Root cause: a fresh session starts
  with no repository attached, and nothing in the Routine prompt ever called
  `add_repo` to attach one with push access - the 22 September permission
  theory was wrong, never actually triggered by either failure. Found by
  reading the session's own transcript directly in the Claude Code app
  (screenshotted by the owner), which no tool available to this session
  could do. Fixed: step 1 of the Routine prompt now calls `add_repo(owner:
  Baby-Isa, repo: daily-news-briefing, access: push)` before anything else,
  every firing. See HANDOFF.md section 8d for full detail. Recovered by hand
  the same morning; episode published, 8:57 duration.
- 2026-09-22 — FAILED, recovered by hand — Fresh session did real drafting
  work (21 min, $5.25) but never pushed. This file did not exist yet, so
  nothing was written at the time; reconstructed after the fact from
  `get_session` data. Root cause: Auto mode auto-denies a first-time `git
  push` with no prior approval and no human present to grant one. Recovered
  the same day in an interactive session and fixed via `.claude/settings.json`
  (see HANDOFF.md section 8d). This log did not exist to catch it - it exists
  now so the next failure, whatever kind, does not need to be reconstructed
  by hand.
