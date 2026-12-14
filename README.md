# Understanding … in a visual way

Landing page for the book collection by Aurélie Vache:

- **Understanding Kubernetes in a visual way**
- **Understanding Docker in a visual way**
- **Understanding Kyverno in a visual way**

Available in paperback on [Amazon](https://www.amazon.com/stores/author/B09WHB5YR6) and as ebooks on [Gumroad](https://aurelievache.gumroad.com/), individually or as a [bundle](https://aurelievache.gumroad.com/l/understanding-visual-way-collection).

## Structure

```
index.html            # the whole page
style.css             # styles (desktop + mobile)
images/covers/        # book covers
images/pages/         # sample interior pages
images/avatar.jpg     # author sketch
images/og-collection.jpg  # social sharing preview
```

No build step: open `index.html` in a browser, or run `python3 -m http.server` and go to http://localhost:8000.

## Update the buy links

Each book has two buttons in `index.html`, marked with `data-buy="kubernetes-paperback"`, `data-buy="kubernetes-ebook"` and so on.
Paperback buttons link to each book's Amazon.com page, ebook buttons to its Gumroad product page. The bundle button is marked `data-buy="bundle"`.

## Deploy on GitHub Pages

1. Push to `main`.
2. In the repository, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, then pick `main` and `/ (root)`.
3. The site is served at **https://inavisualway.com/** (custom domain set in the `CNAME` file and in Settings → Pages).

The social preview (`og:image`, `twitter:image`), `og:url` and `canonical` tags in `index.html`, as well as `sitemap.xml` and `robots.txt`, use this domain: update them if it changes.
