# Noto Sans Cyrillic subsets

The Russian edition uses the U+0400–052F subset of Noto Sans for Cyrillic glyphs in the existing Fredoka, Poppins and Space Mono CSS families. Latin glyphs retain the original fonts. Both normal and italic files retain the variable weight axis.

Source: Google Fonts, `ofl/notosans/`:

- https://github.com/google/fonts/blob/main/ofl/notosans/NotoSans%5Bwdth,wght%5D.ttf
- https://github.com/google/fonts/blob/main/ofl/notosans/NotoSans-Italic%5Bwdth,wght%5D.ttf
- License: `LICENSE-noto-sans.txt` (SIL Open Font License 1.1).

Prepared with FontTools 4.69.1 and Brotli 1.2.1:

```sh
pyftsubset 'NotoSans[wdth,wght].ttf' --unicodes=U+0400-052F --flavor=woff2 --output-file=noto-sans-cyrillic.woff2
pyftsubset 'NotoSans-Italic[wdth,wght].ttf' --unicodes=U+0400-052F --flavor=woff2 --output-file=noto-sans-cyrillic-italic.woff2
```
