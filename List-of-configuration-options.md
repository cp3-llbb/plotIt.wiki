- Mandatory fields are marked **bold**.
- [Link to line styles](https://root.cern.ch/root/html/MACRO_TAttLine_5.gif)
- [Link to line widths](https://root.cern.ch/root/html/MACRO_TAttLine_3.gif)
- [Link to fill styles](https://root.cern.ch/root/html/MACRO_TAttFill_5.gif)
- Colors are either [basic ROOT colors](https://root.cern.ch/root/html/MACRO_TColor_1.gif) or [hexadecimal (alpha)RGB](http://www.lug.or.kr/files/cheat_sheet/rgb-hex-cheat-sheet-v1.png)

## plotIt general ('configuration')
Field | Type | Action | Default
-------| -----|--------|----------
width | number | Width (in pixels) of the plots |  |
height| number | Height (in pixels) of the plots |  |
experiment | string | Name of the experiment, appearing in bold above the plot | CMS |
luminosity-label | string | Amount of integrated luminosity appearing above the plot |  |
extra-label | string | Additional text above the plot |  |
root | string | Path to the folder where the files are located |  |
scale | number |  |  |
**luminosity** | number | Integrated luminosity (in pb) used to normalise MC to data. Used by the luminosity label. |  |
luminosity-error | number | Uncertainty (in percent) on the integrated luminosity. Used for the yields table (uncertainty on MC), |  |
error-fill-color | color | | |
error-fill-style | fill style | | |
fit-line-color | color | | root46 |
fit-line-style | line style | | 1 |
fit-line-width | line width | | 1 |
fit-error-fill-color | color |  | root42 |
fit-error-fill-style | fill style |  | 1001 |
fit-n-points | number |  | 1000 |
ratio-fit-line-color | color |  | root46 |
ratio-fit-line-style | line style |  | 1 |
ratio-fit-line-width | line width |  | 1 |
ratio-fit-error-fill-color | color |  | root42 |
ratio-fit-error-fill-style | fill style |  | 1001 |
ratio-fit-n-points | number |  | 1000 |
blinded-range-fill-color | color |  |  |
blinded-range-fill-style | fill style |  |  |
y-axis-format | string |  |  |
mode | string | tree () or hist (retrieve TH1s from files) | hist |
tree-name | string |  |  |
show-overflow | bool | Show under- and overflow |  |
errors-type | string | normal (ie. sqrt(N)), poisson or poisson2 | poisson |
yields-table-stretch | number | Stretch of LaTeX table produced | 1.15 |
yields-table-align | string | Alignment of the LaTeX table. For now only h (processes horizontal, categories vertical) is supported. | h |
yields-table-text-align | string | l/r/c: alignment of text in the LaTeX table's entries. | c |
yields-table-numerical-precision-yields | number | Number of decimals used for the MC yields in the LaTeX table. | 1 |
yields-table-numerical-precision-ratio  | number | Number of decimals used for the data/MC ratio in the LaTeX table. | 2 |

## Plots configuration ('plots')

## Files configuration ('files')

## Additional fields
### Groups ('groups')
### Legend ('legend')
### Systematics configuration ('systematics')
### Additional labels ('labels')
### Database ('database')