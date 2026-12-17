# Project Duskara

The setting books and the novels of Duskara, released under CC BY-SA 4.0. The website [www.projectduskara.com](https://www.projectduskara.com) is built from this repo by [projectduskara.github.io](https://github.com/projectduskara/projectduskara.github.io).

```
sources/   the books, synced from the private repo (do not edit here)
fonts/     the fonts of the books (PDFs and website)
```

On every push to `main`, **Build and Release Publications** makes a GitHub release (PDF, EPUB, ODT, Markdown) for each book whose source changed. The tag is `<book>-v<version>`, from the `version` of the front matter. At the end it signals the website repo to rebuild (secret `SITE_DISPATCH_TOKEN`; without it the website rebuilds every night).

A novel is published here when the private repo syncs its manuscript to `sources/fiction/<novel>/`.
