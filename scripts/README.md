# scripts

`banner.py` generates `assets/banner-{dark,light}.svg` and `assets/divider.svg`, with the
fonts subset and embedded (GitHub's image proxy blocks external fonts).

```sh
pip install fonttools brotli        # Python 3.10+
python scripts/banner.py            # regenerate assets/
python scripts/banner.py --check    # exit 1 if assets/ is out of date
```

Fonts: `@fontsource/cinzel`, `marcellus-sc` and `sorts-mill-goudy` 5.3.0, as installed by
`npm ci` in site-perso. Lookup order: the path on the command line, `$BANNER_FONTS`,
`../site-perso`, `~/Projects/site-perso`. Each may be a site-perso checkout, its
`node_modules`, or an `@fontsource` directory. Without site-perso, run
`npm i @fontsource/cinzel@5.3.0 @fontsource/marcellus-sc@5.3.0 @fontsource/sorts-mill-goudy@5.3.0`
anywhere and pass that directory. Output is byte-for-byte reproducible for a given font version.
