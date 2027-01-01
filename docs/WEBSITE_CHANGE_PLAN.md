# Any Walks website: change plan

1 January 2027. What was changed, in which order, how it is checked, and what is left before the launch. Why: [strategy](WEBSITE_MESSAGING_STRATEGY.md), [structure](WEBSITE_STRUCTURE_REVIEW.md), [copy](WEBSITE_COPY_REWRITE.md).

## Where the site is made

This repository holds only the finished pages. They are made by `scripts/build_site.mjs` in `yuraka1/london-walks`, branch `develop`. A change made here by hand is lost with the next build, so every file below is in that repository.

| File | What changed | State |
|---|---|---|
| `tests/site.mjs`, `site-page.mjs`, `count-page.mjs`, `home-page.mjs`, `t86.js` | What the pages have to say | done |
| `site/pages.mjs` | Words of all pages, the day in bars on the first page, the Privacy & Data Guide, the page for wrong addresses | done |
| `site/cities.mjs` | London and Prague: first how to split the days, then walks, places, tickets, children | done |
| `site/layout.mjs` | Menu, foot, the line of the brand | done |
| `site/site.css`, `site/frame.css` | The bars, the list of walks with buttons, the foot | done |
| `site/shots/home.webp` | New picture of the first screen of the app | done |
| `creators/index.html` | The page for creators | done |
| `assets/js/features/home.js`, `assets/js/services/count.js` | Words of the first screen of the app and the list of texts for experiments | done, test app only |

## Addresses

No page was removed and no address changed, so nothing has to be redirected. Single, family and joint tickets moved from Tickets to Save money; both pages link to each other. Two places can be linked to directly: `save-money/#pass` and `save-money/#kinds`.

## What depends on what

- The headline, the line under it and the button of the first page stand in `site/pages.mjs` and in `count.js`. Both have to say the same, and a test compares them.
- The bars are counted from `routes/london-along-the-thames`. A change of that walk changes the numbers, but not the sentence "two and a half hours" when the last stop takes another time.
- The guide describes what the code does. A change of `count.js` or of the tables needs a change of the guide.

## Risks

| Risk | What is done about it |
|---|---|
| Shorter pages may be found less easily | Titles, descriptions, addresses, links and place data stay. Look at Search Console some weeks after the launch |
| A fact gets old | C9 to C14 in the copy are looked at again before the launch |
| The site promises something the live app does not do | The buttons lead to the test app. Try every promise in the live app before they change |
| Daily numbers before an answer may not be allowed | Counting stays off for the public until a legal look |

## Checks

- **Phone and desktop:** 320, 390, 768, 900 and 1280 wide, nothing sticks out; the menu opens without a script; everything to tap is at least 44 high.
- **Search:** every page has its own title, description and one first heading; no level of headings is left out; every page is linked from another; `noindex` stays until the owner says otherwise.
- **Honesty:** no prices, opening hours, ratings or numbers of users; what is being tested is called so.
- **Accessibility:** contrast, names of buttons, order of headings, with axe.

## Accepted when

1. A person who has never heard of Any Walks can say after the first screen what it does.
2. From every page one tap leads into the app, in the right city where there is one.
3. All tests pass, and the site stays hidden.
4. The owner has read the pages during the review week, until 7 January 2027.

## Left before the launch

Each needs the owner's own word: the buttons lead to the live app; the live app gets the new first screen; search engines are let in; the full privacy notice; the legal look at counting; applications of creators.

## Going back

The state before is commit `cf28263` of `develop`. A build from it brings the old site back.
