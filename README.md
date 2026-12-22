# TZ-browser
just a light browser made with rust

<!-- tz-download -->
## Download

**[TZ.exe](https://github.com/ATZ15-SA/TZ-browser/raw/main/TZ.exe)**: TZ 0.17 Alpha for Windows 10 and 11. Double-click it; there's nothing to install. TZ keeps itself up to date from this page (Settings → About TZ).

### What's new in 0.17 Alpha
- Fixed: with many tabs open, TZ froze for 3 to 8 seconds when you started dragging a tab, and for up to a second at a time while background tabs loaded, so switching tabs couldn't keep up. No window is made while you drag any more: a tab pulled out of the strip fades, and gets its own window where you let go (or joins the window whose tabs it's over).
- Faster with many tabs: each new page waits for the page engine three times instead of six, and background tabs wait for a longer pause in what you do on PCs where making a page is slow. Keys you press count too.
- A tab you click shows as the open one at once, even if TZ needs a moment for its page.
- perf.log says more: what kept TZ busy, each step of making a window, and how full your PC's memory is. Time in an open menu no longer counts as slowness.
<!-- /tz-download -->
