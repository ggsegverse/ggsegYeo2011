# Yeo 17-Network Cortical Atlas

Brain atlas for the Yeo et al. (2011) 17-network resting-state cortical
parcellation. Contains 2D polygon geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html).

## Usage

``` r
yeo17()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Yeo BTT, Krienen FM, Sepulcre J, et al. (2011). The organization of the
human cerebral cortex estimated by intrinsic functional connectivity.
*Journal of Neurophysiology*, 106(3):1125-1165.
[doi:10.1152/jn.00338.2011](https://doi.org/10.1152/jn.00338.2011)

## See also

Other ggseg_atlases:
[`yeo7()`](https://ggsegverse.github.io/ggsegYeo2011/reference/yeo7.md)

Other cortical_atlases:
[`yeo7()`](https://ggsegverse.github.io/ggsegYeo2011/reference/yeo7.md)

## Examples

``` r
yeo17()
#> 
#> ── yeo17 ggseg atlas ───────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 17
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi region            label       display
#> 1  left      1  lh_17Networks_1  17Networks 1
#> 2  left      2  lh_17Networks_2  17Networks 2
#> 3  left      3  lh_17Networks_3  17Networks 3
#> 4  left      4  lh_17Networks_4  17Networks 4
#> 5  left      5  lh_17Networks_5  17Networks 5
#> 6  left      6  lh_17Networks_6  17Networks 6
#> 7  left      7  lh_17Networks_7  17Networks 7
#> 8  left      8  lh_17Networks_8  17Networks 8
#> 9  left      9  lh_17Networks_9  17Networks 9
#> 10 left     10 lh_17Networks_10 17Networks 10
#> ... with 24 more rows
plot(yeo17())
```
