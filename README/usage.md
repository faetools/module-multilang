Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-multilang
```

Then render the content of pages with `multilang/content` in place of `.Content`:

```go-html-template
{{ partial "multilang/content" . }}
```

For a page `about/index.en.md` with a German one next to it, `about/index.de.md`, it shows both. German pages, and pages without a German version, look as before.

The two are matched by their place: the first paragraph with the first, the second with the second. So both need the same paragraphs, headings and lists in the same order. The build warns where they differ.

Its style goes into the bundle of [module-css-bundler](https://github.com/faetools/module-css-bundler), so each page needs `{{ partial "head/css" . }}` in its head.
