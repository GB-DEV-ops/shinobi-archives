# Shinobi Archives

A who-would-win battle simulator for Naruto shinobi and fighters from outside anime, built as a single web page that works well on a phone.

**Play it:** https://gb-dev-ops.github.io/shinobi-archives/

## What it does

- **Battle simulator.** Pick fighters, choose a scenario and run 10,000 simulated fights.
- **Teams.** Anything from 1v1 up to 4v4, including uneven sides.
- **Free-for-all.** Up to eight fighters, everyone for themselves.
- **Mixed roster.** 59 fighters: shinobi, comic and game heroes, historical warriors and animals.
- **Create your own.** Add any fighter the roster is missing and rate them yourself.
- **Archive.** Nine sections of reference material, listed below.

## The archive

| Section | What is in it |
| --- | --- |
| Tailed beasts | All nine beasts, their powers and their hosts |
| Akatsuki | Members, rings and partners |
| Nations | The five great nations and their kage, plus thirteen other lands |
| Eyes & seals | Ten eye powers and six marks and seals |
| Chakra | The five natures, combined natures, the Eight Gates and the chakra network |
| Episodes | Canon, mixed and filler ranges for all 1,013 episodes, with an episode lookup |
| Books | Manga, light novels and databooks |
| Games | The main console and mobile releases |
| Timeline | 33 events in story order |

Episode types follow [animefillerlist.com](https://www.animefillerlist.com/). The books, games, timeline and lore entries were written from memory, so check dates and chapter references before relying on them.

## How a fight is decided

Every fighter can lose two exchanges before they are out. Each exchange picks two opponents at random and one skill, weighted by the scenario. Both sides roll that skill, plus a bonus for their power tier, plus luck. The last side standing wins the trial, and the result is the share of 10,000 trials each side won.

Scenarios change which skills matter most:

| Scenario | Favours |
| --- | --- |
| Balanced | An even mix |
| Close quarters | Striking, strength and speed |
| Long range | Powers and technique |
| War of attrition | Stamina |

The "skill only" switch ignores power tiers, so fighters from very different power levels can be compared on technique alone.

## Where the numbers come from

Skills use the eight categories and the 0 to 5 scale of the official Naruto databooks. Each fighter carries a badge showing how reliable its numbers are.

| Badge | Fighters | Meaning |
| --- | --- | --- |
| Databook | 14 | All eight numbers are the published databook values |
| Databook total | 8 | The total matches the databook; the split between skills is unconfirmed |
| Estimate | 37 | Fan estimate; no official numbers exist |

Things to keep in mind:

- The databooks stop in early Shippuden. The plain Naruto and Sasuke entries are those early versions, and their late-story forms are separate estimated fighters.
- Every power tier is a fan estimate.
- Every fighter from outside Naruto is a fan estimate.
- The boxer and MMA champion are generic archetypes, not named people.

## Portraits

Each fighter shows a picture from the first of these that is available:

1. A photo you added yourself, one at a time or with the bulk import on the Fighters tab. Bulk import matches files to fighters by file name, for example `naruto.jpg` or `lion.png`.
2. A picture fetched when the page loads from the Dattebayo API, the Superhero API or Wikipedia.
3. A simple portrait drawn by the page.

If an online service is slow or unavailable, the drawn portrait stays.

## Your data

Photos you add and fighters you create are saved in your own browser only. They are not uploaded anywhere, and they do not appear for anyone else who opens the link.

## Project layout

The whole app is one file, `index.html`, with its styles and script inside it. There is no build step and nothing to install.

To change the live site, edit or replace `index.html` on the `main` branch. GitHub Pages republishes it within a minute or two.

## Disclaimer

This is an unofficial fan project, made for fun and not for profit. Naruto and Boruto belong to Masashi Kishimoto, Shueisha and Studio Pierrot. All other characters and names belong to their respective owners. This project is not affiliated with or endorsed by any of them.
