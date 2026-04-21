# setup &mdash; 3 minutes

## step 1 &mdash; create the repo

Go to https://github.com/new and create a **public** repo named exactly `anvaymodi`. Leave it empty. Don't initialize with a README.

## step 2 &mdash; upload these files

### option a &mdash; drag and drop via github

1. Open https://github.com/anvaymodi/anvaymodi
2. Click "uploading an existing file"
3. Drag `README.md` + the `assets/` folder into the upload zone
4. Commit directly to main

### option b &mdash; git command line

```bash
git clone https://github.com/anvaymodi/anvaymodi.git
cd anvaymodi
# copy README.md and the assets/ folder into here
git add .
git commit -m "initial profile readme"
git push
```

## step 3 &mdash; replace placeholders

Open `README.md` and change three things near the bottom:

- `REPLACE_WITH_YOUR_EMAIL` &mdash; your email
- `REPLACE_WITH_YOUR_HANDLE` on the linkedin line &mdash; your linkedin username
- `REPLACE_WITH_YOUR_HANDLE` on the medium line &mdash; your medium handle, or delete the line if you don't have one yet

## step 4 &mdash; done

Visit https://github.com/anvaymodi. The time-aware header cycles through the day, the name types itself out, the snake plays on the right, and the clock pulls real IST time.

---

## what's in the readme

- **`assets/header-timeaware.svg`** &mdash; 24-hour sky cycle (dawn, noon, dusk, night, sun and moon)
- **live clock badge** &mdash; shields.io + worldtimeapi.org, refreshes every ~5 minutes
- **typing name** &mdash; cycles through `$ whoami` &rarr; `anvay modi` &rarr; `ai engineering @ iitgn`
- **`assets/snake-autoplay.svg`** &mdash; pure-SVG snake, loops every 12 seconds

## updating

The only section that needs regular editing is `~/now`. Update it every couple of weeks. That single habit signals more than any animation.

## if things don't show up

- **snake or header missing** &rarr; check paths are exactly `assets/snake-autoplay.svg` and `assets/header-timeaware.svg` (case matters)
- **clock shows `invalid`** &rarr; worldtimeapi.org briefly down, self-heals on refresh
- **stats cards empty** &rarr; expected while your account is new; they populate as you push commits
