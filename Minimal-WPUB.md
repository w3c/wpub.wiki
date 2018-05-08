As fodder for discussion, here's the code for a minimal WPUB. We haven't said anything about serialization other than it will be JSON, so that's just a guess. Note the HTML file is valid except for `rel=publication`. 

### Folder structure:
```
minimal
  index.html
  manifest.json
```

### Content of index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <title>.</title>
    <link href=manifest.json rel=publication>
  </head>
  <body>
    <p>Call me Ishmael.
</html>
```

### Content of manifest.json

```json
{
  "address": "www.example.com/minimal/",
  "reading-order": [
    "index.html"
  ],
  "reading-progression": "ltr",
  "resources": [
    "index.html", "manifest.json"
  ]
}

```
