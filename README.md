# BCP Machine Matcher

A game-style tool that helps Cat dealers match the right Building Construction Products (BCP) machine to a customer.

Pick the region, the job sites, the jobs and the site conditions. The tool then recommends a machine and shows:

- how to set it up for that site and region
- its key specs
- which attachments to bring
- the questions customers usually ask, with links to Cat videos
- where to buy or rent it from the local dealer

## What's inside

- **8 machine families:** compact and small wheel loaders, skid steers, compact track loaders, mini excavators, backhoe loaders, small dozers and telehandlers
- **HRC and LRC lineups:** different machines for highly regulated (Stage V) markets and less regulated markets
- **7 regions** across Europe, Africa, the Middle East and Central Asia, picked on an interactive map
- **Bolt**, the dealer guide, plus animated machine drawings with tap-on walkaround points
- Works on laptops, tablets and phones

## How it's built

A single `index.html` file in plain HTML, CSS and JavaScript, with no build step and no dependencies. The `images` folder holds the photo on the start page.

To run it, open `index.html` in a browser or host the folder on any static host, such as GitHub Pages or Netlify.

## Data

Specs were checked against cat.com product pages: en_GB for HRC models and en_ZA for LRC models, in November 2026. Dealer links point to each region's Cat dealer website. Always confirm the final spec and availability with the local dealer.

---

Concept prototype by Elena Khamitova. This is not an official Caterpillar tool. The machine drawings are illustrations.
