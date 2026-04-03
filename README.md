# Academic Project Page Deployment Guide

This project is a Vite + Vue academic project page template. The repository already contains a GitHub Actions workflow that builds the site from `main` and publishes the generated files to the `gh-pages` branch.

If you want to put this whole website into your own GitHub repository and make it accessible online, follow the steps below.

## 1. Prerequisites

- Git
- Node.js 18 or newer
- npm
- A GitHub repository you can push to

## 2. Run the site locally

Install dependencies and start the local dev server:

```bash
npm install
npm run dev
```

Build a production bundle locally:

```bash
npm run build
```

## 3. Push the project to your GitHub repository

If this folder has not been connected to your GitHub repository yet:

```bash
git init
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git add .
git commit -m "Initial project page"
git branch -M main
git push -u origin main
```

If the remote already exists, just commit and push:

```bash
git add .
git commit -m "Update project page"
git push
```

## 4. Update the Vite `base` path

Before deployment, check [vite.config.js](/home/eugene/my-academic-template/vite.config.js).

Right now it contains:

```js
base: '/academic-project-page-template-vue',
```

For GitHub Pages, this must match your repository name.

Example:

- Repository: `https://github.com/alice/my-project-page`
- Correct setting:

```js
base: '/my-project-page/',
```

If you are deploying to a user site repository such as `alice.github.io`, use:

```js
base: '/',
```

If this value is wrong, the page may load with broken CSS, missing images, or blank sections.

## 5. Existing deployment workflow

This repository already includes a workflow at [.github/workflows/ci.yml](/home/eugene/my-academic-template/.github/workflows/ci.yml).

Its behavior is:

- Trigger on every push to `main`
- Run `npm install`
- Run `npm run build`
- Publish the built `dist` folder to the `gh-pages` branch

So in most cases, you do not need to write a new deployment workflow.

## 6. Enable GitHub Pages in repository settings

After pushing the project to GitHub:

1. Open your repository on GitHub.
2. Go to `Settings`.
3. Open `Pages`.
4. In `Build and deployment`, choose `Deploy from a branch`.
5. Select branch `gh-pages`.
6. Select folder `/ (root)`.
7. Save.

After the workflow finishes, your website should be available at:

```text
https://<your-username>.github.io/<your-repo-name>/
```

If you are using a user site repository such as `<your-username>.github.io`, the URL will be:

```text
https://<your-username>.github.io/
```

## 7. Files you will most likely edit

- [src/components/sections/Title.vue](/home/eugene/my-academic-template/src/components/sections/Title.vue): title, authors, affiliations, paper/video buttons
- [src/components/sections/FrameworkFigure.vue](/home/eugene/my-academic-template/src/components/sections/FrameworkFigure.vue): framework image and framework description
- [src/components/sections/YouTubeVideo.vue](/home/eugene/my-academic-template/src/components/sections/YouTubeVideo.vue): embedded YouTube demo video
- [src/components/sections/GaussianSplats3D.vue](/home/eugene/my-academic-template/src/components/sections/GaussianSplats3D.vue): 3DGS scene switcher
- [src/components/sections/ImageSelector.vue](/home/eugene/my-academic-template/src/components/sections/ImageSelector.vue): result figures and captions
- [src/components/sections/BibTeX.vue](/home/eugene/my-academic-template/src/components/sections/BibTeX.vue): BibTeX block
- [src/components/Main.vue](/home/eugene/my-academic-template/src/components/Main.vue): section ordering
- [public](/home/eugene/my-academic-template/public): images, videos, 3DGS assets, and other static files

## 8. Common deployment problems

### 1. The website opens but assets are missing

Most likely cause: the `base` value in [vite.config.js](/home/eugene/my-academic-template/vite.config.js) does not match the GitHub repository name.

### 2. GitHub Actions ran, but the site is still not online

Check:

- The workflow succeeded in the `Actions` tab
- The `gh-pages` branch was created
- GitHub Pages is configured to serve from `gh-pages` and `/ (root)`

### 3. Images, videos, or 3DGS assets fail after deployment

Make sure the files are inside [public](/home/eugene/my-academic-template/public) and referenced with the correct path.

Examples:

- `/Framework.jpeg`
- `/video/video.mp4`
- `/image_selector/output/result1.jpeg`

### 4. The page works locally but not on GitHub Pages

This is usually one of:

- wrong `base` path
- missing static files in `public`
- a bad GitHub Pages branch setting

## 9. Recommended deployment flow

For future updates, use this workflow:

1. Edit your content locally.
2. Run `npm run dev` to preview.
3. Run `npm run build` before pushing if possible.
4. Commit and push to `main`.
5. Wait for GitHub Actions to publish to `gh-pages`.

## 10. Optional cleanup before publishing

Before your final public release, you may want to check:

- title and author information
- paper and video links
- BibTeX contents
- all images/videos in `public`
- repository-specific `base` path in `vite.config.js`

Once those are correct, the page is ready for GitHub Pages deployment.
