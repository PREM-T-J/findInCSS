# How to Test CSS Navigator Before Publishing

## Step 1 — Install Prerequisites
Make sure you have:
- [Node.js](https://nodejs.org) (v16 or higher) — check with: `node -v`
- [VS Code](https://code.visualstudio.com)
- npm (comes with Node.js) — check with: `npm -v`

---

## Step 2 — Set Up the Project

Open terminal in the `css-navigator` folder and run:

```bash
npm install
npm run compile
```

This installs dependencies and compiles TypeScript to JavaScript in the `out/` folder.

---

## Step 3 — Run Extension in Dev Mode (Most Important!)

1. Open the `css-navigator` folder in VS Code:
   ```bash
   code .
   ```

2. Press **`F5`** — this opens a new VS Code window called **"Extension Development Host"**

3. In that new window, open or create any `.css` file

4. **Test Alt+S:**
   - Press `Alt+S`
   - A search popup should appear
   - Type a class/id name
   - Select a property
   - It should jump to that line and select the value

5. **Test Alt+A:**
   - Press `Alt+A`
   - Search for a selector
   - You should see existing + all CSS properties
   - Pick one — it should insert at the bottom of that selector

---

## Step 4 — Test with a Sample CSS File

Create a file called `test.css` and paste this:

```css
.header {
  background-color: blue;
  font-size: 24px;
  padding: 10px;
}

#nav {
  display: flex;
  justify-content: space-between;
  color: white;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}
```

### Checklist to verify:

- [ ] `Alt+S` opens selector search
- [ ] Typing `.header` finds the `.header` selector
- [ ] Selecting `background-color` jumps to that line and selects `blue`
- [ ] `Alt+S` shows 🎨 color swatch next to color values
- [ ] `Alt+A` opens selector search
- [ ] Selecting `.header` shows `background-color`, `font-size`, `padding` (existing) + all other CSS props
- [ ] Picking a new property (e.g. `border-radius`) inserts it with cursor ready
- [ ] Picking an existing property shows a warning
- [ ] Typing a non-existent selector in `Alt+A` offers to create it
- [ ] Recently searched selectors appear at top after first search
- [ ] Fuzzy search works: typing `bgcol` finds `background-color`

---

## Step 5 — Fix Issues

If `Alt+S` or `Alt+A` doesn't work:
- Check the **Debug Console** in the first VS Code window (View > Debug Console) for errors
- Make sure `npm run compile` ran without errors
- Check that your CSS file is saved with `.css` extension

---

## Step 6 — Package the Extension

Once testing passes, package it into a `.vsix` file:

```bash
npm install -g @vscode/vsce
vsce package
```

This creates: `css-navigator-1.0.0.vsix`

### Install locally to test the packaged version:
```bash
code --install-extension css-navigator-1.0.0.vsix
```

---

## Step 7 — Publish to VS Code Marketplace

1. Go to: https://marketplace.visualstudio.com/manage
2. Sign in with a Microsoft account
3. Click **"Create publisher"** — pick a publisher name (e.g. `yourname`)
4. Update `package.json` → `"publisher": "yourname"` to match

5. Get a Personal Access Token (PAT):
   - Go to: https://dev.azure.com
   - User Settings → Personal Access Tokens
   - New Token → Scopes: **Marketplace → Manage**
   - Copy the token

6. Login with vsce:
   ```bash
   vsce login yourname
   # paste your PAT when prompted
   ```

7. Publish:
   ```bash
   vsce publish
   ```

8. Your extension will be live at:
   `https://marketplace.visualstudio.com/items?itemName=yourname.css-navigator`

---

## Tips

- Add a 128x128 `icon.png` inside an `images/` folder for a nice marketplace icon
- Update `"publisher"` in `package.json` before publishing
- Increment the version in `package.json` for every update (`1.0.0` → `1.0.1`)
- To update a published extension: just run `vsce publish` again
