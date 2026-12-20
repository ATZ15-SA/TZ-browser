# TZ-browser
just a light browser made with rust

<!-- tz-download -->
## Download

**[TZ.exe](https://github.com/ATZ15-SA/TZ-browser/raw/main/TZ.exe)**: TZ 0.13 Alpha for Windows 10 and 11. Double-click it; there's nothing to install. TZ keeps itself up to date from this page (Settings → About TZ).

### What's new in 0.13 Alpha
- Faster with many tabs: tabs opened in the background get their page one at a time, so opening lots of tabs doesn't freeze TZ, and the tab strip scrolls (mouse wheel) when the tabs don't fit, instead of running under the window buttons.
- Smoother overall: the ad blocker no longer checks pictures, fonts and video one by one on the browser's main thread (most of a page's requests), saving happens in the background and only for what changed, and the toolbar redraws less often while pages load.
- Switching between tabs is quicker: a tab gives back its memory only after two minutes in the background, not the moment you leave it.
<!-- /tz-download -->
