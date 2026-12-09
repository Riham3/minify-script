# Riham Blogs' JavaScript Minifier
**Try it out at:** [https://cigarettesprettysmokes.pages.dev/minify/script/](https://cigarettesprettysmokes.pages.dev/minify/script/)

## Overview
A browser-based JavaScript minifier built on Terser, the same engine behind many production build pipelines. It runs locally in your browser, Terser itself is bundled and runs client-side, so no source code is uploaded to a server and nothing is stored after you close the tab.

Paste JavaScript into the textarea or upload a JavaScript file, then click **Compress**. The minified result appears in the textarea and is automatically copied to your clipboard. The **Disable Mangle** option lets you keep readable variable and function names when you need to debug production code.


## Usage
Three steps: provide source, choose options, compress.

- Paste code directly into the **Source** textarea, or click **Upload** and pick a single valid JavaScript file.
- Select **Disable Mangle** if you want minified output with original identifiers preserved.
- Click **Compress**. A snackbar confirms success or explains what went wrong.


| Option | Result |
|--------|--------|
| Upload | Loads a local JavaScript file into the textarea |
| Compress | Runs Terser minification on the current source |
| Disable Mangle | Keeps variable and function names intact |


## Others
Once a file is uploaded, its contents replace whatever is in the textarea, so check before overwriting unsaved work.

Minification is lossless for valid JavaScript but can break code that relies on function name reflection, source maps, or dynamic eval. Terser's mangle step renames identifiers by default, which is why **Disable Mangle** exists. Test the output before deploying.

Submit bug reports or feature requests at Riham Blogs' [Submit Feedback](https://cigarettesprettysmokes.pages.dev/feedback/).

<img width="1242" height="1829" alt="IMG_5308" src="https://github.com/user-attachments/assets/9e310008-7ff5-4e6e-9ee4-9d3ae0f563e2" />

<img width="2208" height="1008" alt="IMG_5306" src="https://github.com/user-attachments/assets/ce8cd363-3059-4ef4-bb49-20e67cd718e4" />
