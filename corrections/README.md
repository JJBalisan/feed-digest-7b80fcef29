# Corrected scripts awaiting a re-render

These are the scripts for four episodes whose spoken audio contains an error
(issues #16 and #6). The published MP3s, captions and feed entries for these
episodes are unchanged: the audio could not be rendered in the cloud session
that prepared them (no Kokoro voice or music beds there).

Each file was rebuilt from the published `audio/epNNN.transcript.html`
(checked: `transcript_html.render()` of the rebuilt script reproduces that
page byte for byte) and then edited as listed. A script rebuilt this way has
no `[VOICE:]` or `[CLIP:]` lines and no chapter links, because the transcript
page drops them. If the original `script.txt` is still on the Mac, make the
same edit there and render from that instead.

| Episode | Spoken now | Corrected script |
| --- | --- | --- |
| 16 | "from twelve fourteen U T C on Thursday" | "from twelve fourteen U T C on Friday" |
| 16 | "so this is a shallow day and a shorter episode." | "so this is a shallow day." |
| 17 | "so this is a shallow day and a shorter episode." | "so this is a shallow day." |
| 18 | "It is a shallow day, so the episode is shorter than usual." | "It is a shallow day." |
| 19 | "because no digest was written for the second." | "so it includes the window already covered by episode eighteen, the digest for the second." |

Episode 19's transcript page already carries the corrected sentence (changed
on 30 Nov 2026); its audio and captions still have the old one.

Delete this folder once the episodes are re-rendered.
