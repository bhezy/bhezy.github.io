# Benjamin Hezrony, Ph.D. | Computational engineering portfolio

Open `index.html` in a browser after extracting the ZIP. For an HTTP preview, run `python3 -m http.server 8000` from this folder and open [localhost](http://localhost:8000/). The files in this folder are ready for GitHub Pages. No installation, build, external scripts or WebGL runtime are required.

## Publishing the revised site

1. Keep the original project, research exports and high-resolution artwork in private storage. Publish only the contents of this release, including `.nojekyll`, `.gitignore`, `index.html`, `assets/`, `robots.txt` and `sitemap.xml`. Keep the separate single-file preview outside the repository.
2. Start in an empty publishing folder. Copying the release over a previous checkout can leave old assets online. If you reuse an existing repository, review the full list of tracked files and remove superseded media and interactive HTML exports from the published version. The only HTML file in this release is the root page. The flow folder should contain exactly 58 WebP images.
3. Review past exposure separately. Updating the site leaves existing commits, branches, tags, forks and copies elsewhere intact. If previous exports were public, review [GitHub’s guidance on removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) before treating the originals as private. The included ignore rules reduce accidental future additions. They have no effect on already tracked files.
4. After deployment, test both prior flow export URLs directly. Confirm they no longer return any HTML snapshot. Check the site at desktop and phone widths and switch the two views at a rotated angle.

## What visitors receive

The flow comparison uses pre-rendered images. It distributes no 3D mesh, streamline coordinates, point arrays or simulation fields. The same camera sequence was used for both series. There are 64 rotation steps with seven tilt positions from −60° through +60°. Images load as needed. Visitors can drag to rotate, tap arrows, pinch or click and scroll to zoom, and shift-drag or pan with two fingers when zoomed. The keyboard controls are the arrows, plus, minus, 0 and Escape.

The public figures and videos are web copies with a small site address. The site suppresses common media save controls in supporting browsers. Any displayed pixels can still be copied, recorded or modified by a visitor. Multiple views can support an approximate reconstruction of the anatomy. If the shape itself is confidential, withhold every depiction of it, including other illustrations and any copies in documents.

The vertebral specimen is covered by default. The reveal button is a content notice. The revealed photo is still a public web image. To withhold it entirely, remove the revealed asset and the reveal control and publish only the covered version. The résumé and CV are intentionally public downloads.

## Maintaining the website

- Edit the text and links in `index.html`. This file also contains the stylesheet, print layout and interaction script to keep them synchronized.
- To swap the top figure, find `hero-visual hero-defense`. Change the image source, dimensions, alt text, caption and the nearby button’s data-image, data-caption and accessible label. The social card is a separate PNG in `assets/figures/`.
- Use only publication-ready copies in `assets/figures/` and `assets/clips/`. When replacing a video, update its poster, printed still and duration. The SEDS image is `seds-mentor.webp`. The mouse tibia simulation is `mouse-tibia.webp`. The two testing images use the same framing.
- Keep the WebP flow folder together. It includes two starting views and 28 sheets per series. Each sheet holds a four-by-four grid of 768-pixel frames. To update that comparison, render the new series privately before replacing the sheets. Keep the original numerical data outside the publication folder.
- Each project’s data-tags and each publication’s data-pubtype determine which filters include it. To check the print layout, select all projects and publications, clear the search, then use print preview with browser headers and footers off.
