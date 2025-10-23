Black Friday Landing - Ready for GitHub Pages

Contents:
- index.html  (main page)

Notes:
- This index.html references two images hosted on GitHub via raw URLs:
  1) Heading banner: https://raw.githubusercontent.com/josefdup/3X4-Black-Friday-Title/main/Black%20Friday%20Banner%20-%201%20Line.png
  2) Background texture: https://github.com/josefdup/Black-Friday-VHS-Texture/blob/main/Black%20Friday%20VHS%20Texture.png?raw=true

If you want the images included locally:
1. Create a folder named 'images' next to index.html.
2. Download the two images and save them as:
   - images/banner.png
   - images/vhs-texture.png
3. Update index.html replacing the image URLs with:
   - images/banner.png
   - images/vhs-texture.png

Deploy instructions (GitHub Pages):
1. Create a new public repo.
2. Upload the contents of this folder. Ensure the file is named index.html.
3. In repo Settings → Pages, select branch 'main' and folder '/ (root)'. Save.
4. Wait a minute. Your site will be at https://<your-username>.github.io/<repo-name>/

That's it.
