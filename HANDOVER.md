# Handover: YouTube AI-1, an AI-first YouTube as a Chrome extension

## The idea

Reimagine youtube.com as if it were built today, AI-first. A Chrome extension replaces YouTube's web interface with a new one. The new interface stays recognisably YouTube (red accents, the play mark) but looks and feels like Teenage Engineering hardware: keycaps on black plates, knobs, faders, small black displays, monospace labels.

Three principles run through every page:

1. **You say what you want, and the page builds around it.** Search becomes a request ("something to learn while I cook, 40 minutes"), answered with a finished set of videos, not an endless feed.
2. **You can see and steer why things are shown.** Every recommendation carries its reason, and physical-feeling controls (knobs, keys, faders) reshape the results.
3. **Finite by design.** Pages end. More loads only when you ask.

The design must work for any topic: cooking, travel, news, sport, comedy, learning. Nothing in the visual language is tied to one subject.

**Design source:** the canvas at https://claude.ai/artifact/TD6pB3Etypw1QYipkFT3pJ has three interactive pages: Discover, Watch, Library. All video titles, channels and numbers in it are invented sample content.

## How it is built

- **Chrome extension** that takes over youtube.com and renders its own interface, keeping YouTube's real video player inside the new layout.
- **YouTube Data API** (with the user's Google sign-in) for subscriptions, playlists, likes, search, comments, subscribing and saving.
- **The user's own AI provider key**, entered in the extension's settings, for anything that needs understanding: building sessions, summaries, answering questions, recall search.
- **Reading the signed-in YouTube page** for what the API no longer exposes: watch history, Watch Later and transcripts.
- **Local storage in the extension** for preferences, channel weights, hidden items, notes and playlist rules.

Important limit: **the API cannot change YouTube's own recommendation algorithm.** All "tuning" is the extension filtering and re-ranking results itself, on top of search results and subscription uploads.

## Features

### 1. Discover (home)

| Feature | What it does | Data |
|---|---|---|
| Ask bar | Type or speak a request. AI turns it into a short, timed session of videos. Example prompts are offered | AI + API search |
| Session | A finite playlist (e.g. 4 videos, 41 min) with a timeline. Each video says why it is there ("intro cut", "resumes where you stopped"). Remove videos; total time updates | AI + API, watch progress tracked locally |
| Tuner knobs | Length, Freshness, Source (subscriptions vs new channels), Sort. Each click steps the knob and reshapes the feed | API filters + local re-ranking |
| Channel keys | Numbered keys for All, Learn, Cook, Travel, News, Sport, Laugh, from YouTube categories | API categories |
| Feed readout | A status line saying exactly what is shown ("Showing 8 of 12 · Cook · Under 10 min · This week…") | Local |
| Feed with reasons | Every card has a "Why?" that shows the reason it was picked. "Show all reasons" opens them all | Local, from the ranking signals |
| Not interested | Hide a card, with undo. Only affects this extension | Local |
| End of page | The feed stops; "Load more" is explicit | — |

### 2. Watch (video page)

| Feature | What it does | Data |
|---|---|---|
| Player | YouTube's own player, restyled controls around it | Page |
| Chapter keys | Chapters as a row of keys under the player; click to jump | API description timestamps or page chapter data |
| Watch modes | Full, Condensed (skips intro, sponsor, outro) and Moments (only the key parts). Skipped chapters are dimmed | AI on transcript + player seeking |
| Transport | Clip, previous/next chapter, play/pause, speed, captions | Page player |
| Ask this video | Side panel chat that answers only from this video and cites timestamps you can jump to. Suggested questions: explain simply, main argument, quiz me | AI + transcript |
| Transcript tab | Transcript lines, current chapter highlighted, click to jump | Page caption track |
| Notes tab | Clipped moments saved with timestamps | Local |
| Brief | Three-point summary with timestamps; sponsor segment noted | AI + transcript |
| Comments, distilled | Comments grouped into themes with size bars; open a theme to see a sample comment | API comments + AI |
| Up next | Three framed options: goes deeper, the opposite take, next in series | AI keywords + API search |
| Subscribe / Save | Standard actions | API |

### 3. Library (playlists and subscriptions)

| Feature | What it does | Data |
|---|---|---|
| Recall | Find a video by describing it the way you remember it, across saved, liked and subscribed content | AI + API |
| Catch-up digest | New uploads since your last visit, as a short digest. Choose which uploads go in | API + AI, last visit stored locally |
| Playlists | Filter by All, Self-updating, By hand, Shared. Select one to see details | API |
| Self-updating playlists | A playlist defined by rules (topic, length, recency, source). Toggle rules to widen or narrow it; checks for new matches on a schedule and writes to the real YouTube playlist | Rules local, writes via API |
| Suggest rules | For a hand-made playlist, AI proposes rules from what is in it | AI |
| New playlist from a sentence | Describe a playlist; AI drafts its rules | AI + API |
| Subscriptions mixer | A fader per channel sets how much of it reaches Discover. Mute without unsubscribing. Shows new-upload counts | API subscriptions + local weights |
| Watch Later triage | Each saved video gets a suggested action: play from the relevant point, play condensed, swap for a newer version, remove as covered. Keep or act; undo | Page (Watch Later isn't in the API) + AI |

## Things to know before starting

- **API quota:** search is expensive in quota terms. Cache aggressively and prefer subscription uploads over search where possible. Check current quota costs.
- **YouTube's page changes often:** keep everything that reads from YouTube's own page isolated, so it can be fixed in one place when YouTube changes its markup.
- **Branding:** if this is shared beyond personal use, don't present the YouTube logo as the extension's own branding, and check the API terms.
- **Sample content:** every title, channel, count and reason in the design is placeholder and should come from real data.
