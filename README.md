# ClearVantage — clickable prototype

Twelve linked screens, self-contained. All images are embedded in the HTML, so there are no asset folders to keep in sync. The only external request is to Google Fonts.

Entry point is `index.html`, which sends you to `login.html`. Signing in lands on the activity feed, and the sidebar reaches every other screen from there.

## Publishing it on GitHub Pages

1. Create a repository on GitHub. Public is simplest — private repos need a paid plan for Pages.
2. Upload **the contents of this folder**, not the folder itself. `index.html` has to sit at the top level of the repository, next to `login.html`. If you drag the whole folder in, everything ends up one level down and the site root will 404.
3. Go to the repository's **Settings → Pages**.
4. Under "Build and deployment", set Source to **Deploy from a branch**, pick branch **main** and folder **/ (root)**, then Save.
5. Wait a minute or two. The URL appears at the top of that same Pages settings screen, in the form `https://<username>.github.io/<repository>/`.

Uploading files alone does not publish anything — step 4 is the one that turns the site on, and it's the step people usually miss.

## Notes

- `.nojekyll` is an empty file that tells GitHub to serve the HTML exactly as-is rather than running it through Jekyll. Keep it; it prevents a whole class of surprises later.
- Filenames are all lowercase. GitHub Pages is case-sensitive even though Windows and macOS are not, so a link to `Inventory.html` would 404 on the live site while working perfectly on your laptop.
- To check things before pushing, open `index.html` in a browser directly. Everything works from the filesystem too.
