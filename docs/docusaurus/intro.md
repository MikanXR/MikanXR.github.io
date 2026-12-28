---
sidebar_position: 1
slug: /
title: Docusaurus
---

# Docusaurus

The documentation for the MikanXR Project is built on [Docusaurus](https://docusaurus.io/). Updating most of the documentation is as simple as editing markdown files in the docs folder.

## Folder Structure

Each application in the MikanXR Project has its own docs folder:

```text
MikanXR.github.io
├── docs/
│   ├── branding/         # MikanXR Branding information
│   ├── docusaurus/       # This folder
│   ├── mikanarstreamer/  # Companion iPhone App for recording and streaming
│   ├── mikanrelay/       # Relay server for MikanXR Remote Clients and VTuber collaboration
│   ├── mikanstudio/      # Custom MikanXR VTuber rendering app
│   ├── mikantap/         # Custom MikanXR texture streaming over internet app
│   ├── mikantrack/       # Custom MikanXR desktop multicamera tracking app
│   ├── mikanxr/          # Main MikanXR compositing app
│   ├── unity/            # Unity client plugin for MikanXR
│   ├── unreal/           # Unreal 5 client plugin for MikanXR
│   ├── vnyan/            # VNyan client plugin for MikanXR
│   └── warudo/           # Warudo client plugin for MikanXR
└── static
    └── img/              # Static image content
```

## Testing Locally

You can launch the docs website locally via the following console command:

```console
cd MikanXR.github.io
npm install
npm start
```

If there are no errors in the site configuration you should see the following:

```console
> mikanxr-site@0.0.0 start
> docusaurus start

[INFO] Starting the development server...
[SUCCESS] Docusaurus website is running at: http://localhost:3000/
```

### Edit and Preview

Once the local site is running you can open http://localhost:3000/ in the browser and watch your edits in realtime. Simply saving the markdown file should cause the browser window to re-render the page immediately.

### Validate Before Pushing

Before pushing a PR with documentation changes, please run the following command to make sure there are no broken links:

```console
cd MikanXR.github.io
npm run build
```

Please note that pushing to main deploys straight to the live site. A pull request runs the same build command without deploying, so it's safer for bigger changes.


## Page Basics

### Sample Page Markdown
Here is some markdown reference that may be useful for you when editing pages:

````markdown
---
title: "My Page Example"
sidebar_position: 3
---

# Page Title
Here is an introduction to the Page

## Topic 
Here is a main topic

### Sub Topic

See [Installing](../../getting-started/installing.md).

![Here is an image](/img/mikanxr/anchor-panel.png)

:::warning[Under development]
Text in a callout box. Also: note, tip, info, danger.
:::

Here is a file directory:
```text
root/
├── A/
│   └── SomeFileAA
├── B/
│   ├── BB/
│   │   └── SomeFileBB
│   └── SomeFileB
└── C/
```

````

### Sidebar

The navigation sidebar is built from the docs folders. The `sidebar_position` value in the header orders the pages and each folder's `_category_.json` sets its label and order.

### Images
Put images in the `static/img/` folder, and leave `static` out of the path.

### Links 
Link to other pages by relative path, and make sure to include the `.md` file suffix.

### Gotchas

* Don't edit `docs/mikanxr/reference/api/`. It is generated from the MikanXR source, and each release opens a pull request that replaces the whole folder. Change the comments in the source instead. The `reference/code/` folder is not part of that and is safe to edit.
* Escape \< and \{ in normal text. Pages are parsed as MDX, so List\<int\> or \{id\} outside backticks can break the build.
* Moving or renaming a page changes its URL. The build catches broken links within the site, but outside links and bookmarks will get a 404.
* Hidden products aren't built. You won't see edits to hidden apps in the preview until you remove their `hidden: true` flags.
* For unfinished pages, add `draft: true` to the block at the top of a page to keep it off the live site. It still shows in `npm start`, but links to it from published pages will fail the build.