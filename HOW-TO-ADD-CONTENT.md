# How to add to the library

You never need a terminal or any programming for this. Each Chassidus, each sefer and each section of a sefer is one small text file. When you save a file on github.com, the website updates itself within a minute or two.

## The three folders that matter

| Folder | What goes in it | One file per… |
|---|---|---|
| `_chassidus/` | About each Chassidus | Chassidus |
| `_seforim/` | Title page, introduction and Amazon link | sefer |
| `_chapters/` | The English text | section (one sub-folder per sefer) |

The `templates/` folder has a ready-made blank for each.

## How the pieces connect

Every file has a block of details at the top, between two `---` lines:

- A **sefer** names its Chassidus: `chassidus: polonne` (the Chassidus file name, without `.md`).
  **Not sure of the Chassidus?** Leave it blank. The sefer shows under "Chassidus not yet identified" until it is filled in.
- A **section** names its sefer: `sefer: toldos-yaakov-yosef`, and its place: `order: 3`.
- A **section** says which part of the site it belongs to:
  - `section: Parsha` with `parsha: Noach` (two parshiyos: `parsha: [Vayakhel, Pekudei]`)
  - `section: Moed` with `moed: Pesach`
  - `section: Sippurim` for a story
  - `section: Hanhagos` for practices and conduct
  - `section: Introduction` or `Other` for anything else (it still appears in the sefer's contents)

Parsha names must be spelled as in `_data/parshiyos.yml`, and moadim as in `_data/moadim.yml`.

From that, the site builds by itself: the Chassidus pages, each sefer's contents and whole-book page, the 54 parsha pages, Moadim, Sippurim, Hanhagos and search.

## Adding a new Chassidus

1. Open `_chassidus/` → **Add file → Create new file**.
2. Name it simply: `belz.md`, `ruzhin.md`.
3. Copy `templates/chassidus.md`, fill it in, **Commit changes**.

Set `region:` to one of the regions in `_data/regions.yml` so it is grouped on the Chassidus page.

## Adding a sefer

1. Open `_seforim/` → **Add file → Create new file**, named e.g. `toldos-yaakov-yosef.md`.
2. Copy `templates/sefer.md`, fill it in and commit.
3. For a cover, upload the picture to `assets/images/covers/` and set `cover: /assets/images/covers/toldos-yaakov-yosef.jpg`.

## Adding the text

1. Open `_chapters/` → **Add file → Create new file**.
2. Type the sefer's folder, a slash, then the file name: `toldos-yaakov-yosef/01-bereishis.md`. GitHub makes the folder for you.
3. Copy `templates/section.md`, fill it in, paste the English text below the second `---`, and commit.

## Amazon links

In the sefer's file:

```
amazon:            ← paste the Amazon link here
price: "$24.99"
```

- With a link: **Buy on Amazon** on the sefer's page and the Print Editions page.
- Without one: **Coming soon to Amazon**.
- `in_print: false` hides the print box altogether.

## The form editor

Go to `/admin/` on the website and sign in with GitHub. You can add or edit a Chassidus, a sefer (including the Amazon link and cover) or a section with forms instead of text files.
