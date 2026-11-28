# Team ideas

## 1. The Switchboard (shortlisted)

When a disaster hits, thousands call at once and emergency lines collapse.

- Hundreds of ElevenLabs realtime voice agents answer in each caller's own language.
- Each call becomes a structured incident: location, need, people involved.
- Live map clusters incidents in real time; a language heatmap shows hidden pockets of need.
- VEED generates a lip-synced safety briefing per cluster in the right language (async, lands in minutes).
- Demo: judges play callers in different languages and watch the map fill.
- Real: voice agents + clustering. Scripted: the callers.
- Risk: big build, needs 3+ people in parallel.

## 2. Famine Radio

Aid agencies know where hunger is, but people in need often can't read, have no smartphone and speak a local dialect. A basic phone line is all they have.

- A person calls and speaks; an ElevenLabs realtime agent in their language checks the household (food, water, sick children) and logs structured data.
- Live hunger map fills in call by call, pulsing where a village's reports tip into crisis: early warning built from voices.
- VEED generates a short lip-synced local-language video per crisis cluster (where distribution is, how to make water safe), async, lands in minutes.
- Limit: dialect coverage; demo uses supported languages and simulated map data.

## 3. Triage Chorus

One nurse, 400 chronic patients, nobody checking on them. Missed doses kill.

- Agents call every patient daily in their language, listen for slurred speech, cough, breathlessness, confusion; escalate the worst 5 to the nurse.
- Wall of 400 waveforms turning amber/red; nurse queue re-sorts live.
- Limit: triage prioritiser, not a validated diagnostic; scripted patients, no real health data.
