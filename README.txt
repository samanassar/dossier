S.H.I.E.L.D. ARCHIVES
=====================
A dark, cinematic intelligence-database website.
No frameworks and no JavaScript. Just two files you can edit in any text editor.


FILES
-----
index.html   The content: text, names, sections, image file names.
style.css    The look: colors, fonts, sizes, animations.
images/      Your pictures (you add these, see below).

Keep all three in the same folder.


HOW TO OPEN THE SITE
--------------------
Double-click index.html. It opens in your browser.
You need an internet connection the first time so the fonts load
(Barlow Condensed and Barlow from Google Fonts). Without internet the
site still works, with your computer's default fonts.


ADDING IMAGES
-------------
No images are included. Add your own, with the right to use them, in the
"images" folder using these file names:

  Hero background    hero.jpg

  Personnel          iron-man.jpg
                     captain-america.jpg
                     thor.jpg
                     black-widow.jpg
                     spider-man.jpg
                     doctor-strange.jpg

  Threat Index       thanos.jpg
                     loki.jpg
                     ultron.jpg
                     green-goblin.jpg

  Archives           infinity-stones.jpg
                     tesseract.jpg

To use a different file name, open index.html and change the name in the
card, for example:

  style="--img:url('images/iron-man.jpg')"
  becomes
  style="--img:url('images/tony.png')"

If an image is missing, the card shows a dark blue gradient instead, so
the page never looks broken.

Tips: portrait images (around 900 x 1200 px) work best for characters.
Wide images (around 1920 x 1080 px) work best for the hero and artifacts.
Keep each file under 500 KB so the page loads fast.


EDITING TEXT
------------
Open index.html. Each section starts with a comment like
<!-- ===== PERSONNEL ===== -->.

A character card looks like this. Change the words between the tags:

  <h3>Iron Man</h3>                      Character name
  <p class="real">Tony Stark</p>         Real name
  <p class="class">Engineer ...</p>      Classification
  <p class="desc">Genius inventor...</p> Short description (shown on hover)

Villains use the same structure, with a threat level instead of a real
name and description.


ADDING OR REMOVING A CARD
-------------------------
1. In index.html, find a whole <article class="card"> ... </article> block.
2. Copy it, paste it right after the last card, and edit the text and
   image name.
3. To remove a card, delete the whole block from <article> to </article>.

The grid rearranges itself automatically. The same works for entries in
"Operations & Events" (copy a <li>) and "Classified Files" (copy a <li>).

The small number on an empty card (01, 02, ...) is the data-no="01"
value. Change or delete it freely.


CHANGING THE LOOK
-----------------
Open style.css. The top block, :root, holds the main settings:

  --bg        Page background
  --navy      Card and panel color
  --blue      The electric-blue accent (try #5ad1ff for a lighter blue)
  --text      Main text color
  --muted     Softer text color
  --font-head Heading font
  --font-body Body font
  --page      Maximum content width
  --radius    Corner roundness (0px = sharp corners)
  --gap       Space between cards

To use a different Google Font: change the <link> in index.html, then
change --font-head or --font-body in style.css to match.

Card image shape: find ".photo" in style.css and change
aspect-ratio: 3 / 4;  (use 1 / 1 for square, 16 / 9 for wide).


NAVIGATION
----------
HOME, PERSONNEL and ARCHIVES scroll to the sections with the matching
id in index.html. If you rename a section id, update its link too.


NOTES
-----
- This is a fan-made concept. Marvel, S.H.I.E.L.D. and the character
  names belong to their respective owners. Do not publish it publicly
  with copyrighted images unless you have the rights.
- Descriptions are written from the film universe (MCU) and simplified.
- The site is responsive and works on phones and tablets.
- Animations turn off automatically for visitors who set "reduce motion"
  on their device.
