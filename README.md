# Plato desktop

The Electron project lives in [desktopapp](desktopapp/README.md). The website is a Git submodule tracking oswinmenezes/PLATO main. Clone with `git clone --recurse-submodules https://github.com/Elvin-Machado/plato.git`.

## Development

Run `npm ci` and `npm run dev:windowed` inside desktopapp. Run the website separately following PLATO/README.md. Each project owns its dependencies.

## Pull website updates

With clean working trees, run these commands from the parent folder after the website download change merges.

```sh
git -C PLATO switch main
git -C PLATO pull --ff-only origin main
git add PLATO
git commit -m "Update website revision"
```

Before that merge, use `git -C PLATO switch feat/test-app-download` and `git -C PLATO pull --no-rebase origin main` on the feature checkout to retain the preview link. Push website changes from PLATO first. Stage only the resulting pointer in the parent. Desktop changes never require a website commit.

## Windows preview

Changes to desktopapp on the desktopapp branch build an unsigned Windows installer via GitHub Actions. Each successful release provides [Plato-Setup.exe](https://github.com/Elvin-Machado/plato/releases/latest/download/Plato-Setup.exe). The app uses local demo assessments. It does not exchange credentials, exams or results with the website.
