# Portfolio site

A small static site with no build step. It works on GitHub Pages as it is.

## Files

- `index.html` is the page shell and the font links.
- `css/style.css` holds all styling.
- `js/main.js` holds all content and behaviour: the four projects, the archive, the About me page, the scroll-drawn line and the cursor label.
- `images/` is where your pictures go.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`.
2. Upload everything in this folder and keep the folder structure.
3. Open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute your site appears at `https://YOUR-USERNAME.github.io/portfolio/`.

## Edit your content

Everything is in `js/main.js`. Search for these:

- `Your Name` and `hello@yourname.com`. They also appear in `index.html`.
- `var P=[` is the four projects: title, year, type, descriptions, role, tools, the short hover labels (`c`) and the captions (`n`).
- `var X=[` is the extra, smaller entries that only appear in the Archive list.
- `function about()` is the About me page text.

## Last updated

The footer shows "Last updated …" using the GitHub API, which reads when you last pushed a change to the repository. On a `username.github.io/repository` address it finds the repository automatically. It's set to `cslee0213/portfolio` in `js/main.js`. If you rename the repository or use a custom domain, change it there:

    var GH='cslee0213/portfolio';

It makes one request per visit (remembered for the rest of the visit) and needs no key. If GitHub can't be reached, the note simply doesn't appear.

## Resume

The Resume button in the top bar opens `resume.pdf`. Put your resume in the main folder with exactly that name.

## Colours and cursor

The "Light / Dark" switch in the top bar starts from the visitor's system setting and remembers their choice in their browser.

The colours are set at the top of `css/style.css`: `--bg` (page), `--ink` (text and lines), `--mute` (captions), `--line` (hairlines) and `--acc` (saffron, for hover underlines, labels and the Resume button), with a second set for dark mode below them.

On computers with a mouse, the cursor becomes a soft saffron highlighter (stronger over links and buttons, fainter over images). It is turned off on touch screens and when the visitor has asked for reduced motion.

## Image popups

Clicking or tapping a project image opens it larger in a popup with its short label and full caption. Visitors can step to the previous or next image, swipe, or close it.

## Add your images

Put image files in `images/`, then list them in each project's `i:[]`, in order, up to four. The first is the large image at the top, and it is also the thumbnail on the home page. Give each image its pixel size so the frame takes its real shape and nothing is cropped:

    i:[{src:'images/uchicago-1.jpg',w:2400,h:1800},{src:'images/uchicago-2.jpg',w:1600,h:2000}],

Then write a short label for each in `c:[]` (shown when hovering) and a caption in `n:[]` (shown under the image and in the popup). Slots without an image keep their colour block.

- **Video:** use an `.mp4` the same way, with an optional still frame: `{src:'images/clip.mp4',w:720,h:1280,poster:'images/clip.jpg'}`. It plays silently on the page and with sound controls in the popup.
- **Home thumbnail crop:** the thumbnail is cropped to 4:3. Add `o:'center 20%'` to a project to choose which part shows.
- **Archive extras:** in `X`, a row with `g:[...]` (same image format, plus `c` and `n`) opens its images in the popup.
- **Size:** keep images under about 2600px on the long side and well under 1MB each, so pages load quickly.

## Preview on your computer

Run this in the folder and open http://localhost:8000

    python3 -m http.server 8000

## Notes

- Pages use `#` links such as `#archive` and `#pauses`, so no server settings are needed.
- Fonts (Newsreader, Schibsted Grotesk, IBM Plex Mono) load from Google Fonts, so the site needs an internet connection to look right.
- If a service can't be reached, the lists show what they can and skip the rest.

## Line speed

When a page opens, the line draws in at a steady pace (a little quicker on project pages). After that it follows your scrolling closely, so it never holds you back. To change the opening pace, edit `var SPD=9;` near the top of `js/main.js` (pixels per frame; about 60 frames a second). On the home page, the "Say hello" line waits until the main line has reached the edge of the screen, then carries on at the same speed.

## A project's own layout

By default each project uses the shared four-image layout. To size images yourself, add `ly` to a project: one `[left %, width %]` pair per image, top to bottom, for computers (`d`) and phones (`m`). Smoke Signals uses this so its cover stays smaller than the full card set:

    ly:{d:[[10,46],[6,88],[36,56],[12,46]],m:[[4,72],[4,92],[24,72],[4,72]]},

The spacing between images is worked out from each image's real shape.
