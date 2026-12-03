# Favicons

Alles, was eine Website oder Web-App für Browser-Tab, Homescreen und PWA braucht. In kleinen Größen (bis 28px) zeigt das Icon den Lumen-Balken statt des „l“.

- `favicon.svg` – Browser-Tab, 24er Raster, Balken-Variante mit feiner Zinc-800-Kante für dunkle Tabs.
- `apple-touch-icon.png` – 180 × 180, randlos und deckend (iOS rundet selbst ab).
- `icon-192.png`, `icon-512.png` – Web-App-Manifest, `purpose: "any"`, mit abgerundeten Ecken.
- `icon-maskable-512.png` – Web-App-Manifest, `purpose: "maskable"`, randlos mit verkleinertem „l“ in der Schutzzone.

Einbinden:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#09090b">
```

Ein `favicon.ico` für sehr alte Browser lässt sich hier nicht ablegen (Dateityp nicht unterstützt); bei Bedarf aus `favicon.svg` erzeugen.
