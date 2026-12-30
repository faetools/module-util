Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-util
```

In a shortcode, `inner-map` renders what is between its tags and maps it. This card shows the heading in bold, and the paragraphs below it:

```go-html-template
{{ $map := partial "inner-map" (dict "Inner" .Inner "Page" .Page) }}
<div class="card">
	{{ with $map.h2_first }}<strong>{{ .content.raw }}</strong>{{ end }}
	{{ range $map.p }}{{ .raw }}{{ end }}
</div>
```

- `$map.p` lists all the paragraphs, `$map.p_first` is the first one, and `$map.elements` lists everything in order.
- Each element has its HTML in `raw`, its `tagName`, its attributes, such as `id` or `src`, and in `content` a map of what is in it.
- The map ends at the first text that is not in an element.

`html-map` does the same for any HTML.

To change the elements of a page and render them again in their order, use [module-html-nodes](https://github.com/faetools/module-html-nodes).
