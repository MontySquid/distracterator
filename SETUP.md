# Distracterator 9700: home-screen app setup

These files turn the Distracterator into an app that sits on the iPhone and iPad home screen, opens full screen and works completely offline, including on a long-haul flight.

## What's in the folder

- `index.html`: the app itself
- `manifest.json`: the app's name, colours and icon
- `sw.js`: the offline helper (it saves a copy of the app on the device)
- `icon-180.png`, `icon-192.png`, `icon-512.png`: the home-screen icon

## Step 1: put the files on a website (one time, free)

The files need to live on a secure (https) web address. Either option below is free.

### Option A: Netlify (simplest)
1. Go to app.netlify.com and sign up for a free account.
2. Choose **Add new site → Deploy manually**.
3. Drag the whole unzipped folder onto the page.
4. Netlify gives you an address such as `something-random.netlify.app`. You can rename it in **Site configuration → Change site name**, for example `distracterator.netlify.app`.

### Option B: GitHub Pages
1. Create a free GitHub account and a new **public** repository, for example `distracterator`.
2. Choose **Add file → Upload files** and upload everything in this folder.
3. Go to **Settings → Pages**, set the source to the `main` branch and save.
4. After a minute or two the app is live at `https://YOUR-NAME.github.io/distracterator/`.

## Step 2: add it to the iPhone and iPad (on each device)

1. Open the address in **Safari** while connected to wifi.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open it once from the new home-screen icon while still online. That saves the offline copy.
4. To check it, switch on Airplane Mode and open the app. It should load as normal.

## Updating it later

1. Replace `index.html` on the website with the new version.
2. Open `sw.js` and change `d9700-v1` to `d9700-v2` (then v3 and so on next time), and upload that too.
3. Next time the app is opened with wifi, it picks up the new version. Opening it twice makes sure.

## Good to know

- Points, puzzles in progress, photos, contacts and streaks are saved on each device separately. Nothing is uploaded anywhere.
- Progress from the Claude link doesn't carry over, because the app lives at a different address.
- Calm sounds play through the phone speaker or headphones. If nothing plays, check the volume and that the phone isn't on silent.
