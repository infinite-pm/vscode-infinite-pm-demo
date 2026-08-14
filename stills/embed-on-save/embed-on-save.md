# embed-on-save

Embed on save: the preview moves as you type, the file only on save

![embed-on-save](../../video/embed-on-save.gif)

[Full-resolution video](../../video/embed-on-save.mp4)

## 1. One Markdown file, its preview beside it, and an Explorer holding nothing else

![open-preview](01-open-preview.png)

## 2. Saving writes nothing: there is no ipmt block to render

![save-with-no-block](02-save-with-no-block.png)

## 3. The banner's own model, typed into a fenced ipmt block

![type-block](03-type-block.png)

## 4. The save renders the SVG and inserts the marker and image link below the fence

![save-renders-svg](04-save-renders-svg.png)

## 5. _ipm/answer/100.ipm.svg in the Explorer — the file the marker points at

![svg-in-explorer](05-svg-in-explorer.png)

## 6. That SVG opened below the source: fence, preview and file on disk, all on screen

![three-panes](06-three-panes.png)

## 7. 42 typed into the fence — the preview has it already, the file below does not

![type-42](07-type-42.png)

## 8. The save rewrites the SVG on disk, the marker hash changes with it, and the pane below shows the new diagram

![save-catches-up](08-save-catches-up.png)
