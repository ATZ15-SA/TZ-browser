# TZ-browser
just a light browser made with rust

<!-- tz-download -->
## Download

**[TZ.exe](https://github.com/ATZ15-SA/TZ-browser/raw/main/TZ.exe)**: TZ 0.14 Alpha for Windows 10 and 11. Double-click it; there's nothing to install. TZ keeps itself up to date from this page (Settings → About TZ).

### What's new in 0.14 Alpha
- YouTube videos play again. TZ was failing YouTube's ad-blocker checks (it blocked a small test file, clicked Skip by script, and removed the ads that play before a video), so YouTube refused to send the video ("Something went wrong"). Now the test file gets a harmless stand-in, TZ never clicks Skip or speeds ads up, and an ad that slips through is only muted.
- If a YouTube video still fails, TZ steps back and plays it again from where it was: first it leaves YouTube's player data alone (ads play, muted), then it leaves YouTube alone in that tab. The step that worked is kept for 3 hours.
- TZ never blocks the YouTube video itself any more: one filter-list rule would have stopped every YouTube video from mid-January.
- Fewer sites notice the ad blocker: where the lists ask for it, blocked files get harmless stand-ins. A tab playing music in the background keeps its memory.
<!-- /tz-download -->
