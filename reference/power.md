# Power Functional Network Cortical Parcellation

Brain atlas for the Power cortical parcellation with 129 regions based
on functional network organization of the human brain. Contains 2D
polygon geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html).

## Usage

``` r
power()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Power JD, Cohen AL, Nelson SM, Wig GS, Barnes KA, Church JA, Vogel AC,
Laumann TO, Miezin FM, Schlaggar BL, Petersen SE (2011). Functional
Network Organization of the Human Brain. *Neuron*, 72(4):665-678.
[doi:10.1016/j.neuron.2011.09.006](https://doi.org/10.1016/j.neuron.2011.09.006)

## Examples

``` r
power()
#> 
#> ── power ggseg atlas ───────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 65
#> Hemispheres: left, right
#> Views: inferior, medial, lateral, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region           label      display
#> 1  left      1  lh_LH_region_1  LH Region 1
#> 2  left      2  lh_LH_region_2  LH Region 2
#> 3  left      3  lh_LH_region_3  LH Region 3
#> 4  left      4  lh_LH_region_4  LH Region 4
#> 5  left      5  lh_LH_region_5  LH Region 5
#> 6  left      6  lh_LH_region_6  LH Region 6
#> 7  left      7  lh_LH_region_7  LH Region 7
#> 8  left      8  lh_LH_region_8  LH Region 8
#> 9  left      9  lh_LH_region_9  LH Region 9
#> 10 left     10 lh_LH_region_10 LH Region 10
#> ... with 120 more rows
plot(power())
```
