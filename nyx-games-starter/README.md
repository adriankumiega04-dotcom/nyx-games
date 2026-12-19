# Nyx games

Every game in the `games` folder shows up in Nyx's Games tab by itself.

## Add a game
1. Click **Add file → Upload files**.
2. Drag in the game's folder. The folder needs an `index.html` file inside it.
   Give the folder a short name with no spaces, like `space-run`.
3. Click **Commit changes**.

After a few minutes it shows up in Nyx.

## Optional: name, category, colors and picture
Put a file called `info.json` in the game's folder:

```json
{ "name": "Space Run", "category": "Action", "color": ["#5b8cff", "#1d2f8f"], "thumb": "thumb.png" }
```

- `thumb` is a square picture inside the same folder (leave it out to show the first letter).
- Without `info.json` the name comes from the folder name and the category is "Other".

Only add games you're allowed to share: games you made, or ones whose creator or license allows it.
