# YouTube AI-1 extension: where each feature gets its data

Session notes, kept out of the design. Four sources:

- **API**: YouTube Data API v3 (OAuth, user's own quota)
- **PAGE**: read from the signed-in youtube.com page by the content script (things the API no longer exposes)
- **AI**: the user's own AI provider key
- **LOCAL**: stored and ranked inside the extension (chrome.storage)

## Discover
| Feature | Source | Notes |
|---|---|---|
| Ask / session builder | AI + API | AI turns the sentence into search params (q, videoDuration, publishedAfter, categoryId), then search.list + videos.list for durations |
| "Resumes where you stopped" | PAGE + LOCAL | Watch history is not in the API; extension records progress itself |
| Length knob | API | search.list videoDuration: short (<4m), medium (4–20m), long (>20m). Finer buckets need a LOCAL filter on contentDetails.duration |
| Fresh knob | API | search.list publishedAfter |
| Source knob | LOCAL | Re-rank: subscriptions (subscriptions.list → channel uploads playlists) vs search results |
| Sort knob | LOCAL | Re-rank client side |
| Channel keys (Learn, Cook…) | API | videoCategories.list + categoryId; label mapping LOCAL |
| Feed | API + LOCAL | Uploads from subscriptions + search; merged and ranked locally |
| "Why?" reasons | LOCAL | Derived from the signals used for ranking (subscribed, liked via videos.list myRating=like, playlist match) |
| "Not interested" ×, Undo | LOCAL | Only hides locally; there is no API to send feedback to YouTube's recommender |

## Watch
| Feature | Source | Notes |
|---|---|---|
| Player | PAGE | Keep YouTube's own player element; restyle controls around it |
| Chapters | API + PAGE | Parsed from description timestamps (videos.list snippet) or the page's chapter data |
| Full / Condensed / Moments | AI + PAGE | Transcript from the page's caption track; AI picks segments; player seeks/skips |
| Sponsor skip | AI or 3rd party | AI on transcript, or a community segment database |
| Ask this video | AI + PAGE | Transcript as context; answers cite timestamps |
| Transcript tab | PAGE | Caption track (captions.download only works for videos you own) |
| Notes / clips | LOCAL | Saved timestamps |
| Brief | AI + PAGE | Summary of transcript |
| Comments, distilled | API + AI | commentThreads.list, clustered by AI |
| Up next | API + AI | relatedToVideoId was removed from search.list in 2023; use AI-derived keywords + search.list |
| Subscribe / Save | API | subscriptions.insert, playlistItems.insert |

## Library
| Feature | Source | Notes |
|---|---|---|
| Recall search | AI + API | Index titles/descriptions of own playlists, likes, subscriptions; AI matches fuzzy descriptions |
| Catch-up digest | API + AI | New uploads since last visit (LOCAL timestamp); AI writes the digest |
| Playlists list | API | playlists.list mine=true |
| Self-updating playlists | LOCAL + API | Rule stored locally; extension runs search on a schedule and writes with playlistItems.insert |
| New playlist from a sentence | AI + API | AI drafts rules, playlists.insert |
| Subscriptions mixer | API + LOCAL | subscriptions.list; level/mute are local ranking weights, no unsubscribe |
| Watch later triage | PAGE + AI | Watch Later (WL) and History are not readable through the API since 2016; read from the page |
