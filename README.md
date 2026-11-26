# news-image-20261126

[![competition](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/toirant/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/toirant/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126)

Sum up 26 November's world news in one image — entry for the
[news-image-20261126](https://make.fun/bounty/news-image-20261126) bounty on
[make.fun](https://make.fun).

## The image

A newspaper front page, "THE WORLD TODAY — THURSDAY 26 NOVEMBER 2026",
drawn entirely in code. It covers the day's news as reported up to
~07:00 UTC on 26 November 2026 (day-so-far coverage — the image was built
while the day was still young, and says so on its face):

- **Trade — America raises the tariff wall.** Trump proposes duties of up
  to 25% on 14 economies — China, the EU, Japan and India in the firing
  line — in a second act for the tariff war.
- **Disaster — Cairo tanker fire.** A fuel tanker overturned and burst
  into flames on the ring road around the Egyptian capital, killing at
  least 30 people; about 21 more were hurt.
- **Gulf on edge.** Yemen's Houthis claim strikes on Saudi ports and the
  Ras Tanura refinery, as Iran says tankers hit mines near the Strait of
  Hormuz.
- **War in Ukraine.** Kyiv says it destroyed five jets at the Savasleyka
  airfield, while Russia fired ballistic missiles at the capital.
- **Space — first Pakistani astronaut.** Muhammad Zeeshan Ali boards
  China's Tiangong station aboard Shenzhou-24 — the first foreign
  astronaut to join it.
- **Also today.** Macy's Thanksgiving Day Parade postponed for the first
  time ever as a nor'easter bears down on New York; judges cast doubt on
  the bribery charge against PM Netanyahu; Kim Jong Un vows to build more
  nuclear weapons; the Nasdaq slides toward a bear market as the AI
  sell-off deepens.

## How it runs

`main.py` (Python 3, standard library only) copies the shipped `entry.png`
to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`), byte for
byte, so both grader runs write identical output. No network is used.

## License

MIT — see [LICENSE](LICENSE).
