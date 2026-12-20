# Share card

`static/img/og-card.jpg` (1200x630) is rendered from `card.html`. To regenerate it, copy `static/img/ben-headshot.jpg` next to `card.html`, then:

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=1 --virtual-time-budget=5000 --window-size=1200,630 --screenshot=og.png card.html
    sips -s format jpeg -s formatOptions 85 og.png --out ../../static/img/og-card.jpg

The card text is the approved home hero (9/10 from a fresh buyer-critic). Change it only through /critique.
