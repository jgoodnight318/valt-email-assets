# VALT email assets

Static images served to transactional/marketing emails via the jsDelivr CDN
(`https://cdn.jsdelivr.net/gh/jgoodnight318/valt-email-assets@v1/<file>`).

These live here because the old `valtdata.com/wp-content/uploads/...` paths
became inaccessible (403 AccessDenied) after the WordPress -> Cloudflare site
migration. Email clients need a publicly reachable raster image (Gmail does not
render SVG), so logos are kept as PNG.

| file | use |
|------|-----|
| `valt-logo-white.png` | white VALT wordmark, 480x270, transparent — email headers on dark bg |
