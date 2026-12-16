# DemoScope Coach — Ask Coach implementation

## Product contract

Ask Coach is the conversational coaching surface for a CS2 player. It is configured as:
- Role: Rifler
- Focus: Everything
- Coaching style: Detailed analysis
- Progression target: 3000 FACEIT ELO
- Track both FACEIT ELO and FACEIT level
- FACEIT profile configured by the user: https://www.faceit.com/en/players/ghostline3

Do not display invented current ELO, level, match history, win rate, or demo findings. Unknown values must be labelled “Not connected” or “Upload a demo to analyse”.

## Screen structure

1. Header: “Ask Coach”, small status label explaining whether replies are demo-backed or sample guidance.
2. Context strip: Rifler · Detailed analysis · 3000 ELO target.
3. Suggested prompts:
   - Why am I losing AK gunfights?
   - What should I practise today?
   - Help me improve my Mirage T-side.
   - Review my opening duels.
   - Find recurring weaknesses in my last matches.
4. Conversation area with clear user/coach message styling.
5. Composer with multiline input, send action, and a concise note about which data sources are connected.
6. Evidence panel on coach replies:
   - Evidence used (uploaded demo, connected FACEIT match, or none)
   - Confidence (only when computed from evidence)
   - One or two concrete examples with round/tick references when available
   - One practical drill and a measurable target

## Safe, honest response behaviour

Until a real model and data pipeline are connected, use clearly labelled sample coaching templates. Never present templates as personalized match analysis. If there is no match/demo evidence, say so and provide general practice advice only.

For actual analysis, separate:
- Observed facts (directly parsed from match/demo data)
- Interpretation (why the pattern may be happening)
- Recommendation (what to practise next)

Do not infer a player's weakness from a profile name or a single unverified statistic. Do not fabricate round numbers, timestamps, opponent details, or percentages.

## Suggested first coaching templates

### AK gunfights
Explain one variable at a time: crosshair placement, movement stopping, burst length, distance, and whether the fight was isolated. Ask for a demo before claiming which variable caused a particular lost duel. General drill: controlled bursts at a fixed range, then review accuracy and first-shot placement.

### Practice priorities
Offer a short session with a warm-up, one focused mechanic, and a short review. Do not prescribe excessive practice. Let the player stop if tired or frustrated.

### Mirage T-side
Discuss general principles such as trading, spacing, utility timing, and communicating the intended entry path. Do not claim the player repeatedly makes a specific mistake without demo evidence.

### Opening duels
Explain that an opening attempt should have a purpose and a trade plan. Analyse success rate only when enough match data is actually available.

## Data and engineering boundaries

- Frontend: responsive React UI for phone and desktop.
- Backend: server-side API for AI requests and FACEIT integration.
- Keep all API keys and private credentials on the server; never ship them in browser code.
- Store conversation history deliberately and disclose whether it is local-only or account-synced.
- Treat browser local storage as device/browser-specific, not cloud sync.
- A real AI endpoint must be wired through the backend; a frontend sample response is not an AI integration.
- FACEIT statistics require a verified official API integration and explicit loading/error/empty states.
- Demo analysis requires parsing uploaded .dem files; a .dem file is not a video.
- 3D replay requires parsed player positions/events and a separate rendering pipeline.

## Acceptance checklist

- [ ] Mobile layout works without horizontal scrolling.
- [ ] Suggested prompts populate or send the intended question.
- [ ] Empty messages cannot be sent.
- [ ] Loading, error, and empty states are visible.
- [ ] Sample replies are labelled as examples.
- [ ] No invented FACEIT or demo statistics appear.
- [ ] Conversation persistence is accurately described (local vs account).
- [ ] API secrets are never present in frontend source.
- [ ] Demo-backed claims include a round/tick or other traceable evidence.
- [ ] 3000 ELO goal tracks both ELO and FACEIT level once a verified source is connected.

## Current implementation status

This document is an implementation specification. It does not itself connect an AI model, FACEIT API, demo parser, or 3D replay engine. Verify each integration independently before marking it complete.
