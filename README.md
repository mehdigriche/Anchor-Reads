# Anchor-Reads

Idea cards from great books, read by the **Learn** tab in the Anchor app.

The app fetches [`learn-feed.json`](learn-feed.json) at most every 12 hours and merges it with the cards bundled in the app. If a card here has the same `id` as a bundled one, this version wins, so a card can be corrected without shipping an app update.

## Card format

```json
{
  "id": "stable-unique-slug",
  "category": "islam | history | money | family | people | mind | tech | strategy",
  "lang": "en | ar",
  "title": "Short, big idea",
  "body": "2–4 sentence explanation in our own words.",
  "book": "Book title",
  "author": "Author",
  "year": "optional",
  "note": "optional caveat, e.g. a riba note on finance ideas"
}
```

## Content rules

- Great books only: works that changed people, countries or ways of thinking, old and new.
- Ideas are paraphrased. No long quotes.
- No scripture or theology from other religions. Islamic cards stick to well-known works and never present a paraphrase as a hadith.
- Finance ideas that depend on interest (riba) get a `note`.
- `id`s never change once published, because the app uses them to track saved and seen cards.
