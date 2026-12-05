# Changelog

## [Unreleased] — from 9c51798 to b52afe4 (2026-12-05)

### Changed
- Updated the module for Silverstripe 5 compatibility, including the Sunnysideup package requirements.
- The "edit this field for all items" sorter message on carousel items now uses the current Silverstripe 5 naming method (`plural_name()`) instead of the deprecated `i18n_plural_name()`.
- Carousel item template lookup now uses `static::class` rather than `get_class($this)`; behaviour is unchanged.
- Added strict typing declarations to several classes and removed unused imports. No functional effect is expected.

### Fixed
- The related document `onBeforeWrite` hook is now `protected`, as Silverstripe 5 expects. It was previously public.

### Dependencies
- `sunnysideup/selected-colour-picker`: `dev-master` -> `5.x-dev`
- `sunnysideup/perfect_cms_images`: `dev-master` -> `5.x-dev`
- `sunnysideup/dataobjectsorter`: `dev-master` -> `5.x-dev`
- `sunnysideup/sswebpack_engine_only` (dev): `dev-master` -> `5.x-dev`
- No major version number bumps. These are branch switches from the master branches to the 5.x development branches.

### ⚠️ Review carefully
- Dependencies are now pinned to `5.x-dev` branches, which are unstable and may change without notice. Check they resolve correctly and that the locked versions are as expected.
- `onBeforeWrite` on `CarouselRelatedDocument` changed from public to protected. Any code that calls it directly from outside the class will break.
- The `SelectedColourPickerFormFieldDropdown` import was removed from `CarouselItem`. This is only a problem if it was referenced elsewhere in the class.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
