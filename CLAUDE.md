1. First think through the problem, read the codebase for relevant files, and write a plan to todo.md.
2. The plan should have a list of todo items that you can check off as you complete them
3. Before you begin working, check in with me and I will verify the plan.
4. Then, begin working on the todo items, marking them as complete as you go.
5. Please every step of the way just give me a high level explanation of what changes you made
6. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
7. Finally, add a review section to the review.md file after each iteration, where you add comments on what has been changed.
8. **Never push to live (`git push`) unless explicitly prompted.** `git push origin main` deploys straight to production via Cloudflare Pages. Always make and verify changes locally first (build + localhost/dev server), commit locally, and then wait for an explicit go-ahead before pushing. "Publish" or "push it live" from me = go-ahead; finishing a task on its own does not.
9. **Never invent or bump a date.** Google's rater guidelines (Dec 2026, section 9.4) rate pages with fake dates Low or Lowest. `datePublished` = the real publish date, or leave it out if unknown. `dateModified` only on pages whose facts were checked that day (rules page, lake pages). No `<lastmod>` in `public/sitemap.xml`.
