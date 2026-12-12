**[Goodreads Scraper](https://apify.com/dz_omar/goodreads-scraper?fpr=smcx63)** exports **Goodreads books** from any **book, author, Listopia list, genre, shelf or series** link: title, every author with their role, **average rating, ratings count, reviews count and star distribution**, genres, pages, format, **ISBN / ISBN13 / ASIN**, language, publisher, publication and first-published dates, series, awards, characters, places, description and cover, plus **author profiles**. Paste the links and press Start.

Perfect for **publishers and literary agents**, **booksellers and e-commerce teams**, **book marketers**, **researchers and data scientists** and **app builders** who need clean, complete Goodreads data for catalogs, market research, recommendations and trend tracking.

## What does Goodreads Scraper do?

- **Every kind of Goodreads link** — a book, an author (profile + their books), a Listopia list (up to 10,000 books), a genre (`/genres/fantasy`, new releases, most read this week), a shelf (`/shelf/show/mystery`) or a series.
- **Full book details** — the rating distribution (1 to 5 stars), reviews count, genres, pages, format, ISBN / ISBN13 / ASIN, language, publisher, edition and first-published dates, series with the book's number, literary awards (winner / nominee), characters, places, description, and every contributor (author, translator, illustrator, editor).
- **Reader signals** — "currently reading" and "want to read" counts, quotes and questions counts, written reviews per language.
- **List context** — each book keeps where it stood on the page it came from: Listopia rank, score and votes, times shelved, series position.
- **Author profiles** — name, photo, bio, followers, number of works, average rating, ratings, reviews and shelved counts, Goodreads Author badge.
- **One row per book**, even when a book appears in several of your links, and every field on every row so CSV columns line up.
- **Fast mode** — turn off **Full book details** to get only what the list pages show (title, author, rating, ratings count, cover, rank / score / votes) at a much higher speed.

### What data can you extract from Goodreads?

| Category | Fields |
|---|---|
| Book | `bookId`, `workId`, `url`, `title`, `titleComplete`, `originalTitle`, `description`, `descriptionHtml`, `coverUrl` |
| Authors | `author`, `authorUrl`, `authors` (name, role, author id, link, Goodreads Author) |
| Ratings | `averageRating`, `ratingsCount`, `reviewsCount`, `ratingDistribution` (ratings per star), `reviewLanguages` |
| Readers | `currentlyReadingCount`, `wantToReadCount`, `quotesCount`, `questionsCount` |
| Edition | `pages`, `format`, `isbn`, `isbn13`, `asin`, `language`, `publisher`, `publicationDate`, `ebookPrice`, `buyLinks` |
| Work | `firstPublishedDate`, `publishedYear`, `genres`, `series` (name, link, number), `awards` (name, year, category, winner / nominee), `characters`, `places`, `editionsCount`, `editionsUrl` |
| List context | `listing.position`, `listing.rank`, `listing.score`, `listing.votes`, `listing.shelvedCount`, `listing.seriesPosition` |
| Author profile | `name`, `imageUrl`, `description` (bio), `followersCount`, `worksCount`, `isGoodreadsAuthor`, `averageRating`, `ratingsCount`, `reviewsCount`, `shelvedCount`, `booksUrl` |

### Why use Goodreads Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring** and **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) without managing any infrastructure. Schedule a weekly run to track a list, a genre's new releases or an author's catalog.

## How to scrape Goodreads

1. Open Goodreads Scraper in Apify Console.
2. Paste one or more links into **Goodreads links** (for example `https://www.goodreads.com/list/show/1.Best_Books_Ever`).
3. Set **Max books per link** (start with `10`; `0` = every book the page lists).
4. Keep **Full book details** on for every field, or turn it off for the list fields only.
5. Click **Start**. Download the results as JSON, CSV or Excel, or read them over the API.

## How much does it cost to scrape Goodreads?

The Actor uses **pay-per-event pricing**: you pay for the results delivered to your dataset, and the platform usage (compute and proxy) is included.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Book (one book row) | $0.002 | $0.0018 | $0.0016 | $0.0015 |
| Author profile (one author row, author links only) | $0.002 | $0.002 | $0.002 | $0.002 |
| Run start | $0.005 | $0.005 | $0.005 | $0.005 |

- **1,000 books** cost **$2.00** on FREE and **$1.50** on GOLD (+ the run start).
- Duplicates, notice and error rows and anything that could not be delivered are never charged.
- Set the run's **Maximum cost per run** to cap what a run may spend; the run stops cleanly at that limit and keeps everything delivered.
- Test with **Max books per link** set to `10` first.

## Input and output examples

### Input

```json
{
    "startUrls": [
        { "url": "https://www.goodreads.com/list/show/1.Best_Books_Ever" },
        { "url": "https://www.goodreads.com/author/show/153394.Suzanne_Collins" },
        { "url": "https://www.goodreads.com/genres/new_releases/fantasy" },
        { "url": "https://www.goodreads.com/book/show/5907.The_Hobbit" }
    ],
    "maxBooksPerSource": 10,
    "includeBookDetails": true,
    "includeAuthorBooks": true,
    "authorBooksSort": "popularity"
}
```

| Input value | What it extracts |
|---|---|
| `https://www.goodreads.com/book/show/<id>` | that book |
| `https://www.goodreads.com/author/show/<id>` (or `/author/list/<id>`) | the author's profile row, then their books (sorted as you choose) |
| `https://www.goodreads.com/list/show/<id>` | the books of a Listopia list, in list order (Goodreads shows up to 10,000) |
| `https://www.goodreads.com/genres/<genre>` | the genre's most-shelved books (Goodreads shows the first 50 to visitors) |
| `https://www.goodreads.com/genres/new_releases/<genre>` / `most_read/<genre>` | the genre's new releases (100) / most read this week (50) |
| `https://www.goodreads.com/shelf/show/<shelf>` | the shelf's most-shelved books (first 50) |
| `https://www.goodreads.com/series/<id>` | every book of the series |

### Output

Each book is one row (`type: "book"`); author links add one profile row (`type: "author"`). The dataset's **Books**, **Ratings** and **Authors** views show the main columns; the JSON has every field.

### Book record

```json
{
    "type": "book",
    "bookId": "2767052",
    "workId": "2792775",
    "url": "https://www.goodreads.com/book/show/2767052-the-hunger-games",
    "title": "The Hunger Games",
    "titleComplete": "The Hunger Games (The Hunger Games, #1)",
    "originalTitle": "The Hunger Games",
    "author": "Suzanne Collins",
    "authorUrl": "https://www.goodreads.com/author/show/153394.Suzanne_Collins",
    "authors": [
        { "name": "Suzanne Collins", "role": "Author", "authorId": "153394", "url": "https://www.goodreads.com/author/show/153394.Suzanne_Collins", "isGoodreadsAuthor": false }
    ],
    "averageRating": 4.36,
    "ratingsCount": 10423671,
    "reviewsCount": 287478,
    "ratingDistribution": { "1": 135158, "2": 244429, "3": 1129597, "4": 3170431, "5": 5744056 },
    "currentlyReadingCount": 129755,
    "wantToReadCount": 1995420,
    "genres": ["Young Adult", "Dystopia", "Fiction", "Fantasy", "Science Fiction", "Romance", "Adventure", "Audiobook", "Book Club", "Teen"],
    "pages": 374,
    "format": "Hardcover",
    "isbn": "0439023483",
    "isbn13": "9780439023481",
    "asin": "0439023483",
    "language": "English",
    "publisher": "Scholastic Press",
    "publicationDate": "2008-10-14",
    "firstPublishedDate": "2008-09-14",
    "publishedYear": 2008,
    "series": [{ "name": "The Hunger Games", "url": "https://www.goodreads.com/series/73758-the-hunger-games", "position": "1" }],
    "awards": [{ "name": "Georgia Peach Book Award", "url": "https://www.goodreads.com/award/show/214-georgia-peach-book-award", "year": 2009, "category": null, "designation": "WINNER" }],
    "characters": ["Katniss Everdeen", "Peeta Mellark", "Primrose Everdeen"],
    "places": ["District 12, Panem", "Capitol, Panem", "Panem"],
    "description": "Winning means fame and fortune. Losing means certain death. The Hunger Games have begun....",
    "coverUrl": "https://m.media-amazon.com/images/S/compressed.photo.goodreads.com/books/1586722975i/2767052.jpg",
    "editionsUrl": "https://www.goodreads.com/work/editions/2792775",
    "quotesCount": 1252,
    "questionsCount": 519,
    "reviewLanguages": [{ "language": "en", "count": 243479 }, { "language": "es", "count": 12572 }],
    "ebookPrice": 9.99,
    "listing": { "position": 1, "rank": 1, "score": 4604834, "votes": 46787, "shelvedCount": null, "seriesPosition": null, "title": "The Hunger Games (The Hunger Games, #1)" },
    "_meta": { "source": "list 1.Best_Books_Ever", "sourceType": "list", "sourceUrl": "https://www.goodreads.com/list/show/1.Best_Books_Ever", "detailStatus": "ok", "scrapedAt": "2026-12-11T23:20:53.128Z" }
}
```

### Author record

```json
{
    "type": "author",
    "authorId": "656983",
    "name": "J.R.R. Tolkien",
    "url": "https://www.goodreads.com/author/show/656983.J_R_R_Tolkien",
    "imageUrl": "https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/authors/1795089990i/656983._UX200_CR0,0,200,200_.jpg",
    "description": "John Ronald Reuel Tolkien: writer, artist, scholar, linguist. Known to millions around the world as the author of The Lord of the Rings, ...",
    "followersCount": 80644,
    "worksCount": 794,
    "isGoodreadsAuthor": false,
    "averageRating": 4.38,
    "ratingsCount": 13033049,
    "reviewsCount": 295807,
    "shelvedCount": 21346870,
    "booksUrl": "https://www.goodreads.com/author/list/656983",
    "_meta": { "source": "author 656983", "sourceType": "author", "sourceUrl": "https://www.goodreads.com/author/show/656983.J_R_R_Tolkien", "profileFromBook": "5907", "scrapedAt": "2026-12-11T23:06:22.000Z" }
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Etsy Product & Reviews Scraper](https://apify.com/dz_omar/etsy-product-reviews-scraper?fpr=smcx63)** | Full Etsy product data from any URL plus buyer reviews with rating & media filters |
| **[Shopee Reviews Scraper](https://apify.com/dz_omar/shopee-reviews-scraper?fpr=smcx63)** | Photos, Videos & Star-Rating Filters |
| **[TikTok Shop Reviews Scraper](https://apify.com/dz_omar/tiktok-shop-reviews-scraper?fpr=smcx63)** | 16 Markets, Photos & Ratings |
| **[DoorDash Reviews Scraper](https://apify.com/dz_omar/doordash-review-scraper?fpr=smcx63)** | DoorDash store reviews: star ratings, ordered items, reviewer profiles & photos |
| **[DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63)** | DoorDash stores, full menus, featured items, delivery fees & customer reviews |

<!-- RECOMMENDED:END -->

## FAQ

### Is it legal to scrape Goodreads?

The Actor collects only public data that Goodreads shows to any visitor who is not logged in. Goodreads' terms of use may restrict automated collection, and some data (for example the bio of a living author) can be personal data; you are responsible for how you use it. See the Legal & compliance section below.

### Do I need a Goodreads account or cookies?

No. Everything is read logged out, with links only.

### Can I search Goodreads by keyword or get reviews?

No. Goodreads closes its search and review pages to automated tools (robots.txt), so the Actor does not read them. Paste book, author, list, genre, shelf or series links instead; every book row carries the reviews count, the star distribution and the written reviews per language.

### Why does a genre or shelf give only 50 books?

Goodreads shows visitors who are not logged in only the first 50 books of a genre or shelf page. For more books of a genre, add its Listopia lists (for example `https://www.goodreads.com/list/tag/fantasy` shows them) or its new releases page.

### Why does a Listopia list stop at 10,000 books?

Goodreads lists 100 books a page and stops at page 100, so the deepest a list can be read is its first 10,000 books.

### Why are ISBN and ISBN13 sometimes empty?

They are the values of the edition Goodreads shows on the book page; editions that only have an ASIN (often e-books) leave them empty. The `asin`, `format` and `publisher` fields say which edition it is.

### How can I keep the cost down?

Turn off **Full book details** when the list fields (title, author, average rating, ratings count, cover, rank / score / votes) are enough: the run is much faster and each book costs the same. Use **Max books per link** to take a sample.

### Can I use Goodreads Scraper in Make, Zapier, n8n or my own code?

Yes. Use the Apify integrations, the Apify API, or the JavaScript and Python clients; schedule the Actor to monitor a list, a genre or an author every week.

### Why did my run return fewer books than I asked for?

| Situation | What you see | What to do |
|---|---|---|
| The page lists fewer books | fewer rows, no error | nothing - that is all Goodreads lists |
| A book already delivered from another of your links | one row for it | nothing - each book is delivered once |
| A link that is not a book, author, list, genre, shelf or series page | a `notice` row naming the skipped link | paste one of those links |
| A book, list or author that does not exist | an `error` row | check the link |
| Goodreads did not answer for a link or some book pages | an `error` row; nothing charged for them | run again later |
| Your maximum cost per run is reached | the status says so | raise the limit |

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — only what Goodreads shows to any visitor; no login, no account, no cookies, and nothing behind a login.
- **Pages closed to automated tools are not read** — no search, review, work or API pages (Goodreads' robots.txt).
- **Moderate request rates** — paced requests with back-off when the site slows down.
- **Terms of use** — Goodreads' terms of use may restrict automated collection; you are responsible for making sure your use complies with them.
- **Personal data** — author profiles carry the name, photo and bio the author or Goodreads published; use them in line with GDPR, CCPA and the other laws that apply to you. The scraper keeps no copy of your results outside your own Apify account.
- **Commercial use** — suitable for catalog building, market research, recommendations and trend tracking, subject to the points above.
- No affiliation with or endorsement by Goodreads or Amazon is implied.

---

*Goodreads Scraper — by FlowExtract API. Turn any website into structured data.*
