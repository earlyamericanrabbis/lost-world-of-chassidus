# The Lost World of Chassidus

Forgotten Chassidishe seforim, translated into English and arranged by Chassidus.

**Read it online: https://earlyamericanrabbis.github.io/lost-world-of-chassidus/**

Every sefer can be read:

- **In full**: each sefer's page has the whole book on one page, plus a table of contents.
- **By Chassidus**: Karlin, Satmar, Polonne and the rest, grouped by region.
- **By Parsha**: all 54 parshiyos, with everything on each from every sefer.
- **Moadim**: Elul through Tisha B'Av, Shabbos and Rosh Chodesh.
- **Sippurim**: the stories.
- **Hanhagos**: the practices and conduct of the Tzaddikim.
- **Likkutim**, **Pirkei Avos**, **Kabbalah** and **Machshava**.
- **Search**: full text, in English and Hebrew.

Seforim that have been printed (`in_print: true`) get a **Print edition** box with the Amazon link. Other seforim have none.

## Adding to the library

See **[HOW-TO-ADD-CONTENT.md](HOW-TO-ADD-CONTENT.md)**. Everything can be done on github.com in a web browser, or with the form editor at `/admin/`.

## How the repository is laid out

```
_chassidus/    one file per Chassidus (Karlin, Satmar, Polonne...)
_seforim/      one file per sefer (title page, introduction, Amazon link)
_chapters/     one folder per sefer, one file per section of text
_data/         the lists of parshiyos, moadim and regions
_layouts/      page designs (rarely need changing)
_includes/     small reusable page pieces
assets/        covers, pictures and the site's look (css)
templates/     blank forms to copy for a new Chassidus, sefer or section
admin/         the form editor
```

## The website

The site is published by GitHub Pages from the **main** branch (Settings → Pages). Every change you commit appears on the site within a minute or two.

If the repository is ever renamed, change the `baseurl` line in `_config.yml` and the `repo` line in `admin/config.yml` to match.
