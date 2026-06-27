# Adding a new post

1. Write the post as an HTML file in `gianlucaorpello.com/blog/<slug>.html`
2. Add an entry to `posts/index.json` in **this** repo:

```json
{
  "title": "Post title",
  "slug": "post-slug",
  "url": "https://gianlucaorpello.com/blog/post-slug.html",
  "date": "YYYY-MM-DD",
  "category": "Swift",
  "excerpt": "One or two sentence summary shown on the listing card.",
  "image": null
}
```

### `category` values and their card colors

| category   | color   |
|------------|---------|
| `Swift`    | #0077ff |
| `SwiftUI`  | #0077ff |
| `iOS`      | #0077ff |
| `TCA`      | #0077ff |
| `Startup`  | #30d158 |
| `LegalTech`| #bf5af2 |
| `Teaching` | #ff9f0a |

### `image` field

- `null` → gradient cover generated from the category color
- URL string → used as the card cover `<img src>`

### How it connects

`gianlucaorpello.com/blog/index.html` fetches:
```
https://raw.githubusercontent.com/gianlucaorpello/blog/main/posts/index.json
```
Push to `main` and the listing updates automatically (no build step).
