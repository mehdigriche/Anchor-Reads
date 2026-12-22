# Anchor-Reads

Idea cards from great books, read by the **Learn** tab in the Anchor app.

The app fetches [`learn-feed.json`](learn-feed.json) at most every 12 hours and merges it with the cards bundled in the app. If a card here has the same `id` as a bundled one, this version wins, so a card can be corrected without shipping an app update.

## Card format

```json
{
  "id": "stable-unique-slug",
  "category": "islam | history | money | family | people | mind | tech | strategy | science | culture",
  "lang": "en | ar",
  "title": "Short, big idea",
  "body": "2–4 sentence explanation in our own words.",
  "book": "Book title",
  "author": "Author",
  "year": "optional",
  "note": "optional caveat, e.g. a riba note on finance ideas",
  "image": "optional https URL of a public-domain or freely licensed picture",
  "imageCredit": "optional credit line, e.g. 'Wikimedia Commons, public domain'",
  "translations": {
    "ar": { "title": "…", "body": "…", "book": "…", "author": "…", "note": "…" },
    "dr": { "title": "…", "body": "…", "note": "…" }
  }
}
```

- `science`: science and nature (physics, biology, the brain, space, medicine, maths).
- `culture`: art, architecture, literature, philosophy, languages, geography and ideas.
- Older app versions show unknown categories as Mind & Habits, so new ones are safe.
- `image`: a direct `https://upload.wikimedia.org/...` file URL (or another stable host) for a picture whose licence is public domain or CC BY / CC BY-SA, with `imageCredit` naming the source and licence. Maps, manuscript pages, historical paintings, diagrams, photos of places. Leave both out when unsure.
- Wikimedia thumbnails must use a standard width: 20, 40, 60, 120, 250, 330, 500, 960, 1280, 1920 or 3840 px (use 960, or 500 for small originals, never wider than the original). Since 2026 Wikimedia refuses other widths (such as 800px or 1024px) for apps, so the picture never loads. Small originals can use the direct file URL with no `/thumb/`.
- `book` may also hold the title of an essay, lecture, paper, collection of letters or poem (with its author in `author`); [`BOOKS.md`](BOOKS.md) is the queue of works to bring next.

### Languages

- The top-level fields are the card's **original language**: `ar` for books written in Arabic (Ibn Khaldun, al-Ghazali, al-Nawawi…), `en` otherwise.
- `translations` holds the other two of `en`, `ar` and `dr` (Moroccan Darija, written in Arabic script). Every card has all three.
- `book` and `author` in a translation are optional; Darija falls back to the Arabic names.
- The app shows a switch (EN · عربي · دارجة) on each card. Older app builds ignore `translations`.

### Book journeys

Books with 3 or more cards (matched on the top-level `book` field) become **book journeys** in the app: read in the order they appear in this file. Use exactly the same `book` string for every card from one book, and aim for 5–7 distinct ideas per journey book.

### Subject paths

`paths` (after `cards`) are curated reading paths across books, shown in the app's Library:

```json
{ "id": "science-how-we-know", "title": "How science finds the truth", "subtitle": "…",
  "translations": { "ar": { "title": "…", "subtitle": "…" }, "dr": { "title": "…", "subtitle": "…" } },
  "cards": ["card-id-1", "card-id-2"] }
```

- `cards` lists existing card ids in reading order (missing ids are skipped by the app). A card can be in several paths.
- When adding cards, append them to the path they fit (ids never change). Keep each path between 8 and 25 cards; start a new path for a new subject.

## Content rules

- Great books only: works that changed people, countries or ways of thinking, old and new.
- Ideas are paraphrased. No long quotes.
- No scripture or theology from other religions. Islamic cards stick to well-known works and never present a paraphrase as a hadith.
- Finance ideas that depend on interest (riba) get a `note`.
- `id`s never change once published, because the app uses them to track saved and seen cards.
