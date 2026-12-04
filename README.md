# ViCoL project page

Project page for *The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences* (Tuan Van Vo, Anamika J H and Ian Reid, Mohamed bin Zayed University of Artificial Intelligence).

The page is served with GitHub Pages at https://vovantuan1999a.github.io/vicol-project/.

## Update the links

Near the top of the script at the end of `index.html`, fill in `CONFIG`:

- `arxivId` turns on the arXiv button and adds the identifier to the BibTeX entry.
- `codeUrl` shows the Code button.
- `youtubeId` adds a YouTube link under the video.

Link previews on social media already use the full address of `static/og.jpg`. If the repository gets another name, change the address in `og:image`, `og:url` and `twitter:image` in the head.

## Contents

- `index.html`: the page, with its styles and script inline. It needs no build step and no external scripts.
- `static/videos/`: 16 short clips cut from the narrated video, including the animated method diagram `method.mp4`, and the full video `vicol_video.mp4`.
- `static/posters/`: a still frame for each video.
- `static/images/fig3_pipeline.png`: the method figure from the paper.
- `static/og.jpg`: the image for link previews.
