# OmniSeg project page

Static page for *Local Attention Learns From Registration For In-Context Medical Image Segmentation*.
No build step: `index.html`, `css/style.css` and the figures in `assets/`.

Preview locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

To update the page, search `index.html` for the `LINKS` and `CITATION` comments.

## Deployment (GitHub Pages)

This is a GitHub Pages *project site*, served at `https://<owner>.github.io/<repo>/`.

1. Push the `main` branch to the GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

Every later push to `main` updates the site. All links are relative, so the repository name does not matter.
The `.nojekyll` file tells GitHub to serve the files as they are, without a Jekyll build.
