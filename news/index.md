# Changelog

## ggsegYeo2011 3.0.2

- The package describes itself as part of the ggsegverse

## ggsegYeo2011 3.0.1

- `region` drops the tokens that name no structure – a hemisphere left
  inside the name, and generic filler like `region`, `parcel` and
  `7networks`. Where the hemisphere was in the name, `region` now groups
  the two sides instead of splitting them
- Auto-derived `display` names are readable: separators become spaces
  and the result is title-cased. Acronyms and designations keep the
  source’s own casing, and a curated `display` is untouched
- `label` is unchanged, so anything keyed on it – as it should be – is
  unaffected

## ggsegYeo2011 3.0.0

- `yeo7` and `yeo17` are rebuilt with the current ggseg.extra pipeline
  as S7 `ggseg_atlas` objects; `region` now follows the
  label/region/display contract and `display` keeps the source spelling.
  Requires ggseg.formats \>= 0.0.4.9073. The geometry is also polished
  (simplified and smoothed), which makes the package markedly smaller.

## ggsegYeo2011 2.0.3

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.

## ggsegYeo2011 2.0.0

### Breaking changes

- `yeo7` and `yeo17` are now `ggseg_atlas` objects (from ggseg.formats)
  containing both 2D and 3D data. The separate `yeo7_3d` and `yeo17_3d`
  objects have been removed.

- Use `ggplot() + ggseg::geom_brain(atlas = yeo7)` for 2D plots and
  `ggseg3d::ggseg3d(atlas = yeo7)` for 3D plots — both from the same
  object.

- `ggseg.formats` is now a hard dependency (in Depends).

- Package URLs updated from `LCBC-UiO` to `ggseg` GitHub organisation.

## ggsegYeo2011 1.0.2

- fixed atlas names for yeo17 to have region names rather than network
  counts

## ggsegYeo2011 1.0.01

- made atlases compatible with ggseg 1.6.0
- Added a `NEWS.md` file to track changes to the package.
