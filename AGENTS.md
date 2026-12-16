# Repository guide

This is James Maniar-Darling’s personal website. Jekyll builds the site from Markdown, Liquid templates, and Sass.

## Local development

- Run `rv run bundle install` to install the locked dependencies using the Ruby version in `.ruby-version`.
- Run `rv run bundle exec jekyll serve` to preview the site locally.
- Run `rv run bundle exec jekyll build` to check site changes. Edit the source files directly because Jekyll regenerates `_site/`.

## Blog posts

- Put Markdown posts in `_posts/` using `YYYY-MM-DD-slug.md`. Match the filename date to the date in the front matter.
- Follow the existing front matter conventions with `layout: post`, a `title`, and a `date` that includes the local UTC offset.
- For a numbered note, use the next number in the series. Use the filename `YYYY-MM-DD-note-N-slug.md` and the title format `Note #N: Title`.
- Keep post images in `img/posts/` and use paths like `/img/posts/photo.jpg` in Markdown.
- Check both the rendered post and its entry in the blog index at `/posts/`.

## Site structure

- Shared templates live in `_layouts/` and `_includes/`.
- The blog index is `posts/index.html`. The site stylesheet starts at `assets/main.scss`. The vendored Bootstrap 5.3.9 styles in `assets/vendor/bootstrap/` have been migrated locally to the Sass module system.
