# signup-fraud-laravel

**Version 0.1.0** | Written for a real page, kept deliberately small.

A blog post series about fake sign-ups, with a detector demo.

### In this version

- Laravel package with the face search widget and ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Blade component version
- Publishable config
- Pest tests

### Run

1. `composer require` this package (or add it as a path repository).
2. Set `FACESEEK_REF` in `.env`.
3. Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

See also https://faceecho.com (hosted face search).

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
