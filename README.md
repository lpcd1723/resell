# reSell

**Sell it in the time it takes to film it.**

reSell is a consumer app for selling second-hand stuff. You take a short video of an item, and reSell handles the rest:

1. **Film it.** About ten seconds of video, turning the item around so every side is in view.
2. **Identify it.** The app works out what the item is (type, colour, size, condition) from the frames.
3. **Price it.** It looks up what the same item recently sold for and suggests a quick, fair or patient price.
4. **List it everywhere.** It writes a listing for each marketplace and posts it to Vinted, Adverts, eBay and Depop at once.
5. **Sold.** When it sells on one site, it comes down from the others.

The usual way of selling something takes close to an hour: twelve photos, writing a description, searching sold listings for a price and re-posting on every site. With reSell it takes about ten seconds and two taps.

## This repo

This is the landing page we're using to pitch reSell at the hackathon. It's a single static `index.html` with no build step.

- Scroll-driven story with a pinned phone, plus a side-by-side race between the old way and reSell
- Plain HTML, CSS and JavaScript
- [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling, [Geist](https://vercel.com/font) for type
- Product photos from [Unsplash](https://unsplash.com)

### Run it locally

```bash
open index.html
# or serve it
python3 -m http.server 8000
```

### Deploy

GitHub Pages serves the `main` branch root, so every push to `main` updates the live site.

## Status

Built in a weekend at a hackathon. The phone screens are a prototype of the flow; prices, sale counts and listings shown on the page are example data.
