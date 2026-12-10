# Website Audit Tools for Small WordPress Sites: What to Use

Most website audit roundups push enterprise suites built for huge stores, leaving a small WordPress owner with hundreds of warnings and no sense of which ones matter. This guide takes the opposite approach: for a site of roughly 10 to 100 pages on shared hosting, run by one person, a free stack covers nearly everything — and you only pay when a clear need shows up.

## Start With the Free Stack

Three free tools handle indexing, speed, and server health without adding load to your own hosting:

- **Google Search Console** — shows noindex pages, "Crawled, currently not indexed" pages, sitemap errors, and Core Web Vitals, straight from Google. It cannot see broken links on pages Google has not visited.
- **PageSpeed Insights** — flags slow Largest Contentful Paint (LCP), render-blocking files, and oversized images, using Lighthouse lab data plus real-user data. It tests one URL at a time, so it misses site-wide patterns.
- **WordPress Site Health** (Tools > Site Health) — catches outdated PHP, inactive plugins, and missing HTTPS, but nothing SEO-related.

One classic trap: if a new page will not show up in Google, check Settings > Reading first — the "Discourage search engines" box is a common post-launch mistake.

## Add a Crawler for What Is Actually on Your Pages

Free tools show what Google thinks; crawlers show what is really on your pages — broken links, redirect chains, duplicate titles, and orphan pages. Desktop crawlers such as Screaming Frog SEO Spider and Sitebulb run on your computer, so you can throttle crawl speed to protect a weak host. Cloud audits such as Semrush Site Audit and Ahrefs Site Audit run on the vendor's servers and add scheduling and email alerts. Avoid audit plugins that scan from your own server where possible: they use CPU and database time, and shared hosting feels it most. If you must use one, run it for a day, then deactivate it.

## Free Options at a Glance

| Tool | Type | Free option | Watch out for |
|---|---|---|---|
| Screaming Frog | Desktop | Crawls up to 500 URLs | Images and scripts count toward the cap; paid licence is annual |
| Sitebulb | Desktop | Free trial | Check current licence terms |
| Semrush Site Audit | Cloud | Free plan with a small monthly page cap | Upsell prompts |
| Ahrefs Site Audit | Cloud | Free for verified sites via Ahrefs Webmaster Tools | Ownership must be verified |

## Which Warnings Actually Matter

Fix these first: noindex left on, "Crawled, currently not indexed" pages (often thin or duplicate content), broken internal links and 404s, redirect chains and loops, slow mobile LCP (aim for 2.5 seconds or less), outdated PHP and vulnerable plugins, and mixed content on HTTPS pages. Mostly noise on a small site: meta description length, low text-to-HTML ratio, crawl budget warnings, missing alt text on decorative images, and chasing a health score of 95 instead of 78. If two tools disagree, trust Search Console — it shows what Google actually sees. Audit every quarter, plus after a redesign, host move, theme change, or plugin cleanup.

## When to Pay

Upgrade only when your site passes 500 URLs, you keep forgetting audits and need scheduled checks, or you manage client sites and want white-label reports and alerts. Back up your site before fixing anything, and test bigger changes on staging.

> **Bottom line:** Start free with Search Console, PageSpeed Insights, Site Health, and a throttled Screaming Frog crawl; fix the short list of real problems, ignore the noise, and add a paid tool only when size, scheduling, or client work demands it.

[Read the full guide on PCSaaS](https://pcsaas.com/website-audit-tool-for-small-wordpress-sites/)
