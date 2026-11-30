# Noto Sans Cyrillic subsets

The Russian edition uses Noto Sans subsets covering Latin, Cyrillic, combining marks, punctuation and common symbols. The existing Fredoka and Poppins CSS families use Noto Sans for both scripts, so headings and prose do not mix typefaces. Space Mono retains its original Latin device labels and uses Noto Sans only for Cyrillic. The historical filenames contain `cyrillic`, but the subsets now cover both scripts. Both normal and italic files retain the variable weight axis.

Source: Google Fonts, `ofl/notosans/`:

- https://github.com/google/fonts/blob/main/ofl/notosans/NotoSans%5Bwdth,wght%5D.ttf
- https://github.com/google/fonts/blob/main/ofl/notosans/NotoSans-Italic%5Bwdth,wght%5D.ttf
- License: `LICENSE-noto-sans.txt` (SIL Open Font License 1.1).

Prepared with FontTools 4.69.1 and Brotli 1.2.1:

```sh
pyftsubset 'NotoSans[wdth,wght].ttf' --unicodes=U+0000-024F,U+0300-036F,U+0400-052F,U+2000-206F,U+20A0-20CF,U+2100-214F,U+2190-21FF,U+2200-22FF --flavor=woff2 --output-file=noto-sans-cyrillic.woff2
pyftsubset 'NotoSans-Italic[wdth,wght].ttf' --unicodes=U+0000-024F,U+0300-036F,U+0400-052F,U+2000-206F,U+20A0-20CF,U+2100-214F,U+2190-21FF,U+2200-22FF --flavor=woff2 --output-file=noto-sans-cyrillic-italic.woff2
```
