# Queueing a review

1. Add a file to `_posts/` named `YYYY-MM-DD-short-title.md`, using the publish date.
2. Start it with this front matter, with the same date:

   ```yaml
   ---
   title: "Review title"
   date: 2027-01-12 00:00:00
   description: "One sentence for the listing page."
   featured_image: /assets/img/pages/your-image.jpg
   author: Your Name
   ---
   ```

3. Open a pull request. The build check also builds queued reviews, so mistakes show up early.
4. Merge it whenever you like. The review stays off the site until its date has passed.

## When it goes live

The site is rebuilt every Tuesday at 07:17 UTC, and on every push to `main`. A review appears at the first rebuild after its `date`, so date it for a Tuesday to publish that morning. GitHub can start scheduled runs late.

- **Dates are in UTC.** The `date` in the front matter decides, not the file name.
- **To publish sooner,** set `date` to today or earlier and merge, or run "Build and deploy site" from the Actions tab once the date has passed.
- **To change the weekly time,** edit the `cron` line in `.github/workflows/pages.yml`.
- **Queued is not secret.** This repository is public, so anyone can read a queued review here before its date.
- **If the repository is quiet for 60 days,** GitHub turns the schedule off. Turn it back on from the Actions tab.
