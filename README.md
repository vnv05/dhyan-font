# Dhyan (ധ്യാൻ)

Dhyan (ധ്യാൻ) is a high-contrast editorial calligraphic Malayalam (Puthiya Lipi) and Latin typeface family in four weights (Regular, Medium, Bold, and ExtraBold). Designed with an angled broad-nib stroke modulation for crisp headlines, magazines, social media quotes, and digital news portals.

## Google Fonts Upstream Repository Structure
This repository follows the [Google Fonts Upstream Specification](https://googlefonts.github.io/gf-guide/upstream.html):

- `fonts/ttf/` — Static TrueType fonts (Google Fonts primary distribution)
- `fonts/otf/` — Static OpenType CFF fonts (Adobe & print)
- `fonts/webfonts/` — WOFF2, WOFF, EOT & CSS webfont kit
- `sources/` — Reproducible UFO master sources & `config.yaml` (`gftools-builder`)
- `METADATA.pb` & `DESCRIPTION.en_us.html` — Google Fonts catalog metadata
- `OFL.txt`, `AUTHORS.txt`, `CONTRIBUTORS.txt` — SIL Open Font License 1.1 & attribution
- `.github/workflows/build-and-qa.yml` — Automated HarfBuzz + FontBakery Google Fonts QA CI

## Publishing to GitHub & Submitting to Google Fonts
1. Create a public GitHub repository at `https://github.com/vnv05/dhyan-font`
2. Push this repository:
   ```bash
   git remote add origin https://github.com/vnv05/dhyan-font.git
   git branch -M main
   git push -u origin main
   ```
3. Replace `YOUR_GITHUB_USERNAME` in `METADATA.pb`, `OFL.txt`, and `AUTHORS.txt` with your GitHub handle.
4. Open a PR or onboarding issue on [google/fonts](https://github.com/google/fonts) referencing your public repository URL.

## License
Licensed under the **SIL Open Font License 1.1** ([OFL.txt](OFL.txt)).
