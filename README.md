# Baitul Māl PPMI Mesir — Link in Bio

A static link-in-bio page for **Baitul Māl PPMI Mesir**, an Indonesian Islamic charity organization operating in Egypt. Hosted for free on **GitHub Pages**.

## Folder Structure

```
baitul-mal-links/
├── index.html            # Main page (single file, edit this to update links)
├── site.webmanifest      # PWA manifest
├── favicon.ico           # Browser tab icon
├── favicon-16x16.png
├── favicon-32x32.png
├── apple-touch-icon.png  # iOS home screen icon
└── assets/
    ├── logo.png          # Organization logo (original)
    ├── logo.webp         # Compressed logo for faster loading
    ├── icon-192.png      # PWA icon
    └── icon-512.png      # PWA icon (large)
```

## How to Update a Link

1. Open `index.html` in any text editor.
2. Find the `LINK CONFIGURATION` comment block near the top of `<body>` — it lists every URL and what it does.
3. Search for the button you want to update and change its `href` value.
4. Save the file, then run:

```bash
git add index.html
git commit -m "update: change [button name] link"
git push
```

GitHub Pages will reflect the change within a minute.
