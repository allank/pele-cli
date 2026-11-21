# Brand assets

| File | Use |
|---|---|
| `logo.svg` | Logo source: two Diagram nodes joined by an arrow. |
| `logo-512.png` | Logo export, 512 × 512, transparent corners. |
| `social-preview.svg` | Source for the GitHub social preview. |
| `social-preview.png` | Social preview export, 1280 × 640, for **Settings → General → Social preview**. |
| `preview.mmd`, `preview.css` | The Diagram and Style block shown in the social preview. |
| `preview-diagram.png` | That Diagram, rendered by `pele-cli` itself. |

Colors: ink `#100f0f`, paper `#fffcf0`, surface `#f2f0e5`, accent `#da702c`.

## Regenerate

From this directory, with a release build of `pele-cli` and [`resvg`](https://github.com/linebender/resvg) on your `PATH`:

```sh
pele-cli render preview.mmd --style preview.css --scale 3 --transparent -o preview-diagram.png
resvg -w 512 logo.svg logo-512.png
resvg --skip-system-fonts --use-fonts-dir ../../assets/fonts social-preview.svg social-preview.png
```

The social preview uses only the Inter and JetBrains Mono files in `assets/fonts`, so it renders the same on every machine.
