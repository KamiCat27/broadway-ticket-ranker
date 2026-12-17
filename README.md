# Broadway ticket ranker

A small web app that ranks Broadway tickets from Telecharge, Ticketmaster, TodayTix, Broadway.com, TKTS and resale sites. It ranks them by how good a night they're likely to be for you, not just by price.

It uses a two-stage Kalman filter:

1. **Act one, your profile.** This is the prior. Your show types, section (orchestra, front or rear mezzanine, balcony), partial-view and seats-together preferences, budget, pickup and travel distance set each listing's starting estimate x₀ and its uncertainty P₀.
2. **Act two, ratings.** These are the measurements. Critic, audience, seat-view, seller, ticketing-site and theater ratings each act as a noisy measurement z with noise R. R shrinks with more raters who agree, is higher for unverified reviewers, and grows as reviews age.

Listings are ranked by the weighted estimate minus one standard deviation. That keeps an unreviewed listing from ranking high on hope alone.

Open the site and tap **About** for a plain-language tour.

## Files

- `index.html` is the whole app: page, styles and filter code. It has no build step and no dependencies.
- `data/showcase.json` holds the listings, ratings and starting profile every visitor sees.

## Changing what visitors see

1. On the site, load the listings you want. Either paste a SerpApi Google Events result in "Live shows and sharing", or edit the JSON.
2. Tap **Save data file**. It downloads `broadway-tickets.json`.
3. On GitHub, open `data/showcase.json`, choose "Upload files" or edit it, and replace its contents with the saved file. Commit.

The site updates within a minute or two. If `data/showcase.json` is missing or broken, the app falls back to its built-in sample.

## Live data

The site never stores an API key. To get real listings, build a SerpApi Google Events search link in the app, open it in your browser with your own key, and paste the result back into the app.

## Disclaimer

The sample uses real musicals and plays now running on Broadway. Play critic scores come from Broadway Scorecard (broadwayscorecard.com); dates, seats, prices, resellers and other review scores are illustrative, not live quotes. This demo isn't affiliated with any ticket site, and real prices change constantly.
