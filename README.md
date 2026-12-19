# Reviews — yusan.me/reviews

Long-form, source-checked companions to the @reviewer.inc Instagram posts. Quarto site; every push to `main` publishes to https://yusan.me/reviews/ via GitHub Actions.

## Adding a review
1. Add `posts/post-NN-slug.qmd` with frontmatter: `title`, `author`, `date`, `categories` (one of `♦ Company Review`, `♣ Idea Review`, `♥ Research Review`, `♠ Wild Review`, or `Start here`), `description`, `draft`.
2. Keep the claims table and numbered Sources section intact. Leave out production notes (approvals, design decisions, source-reel credits).
3. Keep `draft: true` until the Instagram post is live. `draft-mode: gone` means drafts are not built or published at all.
4. When a suit gets its first post, add its section to `index.qmd` (copy the ♦ Company block and change the `include` category).
