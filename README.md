# Bryan Abuloc — Portfolio

Personal portfolio site for Bryan Jerry C. Abuloc, educator and curriculum designer.

Static site: plain HTML, CSS, and JavaScript in a single `index.html`. No build step.

## Structure

```
index.html          the whole site
images/             headshot + project photos (web-optimised)
images-original/    full-resolution originals (gitignored)
files/resume.pdf    downloadable resume
```

## Editing

Open `index.html` in any text editor. Sections are marked with HTML comments and
`<section id="...">` tags matching the sidebar navigation.

Anything still marked with `class="todo-note"` is placeholder text that renders as a
dashed red box on the live page — search for `todo-note` and replace those paragraphs
with real copy before sharing the link widely.

## Images

Filenames are **lowercase** on purpose. GitHub Pages serves from Linux, which treats
`Headshot.jpg` and `headshot.jpg` as different files, so any new image must be added in
lowercase and referenced in lowercase.

Originals live in `images-original/`. The versions in `images/` are resized to a
1600px longest edge at JPEG quality ~82.

## Local preview

```bash
npx serve .
```

## Deployment

Pushed to the `main` branch; GitHub Pages serves it from the repository root.
