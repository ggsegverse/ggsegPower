# Changelog

## ggsegPower 3.0.2

- The package describes itself as part of the ggsegverse

## ggsegPower 3.0.1

- `region` drops the tokens that name no structure – a hemisphere left
  inside the name, and generic filler like `region`, `parcel` and
  `7networks`. Where the hemisphere was in the name, `region` now groups
  the two sides instead of splitting them
- Auto-derived `display` names are readable: separators become spaces
  and the result is title-cased. Acronyms and designations keep the
  source’s own casing, and a curated `display` is untouched
- `label` is unchanged, so anything keyed on it – as it should be – is
  unaffected

## ggsegPower 3.0.0

- `power` is rebuilt with the current ggseg.extra pipeline as an S7
  `ggseg_atlas`; `region` follows the label/region/display contract and
  `display` keeps the source spelling. The geometry is polished
  (simplified and smoothed), which makes the package markedly smaller.
  The fsaverage5 annotation files the build reads are restored to
  `data-raw/` so the atlas can be regenerated. Requires ggseg.formats
  \>= 0.0.4.9073.

## ggsegPower 2.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.
