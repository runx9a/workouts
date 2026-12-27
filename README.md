# CR Workout Import (GitHub Pages)

Unguessable path: `cr-0d01bc4d26d8/` — do not rename or share publicly. Link it only from the CR attendance sheet / team email.

## Deploy
1. Create a public GitHub repo, e.g. `cr-workouts`.
2. Upload the contents of this folder (the `cr-0d01bc4d26d8` folder and this README) to the repo root.
3. Replace `runx9a` and `REPO` in `cr-0d01bc4d26d8/index.html` and `cr-0d01bc4d26d8/bookmarklet-code.txt` with your GitHub username and repo name. (Two places in index.html: the drag button and the copy box.)
4. Repo Settings > Pages > Deploy from branch: main, / (root).
5. Install page: https://runx9a.github.io/workouts/cr-0d01bc4d26d8/
   Workout JSON: https://runx9a.github.io/workouts/cr-0d01bc4d26d8/workout.json

## Weekly update
Replace `cr-0d01bc4d26d8/workout.json` with the new dated payload `{"date":"YYYY-MM-DD","workout":{...}}` and commit. Bookmarklets fetch it fresh each click; no reinstall.

## Notes
- Public repo, unguessable path, noindex. Workout data is not personal.
- No auth: bookmarklet fetch must work cross-origin with no credentials.
- Duplicate protection: dated name + calendar/list check + localStorage.
