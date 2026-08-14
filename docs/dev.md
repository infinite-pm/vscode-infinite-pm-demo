# How these assets are made

Rendered recordings of the [infinite.pm VS Code extension](https://github.com/infinite-pm/vscode-infinite-pm):
one video, one GIF and a page of stills per scenario. The showcase is
[`README.md`](../README.md); this page is about producing it.

**Everything here is generated. Nothing in this repository is edited by hand.**
It is produced by the harness in `vscode-infinite-pm-dev` and copied in wholesale:

```bash
cd ../vscode-infinite-pm-dev
make demo       # record every scenario
make publish    # copy video/, stills/, scenarios.md and provenance.json here
```

Edits made here are lost on the next publish. Fix the scene, not the asset.

## What is here

```
README.md             generated showcase: every scenario as a GIF, in order
README-mp4.md         the same list with MP4 players instead of GIFs
docs/dev.md           this page — hand-written, the only file here that is
provenance.json       exactly which builds produced these files
video/<scene>.mp4     1600x900 master
video/<scene>.gif     800px wide, 12fps — small enough for a README
stills/<scene>/       numbered PNGs, plus <scene>.md walking through them
```

**Both READMEs are generated** by `make publish` and overwritten on the next
one; only this page is edited by hand. The order the scenarios appear in comes
from each scene's `order` in the harness, so it is a property of the scene
rather than of whoever last touched the index.

The scenario pages are the useful part for reading: one frame per step, headed
by a sentence saying what that frame shows. A page is read top to bottom, so the
sequence carries the change — there is no "before and after" pair, because a
"before" is only ever the picture above it printed twice. A step that changes
nothing on screen (a save with nothing to render) keeps its heading and says so
instead of repeating the frame.

### GIF and MP4 on GitHub

The GIF README is the one that always works: GitHub renders an animated GIF from
a repository-relative path without complaint.

MP4 is fussier. A relative `<video src="video/x.mp4">` resolves against the blob
page and fetches HTML, so `README-mp4.md` is generated with absolute raw URLs
(`ASSETS_URL` in the harness Makefile). Whether the browser plays them inline
depends on the content type raw.githubusercontent serves, so every player has a
plain download link beside it. If inline playback matters more than a file in
the repository, drag the `.mp4` into a GitHub issue or release — the URL that
mints always plays — and paste that instead.

## Which build these came from

Recordings are only worth something if you know what produced them, so every
publish carries [`provenance.json`](../provenance.json), and both READMEs carry
the same facts in a table: the commit
of each repository that fed the render (extension, ipm-tools, the examples in
ipm-drawio, and the harness itself), the extension version and the sha256 of the
`.vsix`, the VS Code build, and which `ipm-rpc` ran — the one bundled in the
`.vsix`, or a local build.

A repository whose working tree had uncommitted changes at render time is
recorded as **dirty**, and said so in the table. An asset rendered from a dirty
tree cannot be reproduced from its commit alone; that is worth knowing when the
picture and the code later disagree.

## Linking to these files

Other repositories should link rather than copy, so there is one place to
regenerate. Raw URLs look like:

```
https://raw.githubusercontent.com/<owner>/<repo>/main/video/embed-on-save.gif
```

The extension README carries a couple of GIFs directly and links here for the
rest; keeping that in step is the job of a distribution tool in
`vscode-infinite-pm-dev`, in the shape of `ipm-drawio/cmd-dev/logo-dist` — a
list of what each site actually asks for, copied and reported on, never drawn
in the distributor itself.
