# GameZone GitHub Pages files

This package contains the 829 HTML game files found in the first ZIP, plus a searchable GameZone launcher and `games.json`.

## Publish with GitHub Pages

1. Create a new GitHub repository named `gamezone` (Public is simplest for GitHub Pages).
2. Install GitHub Desktop if you do not already have it.
3. In GitHub Desktop, choose **File → Add local repository** and select the extracted `GameZone-GitHub-Pages` folder. If prompted, create the repository there.
4. Commit all files, then **Publish repository**.
5. On GitHub, open the repository **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your catalog will be at `https://YOUR-USERNAME.github.io/gamezone/`.

The `games/` folder contains the HTML games. `games.json` is the catalog. The root `index.html` is a searchable launcher that opens each game in an iframe.

## Notes

- This archive had 829 HTML files and two DOCX files. The DOCX files were not included because they are not playable HTML games.
- Some game HTML files load assets or services from external hosts, so a game may still need internet access. Some pages may not work when embedded.
- Only publish games you have permission to host.
- GitHub Pages has size and bandwidth limits; this collection is large. If publishing fails, use Git from GitHub Desktop rather than uploading hundreds of files through the browser.
