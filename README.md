# blog-posts

Content repository for [gianlucaorpello.com/blog](https://gianlucaorpello.com/blog/).

Posts are written in Markdown. The build script in the main site repo fetches from here, renders each post to HTML, and writes it to `blog/{slug}.html`.

---

## Structure

```
posts/
  index.json            ← Post registry — update this to publish
  tca-architecture.md   ← One .md file per post
  another-post.md
```

---

## Publishing a new post

### 1. Write the Markdown file

Create `posts/{slug}.md`. The slug becomes the URL: `gianlucaorpello.com/blog/{slug}.html`

```markdown
---
title: Understanding The Composable Architecture
date: 2025-03-12
category: TCA
excerpt: A deep dive into how TCA structures iOS apps with unidirectional data flow.
image: https://example.com/cover.jpg
readingTime: 8
---

Your post content starts here.

## Section heading

Normal Markdown — paragraphs, lists, blockquotes, code blocks.

```swift
struct CounterFeature: Reducer {
    struct State: Equatable { var count = 0 }
    enum Action { case increment, decrement }
}
```
```

**Frontmatter fields:**

| Field | Required | Notes |
|---|---|---|
| `title` | yes | Shown in card, page title, OG tags |
| `date` | yes | Format: `YYYY-MM-DD` |
| `category` | yes | See category table below |
| `excerpt` | yes | 1–2 sentences. Shown in card + meta description |
| `image` | no | Absolute URL, min 1200×630px. Falls back to gradient |
| `readingTime` | no | Minutes. Auto-calculated if omitted |

---

### 2. Register in `posts/index.json`

Add an entry. Keep newest-first order.

```json
[
  {
    "slug": "tca-architecture",
    "title": "Understanding The Composable Architecture",
    "date": "2025-03-12",
    "category": "TCA",
    "excerpt": "A deep dive into how TCA structures iOS apps with unidirectional data flow.",
    "image": null,
    "url": "/blog/tca-architecture.html"
  }
]
```

- `slug` — matches the `.md` filename (without extension)
- `url` — must be `/blog/{slug}.html`
- `image` — `null` uses a category gradient; a URL uses that image

---

### 3. Build the site

In the `gianlucaorpello.com` repo:

```bash
node scripts/build-posts.js
```

Generates `blog/{slug}.html` for every post in the index. Then update the sitemap:

```bash
node scripts/update-sitemap.js
```

Commit and push the site repo to deploy.

---

## Categories

| Value | Card color |
|---|---|
| `Swift` | Blue `#0077ff` |
| `SwiftUI` | Blue `#0077ff` |
| `iOS` | Blue `#0077ff` |
| `TCA` | Blue `#0077ff` |
| `Startup` | Green `#30d158` |
| `LegalTech` | Purple `#bf5af2` |
| `Teaching` | Orange `#ff9f0a` |
| `Apple` | Gray `#6e6e73` |

---

## Markdown supported

- Headings `##` `###` `####`
- **Bold** / _italic_
- `inline code` and fenced code blocks (with language tag for formatting)
- Blockquotes `>` — rendered with accent border
- Lists — ordered and unordered
- Images `![alt](url)` — full-width with rounded corners
- Tables
- Horizontal rules `---`

---

## GitHub API rate limit

The build script uses the GitHub Markdown API to render posts (60 req/hour unauthenticated). Set a token to raise the limit:

```bash
export GITHUB_TOKEN=ghp_yourtoken
node scripts/build-posts.js
```
