# Kevin's Apps

A launcher for my browser games and tools, live at https://kevinvw2000-github.github.io/

The menu builds itself from my GitHub repos every time it opens. Nothing here needs editing when I add an app.

## Adding an app to the menu

A repo shows up when all three are true:

1. It's **public**.
2. **GitHub Pages is on** (Settings → Pages).
3. It has the topic **`kevin-app`** (the gear next to "About" on the repo page).

The menu card uses:

- the repo **description** as the subtitle
- `icon.png` from the app's own folder, if it has one (square, about 256×256); otherwise a coloured tile with the app's initials
- the repo's **Website** field as the link, if set; otherwise `https://kevinvw2000-github.github.io/<repo>/`

Apps are sorted by most recently updated.

## Notes

- The list is saved on the device, so the menu still opens if GitHub's API is slow or its hourly limit (60 requests per network) is hit.
- On iPhone, open the menu in Safari and use Share → Add to Home Screen to get a full-screen launcher.
- To change the topic name or GitHub user, edit `TOPIC` and `USER` at the top of the script in `index.html`.
