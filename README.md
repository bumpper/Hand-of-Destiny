# Hand of Destiny

An offline web app that reads the 52-card deck as a calendar. Enter a birth date and it reveals the **Birth Card**, the **yearly (Long Range) card**, the current **52-day period**, **today's card**, the **karma cards**, and a **Life Spread** board that fills in as you add yourself and your friends.

No account, no server, no build step — `hand-of-destiny.html` (plus its `flip.mp3` sound file) runs in any modern browser, straight from disk or from the web.

---

## Quick start

1. Open `hand-of-destiny.html` in a browser — double-click the file, or visit `https://radius.center/hand-of-destiny/hand-of-destiny.html`.
2. Enter your name and birth date, then press **See My Cards**.
3. Tap any card to read it. Use the tabs to move between **Your Hand**, **Friends** and **Life Spread**.
4. The toggle in the top bar switches between the dark casino theme and the light ivory theme; the choice is remembered. The speaker button turns the card-flip sound on or off (and remembers it), and the **?** button opens the same **About Hand of Destiny** page as the menu.

Everything works offline. Nothing is uploaded.

---

## Using the app

### Your Hand

The **Your Hand** tab shows four cards for the selected person:

- **Birth Card** — the card of the birthday itself, with its description and karma cards.
- **Yearly Card** — the Long Range card for the person's current year of life. The reading modal has **Prev. Year** / **Next Year** buttons and a **Date** field.
- **52-Day Card** — the card of the current planetary period, with its start and end dates. **Prev. 52 Days** / **Next 52 Days** move through the seven periods of the year; the **Date** field jumps to the period containing any chosen date.
- **Daily Card** — the card for the current date, plus the planetary day it falls on. **Prev. Day** / **Next Day** step a day at a time, and the **Date** field shows the card for any chosen date.

### Friends

The **Friends** tab keeps a searchable list of people and their Birth Cards. Add a friend with a name and birth date; use the row menu to edit or delete. Select a friend to view their four cards; **My Cards** returns to your own.

### Life Spread

The **Life Spread** tab is a collection board of the 52 Birth Cards: a crown row of three cards above seven rows of seven. Your own card and your friends' cards light up automatically; tap a face-down card to turn it over and reveal it. The counter shows how much of the deck you have collected.

### Menu, help and theme

The hamburger opens the menu with links to **Your Hand**, **Friends** and **Life Spread**, plus **About Hand of Destiny**. The **?** button in the top bar opens the same page directly. The switch in the top bar toggles the dark and light themes, and the speaker button turns the card-flip sound on or off — a short card-flip sample plays when the cards first appear on the Your Hand tab and when a face-down Life Spread card is turned over.

Your details and collection are stored in the browser's local storage under `mdc.db.v1`; the theme and sound preferences are stored under `hod.theme` and `hod.audio`. Clearing site data resets the app.

---

## The tradition behind the deck

The idea that the 52-card deck is also a calendar is old. Fifty-two cards match the fifty-two weeks of the year; four suits match the seasons; thirteen ranks match the thirteen weeks in a season. From that correspondence, generations of readers built a system in which every day of the year has a card.

The system is often called **cardology** or the **Book of Destiny**. It reached a wide American audience in Chicago in the 1890s and was carried forward by later teachers and authors, who added readings and refined the planetary vocabulary. Its language is astrological: the seven traditional planets — Mercury, Venus, Mars, Jupiter, Saturn, Uranus and Neptune — each rule a segment of the personal year, and the cards describe situations, people and values.

Three ideas organise a reading:

- **The Birth Card** — the card of your birthday. It is treated as the core of temperament and life theme.
- **The yearly cycle** — each year of life has a governing card, the *Long Range card*, and is divided into seven periods of roughly 52 days, each ruled by one planet.
- **Relationships between cards** — certain Birth Cards are said to "mirror" yours. These are the **karma cards**: people you tend to owe something to, and people who tend to owe something to you.

The **Life Spread** arranges all 52 Birth Cards into a fixed board — a crown row of three above seven rows of seven — representing the full field of possible birth influences.

There is no single canonical edition of the interpretations. This app uses original prose written for it, and the traditional card and karma tables are treated as facts of the system.

---

## The method used in this web app

All calculations run locally in JavaScript. Dates are handled in UTC so daylight-saving changes cannot shift a reading.

### Card numbering

Cards are numbered in natural order: **Ace of Hearts = 1** through **King of Hearts = 13**, then Clubs 14–26, Diamonds 27–39, Spades 40–52. The **Joker is 0**.

### Birth Card

```
card = 55 − (2 × month + day)
```

Examples: January 1 → 52 (King of Spades); December 30 → 1 (Ace of Hearts); December 31 → 0 (the Joker). February 29 maps to 22 (Nine of Clubs).

The Joker stands outside the 52-card wheel, so a December 31 birthday has a Birth Card but no yearly, 52-day or daily card.

### Yearly (Long Range) card

The Long Range card is looked up in a traditional table keyed to the Birth Card and the person's age. The sequence repeats every **90 years**, so the card at age 29 is the same as at age 119. The table is stored as one compact string inside the HTML file.

### 52-day periods

The personal year runs from birthday to birthday and is split into seven periods, one per planet. Each period is nominally 52 days, with two calendar corrections:

- when a 52-day step crosses **February 28 of a common year**, one day is added so the periods stay aligned with the calendar;
- a **February 29** birthday is treated as March 1 in common years, which makes the first period 53 days.

Period dates are shown with an exclusive end date: the last period ends on the next birthday.

### Daily card and planetary day

The weekday of birth is assigned to **Mercury**; each following weekday advances Venus, Mars, Jupiter, Saturn, Uranus, Neptune, then back to Mercury. That gives the **planetary day** for any date.

The daily **card** in this offline edition is deterministic: a small hash (FNV-1a) of the birth date and the calendar date selects one of the 52 cards. The same person sees the same card on the same day, on every device, with no network. The original mobile app drew this card from its server; the offline seed is the disclosed replacement.

### Karma cards

Each Birth Card has two traditional sets of mirror cards — one describing people the person tends to mirror (and owes), the other people who tend to mirror the person (and owe them). Both sets are shown in the Birth Card modal and can be tapped for their own readings.

### Life Spread

The board contains all 52 Birth Cards exactly once: three in the crown row and 7 × 7 below. A card is revealed when it belongs to you or to a friend, or when you tap it. Revealed cards persist, and cards collected from deleted friends stay collected.

---

## Privacy

- No analytics, no cookies, no network requests except the optional card sound, which is served from this same folder.
- Your name, birth date, friends and revealed cards live only in this browser's local storage.
- The app is one HTML file plus the small `flip.mp3` sound; copy both to a USB stick and it works offline.

---

## Technical notes

- Self-contained: inline CSS, vanilla JavaScript, inline SVG card faces. The only external asset is `flip.mp3`, loaded from the same folder. No fonts or images are fetched from the network.
- Storage keys: `mdc.db.v1` (profile, friends, Life Spread), `hod.theme` (`dark` / `light`) and `hod.audio` (`on` / `off`).
- The card-flip sound is `flip.mp3`, loaded from the same folder as the page.
- Date math uses `Date.UTC` and integer day arithmetic to avoid timezone and DST drift.
- The page includes SEO metadata (title, description, canonical URL, Open Graph, Twitter card) and JSON-LD structured data for the app and its FAQ.

## Accuracy and limits

- The yearly and 52-day tables were validated against the public destiny-card widget API for multiple dates, including leap-year and February 29 cases; the engine reproduces its Birth Card, yearly card, 52-day card and period boundaries.
- The daily card is the one intentional difference: the original service randomised it server-side, while this offline edition uses a stable per-person, per-day seed so it works without a connection.
- Readings are for reflection and entertainment. They are not medical, legal or financial advice.

## License

See [LICENSE](LICENSE).
