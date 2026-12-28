# ggsegPower 3.0.1

- The package describes itself as part of the ggsegverse

# ggsegPower 3.0.0

* `power` is rebuilt with the current ggseg.extra pipeline as an S7
  `ggseg_atlas`; `region` follows the label/region/display contract and
  `display` keeps the source spelling. The geometry is polished (simplified
  and smoothed), which makes the package markedly smaller. The fsaverage5
  annotation files the build reads are restored to `data-raw/` so the atlas
  can be regenerated. Requires ggseg.formats >= 0.0.4.9073.

# ggsegPower 2.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped installs.
  Plots are unchanged.

