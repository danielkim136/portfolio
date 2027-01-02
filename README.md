# Personal site

The whole site is one file, [`index.html`](index.html), plus your images. There's no build step and nothing to install.

---

## Preview it while you edit

In Terminal:

```
cd ~/Portfolio
python3 dev.py
```

Open **http://localhost:3000**. Every time you save a file, the page refreshes by itself. To stop the server, press **Ctrl + C**.

`dev.py` only runs on your computer. It isn't part of the live website.

---

## Quick HTML cheat sheet

You only need these:

| You want | You write |
|---|---|
| A paragraph | `<p>Your text here.</p>` |
| A link | `<a href="https://example.com">link text</a>` |
| (Links to other websites open in a new tab automatically.) | |
| An email link | `<a href="mailto:you@email.com">email me</a>` |
| **Bold** text | `<strong>bold</strong>` |
| *Italic* text | `<em>italic</em>` |
| A small heading inside a pop-up | `<h4>Heading</h4>` |
| A bullet list | `<ul>` then one `<li>item</li>` per line, then `</ul>` |
| A numbered list | the same, with `<ol>` and `</ol>` |
| A line break | `<br>` |

Anything written between `<!--` and `-->` is a note. It doesn't show on the site.

---

## Images

1. Put the image in the `images/` folder. JPG, PNG, WebP and GIF all work.
2. Refer to it as `images/your-file-name.jpg`. Filenames are case-sensitive, so `Drone.JPG` and `drone.jpg` are different files.

**Tips**
- Project images show only at the top of the pop-up, cropped to 16:9. Any size works, because the image fills the box without stretching.
- Keep files under about 500 KB so the site stays fast. [squoosh.app](https://squoosh.app) shrinks images for free.
- The picture shown when someone shares your link is set by the `og:image` line at the top of `index.html`.

---

## Projects

Each project is one `<article>` block. Here's an example with notes on every part:

```html
<!-- id: short, lowercase, no spaces, unique. data-image: the pop-up's top image.
     data-caption: optional line under that image. -->
<article class="project" id="drone" data-image="images/drone.jpg" data-caption="First flight.">
  <div class="title-row">
    <h3><button data-open>Drone <span class="tag">(current)</span></button></h3>   <!-- the tag is optional -->
  </div>
  <div class="info">
    <p>One plain sentence about the project.</p>
    <button class="more" data-open aria-label="Read more about Drone">Read more <span>→</span></button>
    <span class="icons">                            <!-- keep the icons you want, delete the rest -->
      <a class="icon github"   href="https://github.com/danielkim136/drone" aria-label="Drone on GitHub"></a>
      <a class="icon x"        href="https://x.com/dvnyy/status/123"   aria-label="Drone on X"></a>
      <a class="icon linkedin" href="https://linkedin.com/..."         aria-label="Drone on LinkedIn"></a>
      <a class="icon link"     href="https://anything.com"             aria-label="Drone website"></a>
    </span>
  </div>
  <template>
    <!-- Everything in here appears in the pop-up. -->
    <p class="skills">MATLAB · DSP</p>              <!-- optional grey skills line -->
    <p>Write as much as you like.</p>
  </template>
</article>
```

### Writing style
- **Homepage:** one sentence saying what it is, under about 20 words. Leave numbers for the pop-up unless one is the point.
- **Pop-up:** what I did and why, the result next to its comparison, what it doesn't show, and what's next.
- Write short paragraphs in the first person, and explain a term the first time it appears.

### Add a project
Copy a whole `<article> … </article>` block, paste it where you want it to appear, then change the `id`, image, name, icons, description and pop-up content.

### Reorder projects
Cut a whole `<article> … </article>` block and paste it somewhere else. Projects appear in the order they're written in the file.

### Remove a project
Delete its whole `<article> … </article>` block.

### Show a project without a pop-up
Delete its `<template> … </template>` block. The "Read more" link disappears automatically.

### Icons
There are four icon types: `github`, `x`, `linkedin` and `link` (an arrow for any other website). To add or remove an icon, add or delete its `<a class="icon …">` line. Point each one at the specific repo or post, not just your profile.

### Share a link to one project
Add `#` and the project's id to the end of your site's address, for example `yoursite.com/#drone`. The page opens with that project's pop-up already showing.

---

## What you can put in a pop-up

Put any of these inside a project's `<template> … </template>`.

**Text and headings**
```html
<p>Built in 3 weeks with <strong>PyTorch</strong>.</p>
<h4>How it works</h4>
<p>More text, with a <a href="https://arxiv.org/abs/1234">link to the paper</a>.</p>
```

**Bullet list**
```html
<ul>
  <li>First point</li>
  <li>Second point</li>
</ul>
```

**Image** (fills the width of the pop-up)
```html
<img src="images/drone-wiring.jpg" alt="Wiring diagram of the flight controller">
```

**Image with a caption**
```html
<figure>
  <img src="images/drone-flight.jpg" alt="Drone hovering outdoors">
  <figcaption>First stable hover, March 2026</figcaption>
</figure>
```

**Video file** (save it in `images/`; keep it short and small)
```html
<video src="images/demo.mp4" controls muted playsinline></video>
```

**YouTube video:** on YouTube, click **Share → Embed** and copy the video ID from the link it shows.
```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID" allowfullscreen></iframe>
```

---

## Sections ("Projects", "Crypto", …)

A section is just a heading followed by `<article>` blocks:

```html
<h2>Hackathons</h2>

<article class="project" id="...">…</article>
<article class="project" id="...">…</article>
```

To add a new section, paste this anywhere between the other sections. To rename one, change the text inside `<h2>…</h2>`.

---

## Everything else

- **Intro text:** the `<p>` lines under `<h1>Daniel Kim</h1>`.
- **Social links under your name:** the `<nav class="socials">` block. Add, remove or reorder its `<a>` lines.
- **Google and link-preview text:** the `description` lines at the very top of the file.
- **Colours:** the `--bg`, `--text` and similar values near the top of the `<style>` block.

If something breaks, it's almost always a missing closing tag (for example a `<p>` without its `</p>`) or a missing quote mark in `href="…"`. If you open `index.html` in VS Code, it highlights tags that don't match.

---

## Publish your changes (push to GitHub)

The site is hosted free on **GitHub Pages** from the repo [danielkim136/portfolio](https://github.com/danielkim136/portfolio), at **https://dvnyy.com**. Pushing to GitHub is what updates the live site.

### Every time you want your changes live

Open Terminal and run:

```
cd ~/Portfolio
git add index.html images/new-photo.jpg
git commit -m "describe what you changed"
git push
```

- `git add` stages the files you name. List each one you changed, so private files in this folder stay off the public site.
- `git commit -m "…"` saves a snapshot with a short note. Use something like `"Add drone photo"` or `"Update NeuroChain bullets"`.
- `git push` uploads it. dvnyy.com updates **1–2 minutes** later.

If you still see the old version, your browser is showing a saved copy (GitHub tells browsers to keep it for up to 10 minutes). Press **Cmd + Shift + R** to force a fresh copy.

### Handy checks

| Command | What it tells you |
|---|---|
| `git status` | What's changed since your last commit (red = not staged, green = staged) |
| `git log --oneline -5` | Your last 5 commits |
| `git diff` | Exactly which lines you changed |

### If something goes wrong

- **`git push` is rejected with "fetch first" or "non-fast-forward".** GitHub has a change your Mac doesn't (for example, you edited a file on github.com). Run `git pull`, then `git push` again.
- **"nothing to commit".** You haven't saved any changes in your editor yet, or they're already pushed.
- **The live site didn't change.** Check the progress on GitHub under the repo's **Actions** tab, or **Settings → Pages**.

### Before you push images

- **Photos straight from your phone are huge** (5–20 MB). Shrink them first so the page loads fast. In Terminal:
  ```
  sips -s format jpeg -s formatOptions 82 -Z 1600 images/BIG.png --out images/small.jpg
  ```
  That makes a 1600px-wide JPG, usually 200–400 KB. You can also use [squoosh.app](https://squoosh.app).
- **HEIC files (iPhone photos) don't show in most browsers.** Convert them with the same command, using the `.heic` file as the input.
- **Avoid spaces in filenames.** Use `drone-photo.jpg`, not `drone photo.jpg`.
- `.gitignore` keeps `.heic` files and other full-size originals out of GitHub, so you can leave them in the folder.

### Domain settings (already done, for reference)

- **Porkbun DNS:** four A records for `dvnyy.com` pointing to `185.199.108.153`, `.109.153`, `.110.153` and `.111.153`, plus a CNAME record for `www` pointing to `danielkim136.github.io`.
- **The `CNAME` file in this folder** tells GitHub to serve the site at dvnyy.com. Don't delete it.
- **GitHub → repo → Settings → Pages:** the custom domain is `dvnyy.com`, and **Enforce HTTPS** is on.
