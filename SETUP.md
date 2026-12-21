# Akash's GitHub profile kit — installation & customization

This is a drop-in refresh for your existing **Akash-Dhanwate/Akash-Dhanwate** profile repository. The new visual assets are original, static vector illustrations designed in the portfolio's cobalt / acid lime / yellow visual language. They are not screenshots or measured project results.

## Quick install (GitHub website)

1. Open https://github.com/Akash-Dhanwate/Akash-Dhanwate and make sure this is your existing public profile repository.
2. Download and extract this ZIP. Back up your current README if desired.
3. Upload the entire `profile-assets/` folder to the root of that repository. Preserve its nested `links/` and `projects/` folders.
4. Replace only the contents of the repository's root `README.md` with the kit's `README.md`. Commit your changes to the default branch (or open a pull request if preferred).
5. **Keep your existing `output/`, `assets/`, and `.github/` folders.** The README preserves your existing contribution snake and snapshot references. Do not delete the workflow that generates them.
6. Open https://github.com/Akash-Dhanwate and check the image layout and links on desktop and mobile.

Do not upload this setup guide or the ZIP itself unless you want them in the public repository.

## Quick install (Terminal on macOS)

Extract the kit and open Terminal. Set KIT below to the absolute path to the extracted folder; replace PROFILE with the path to your local clone. Run these steps only in the intended repository.

```sh
KIT="$HOME/Downloads/akash-github-profile"
PROFILE="$HOME/path/to/Akash-Dhanwate"

cd "$PROFILE"
git status --short
git remote -v

# Continue after checking the correct clone and any uncommitted changes.
cp README.md /tmp/akash-profile-README-backup.md
cp "$KIT/README.md" ./README.md
mkdir -p profile-assets
cp -R "$KIT/profile-assets/." ./profile-assets/

git add README.md profile-assets
git diff --cached --stat
git commit -m "Refresh profile with lightweight Signal Lab visual identity"
git push
```

If you do not yet have a local clone, first run:
```sh
git clone https://github.com/Akash-Dhanwate/Akash-Dhanwate.git
```
Then set PROFILE to the cloned folder's path. Git may require your existing authentication setup.

## What to verify before publishing

- **Portfolio:** the kit uses the previously shared Signal Lab address, `https://akash-signal-lab.akash-0680.chatgpt.site/`. Replace both instances in README if your custom domain or production website has changed.
- **Email:** the supplied original README's email is used; confirm it is the address you want recruiters to see publicly.
- **Hyner:** change its repository-index link to the actual public source code or release URL. No direct URL was supplied, so one has not been guessed. Keep private or proprietary code private.
- **NVIDIA 6G:** the README states selected participant, based on your reported selection. Update the wording only if your official status changes.
- **Other project links:** carried over from your supplied README; verify the URLs and availability.
- **Contribution snake:** verify the following files exist in the original repo. They are not generated or bundled in this kit:

```text
output/github-snake.svg
output/github-snake-static.svg
output/github-snake-dark.svg
output/github-snake-dark-static.svg
output/snapshot.json
```

If one or more is missing, remove the entire contribution `<picture>...</picture>` block and the Snapshot provenance link until the original workflow regenerates the files. Keep the GitHub activity link. No image will be needed for that section.

## Add a résumé safely

1. Export your current résumé as PDF and remove sensitive personal data you do not wish to publish.
2. Add it as `profile-assets/resume.pdf` (exact case).
3. Remove the OPTIONAL RÉSUMÉ comment block near the top of README and insert:

```html
<p align="center"><a href="./profile-assets/resume.pdf"><b>View résumé ↗</b></a></p>
```

The résumé is intentionally not included and no broken résumé link is enabled by default.

## Add a project

Copy this Markdown block and update the bracketed values. Use a project-specific graphic if desired; keep screenshots optimized and avoid claiming unverified metrics.

```markdown
### [Project name] — [Short purpose]

<img src="./profile-assets/projects/[your-image].svg" alt="[Useful image description]" width="100%">

[What problem does it solve? What did you implement?]

`Technology` · `Technology`

[Source code ↗](https://github.com/Akash-Dhanwate/YOUR-REPO)
```

## Visual system

| Role | Color |
| --- | --- |
| Charcoal background | #111519 |
| Acid lime | #D6FF3F |
| Cobalt | #3157FF |
| Golden yellow | #FFD447 |
| Warm white | #F4F1E7 |
| Muted text | #9BA9AA |

All graphics have explicit viewBox sizes, are self-contained, contain no remote fonts, scripts, or embedded raster data, and work as static images even with reduced motion. Font rendering can vary slightly across browsers. The desktop hero remains usable if GitHub ignores the optional mobile media source. GitHub's own rendering controls its page layout; this kit does not change the left-side account panel or GitHub's UI.

You can edit SVG files directly in VS Code. For example, replace color hex values in `profile-assets/hero.svg` and `hero-mobile.svg`. Change the visible text in the corresponding SVG `<text>` nodes, and update the matching alt text in README. If adding your existing anime character art, export a small WebP (ideally under 100 KB) and place it below the hero rather than embedding Base64 data into SVG. Be mindful of any artwork rights.

No build, npm, Python, API key, paid service, or new workflow is needed. The existing snake animation is the only animated component; its size is outside the new kit's asset budget.
