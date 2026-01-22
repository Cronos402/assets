# Cronos402 Brand Assets

Official brand assets for Cronos402 - the first MCP payment gateway built exclusively for the Cronos blockchain.

## 📦 Contents

### Logos

- **`Cronos402-logo-light.svg`** - Full logo for light backgrounds
- **`Cronos402-logo-dark.svg`** - Full logo for dark backgrounds
- **`Cronos402-symbol-light.svg`** - Symbol/icon only for light backgrounds
- **`Cronos402-symbol-dark.svg`** - Symbol/icon only for dark backgrounds

### Banners

- **`brand-banner.svg`** - Vector brand banner
- **`brand-banner.png`** - Raster brand banner (55KB)
- **`cover.svg`** - Cover image

### Animations

- **`import-animation.gif`** - Import flow animation (122KB)

### Architecture Diagrams

- **`architecture.svg`** - Architecture diagram (vector format)
- **`architecture.png`** - Architecture diagram (high-res raster, 357KB)

### Favicons & Icons

- **`favicon.ico`** - Multi-size favicon (16x16, 32x32, 48x48)
- **`apple-touch-icon.png`** - Apple device home screen icon (180x180)
- **`icon-192.png`** - PWA icon (192x192)
- **`icon-512.png`** - PWA icon (512x512)

## 🎨 Usage Guidelines

### Logo Usage

**DO:**
- Use the light logo on dark backgrounds
- Use the dark logo on light backgrounds
- Maintain clear space around the logo
- Use vector formats (SVG) when possible

**DON'T:**
- Distort or stretch the logo
- Change the colors
- Add effects or shadows
- Use low-resolution versions

### Favicon Integration

For Next.js projects, copy favicon files to the `app/` directory:

```bash
cp favicon.ico app/
cp apple-touch-icon.png app/
cp icon-192.png app/
cp icon-512.png app/
```

Next.js 13+ will automatically detect these files and generate the appropriate meta tags.

### Color Palette

The Cronos402 brand uses colors that complement the Cronos blockchain identity while maintaining its own distinctive character.

## 📋 File Specifications

| File | Format | Dimensions | Size | Use Case |
|------|--------|------------|------|----------|
| Logo (light/dark) | SVG | Vector | ~1.6KB | Primary branding |
| Symbol (light/dark) | SVG | Vector | ~1.3KB | App icons, favicons |
| Brand banner | SVG/PNG | Variable | 9KB/55KB | Social media, headers |
| Cover | SVG | Vector | 3.7KB | Documentation cover |
| Architecture diagram | SVG/PNG | 1400x600px | 13KB/357KB | Technical documentation |
| Import animation | GIF | Variable | 122KB | Feature demonstrations |
| Favicon | ICO | 16/32/48px | 15KB | Browser tabs |
| Apple touch icon | PNG | 180x180px | 27KB | iOS home screen |
| PWA icon (192) | PNG | 192x192px | 31KB | Android home screen |
| PWA icon (512) | PNG | 512x512px | 177KB | Splash screens |

## 🔗 Related Repositories

- [Main App](https://github.com/Cronos402/app) - Dashboard and web interface
- [Documentation](https://github.com/Cronos402/docs) - Technical documentation
- [SDK](https://github.com/Cronos402/sdk) - JavaScript SDK
- [MCP Server](https://github.com/Cronos402/mcp) - Core MCP server

## 📄 License

These assets are part of the Cronos402 project and are protected by copyright. Please contact the team for usage permissions outside of the Cronos402 project.

---

Built with ❤️ for the Cronos ecosystem
