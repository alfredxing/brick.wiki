### Simple & easy ways to contribute
- Suggest a font. [Open up an issue](https://github.com/alfredxing/brick/issues/new) for this!
- Give feedback on issues. Look for the [feedback label](https://github.com/alfredxing/brick/issues?labels=feedback&page=1&state=open).
- [Support this project](https://www.gittip.com/Alfred%20Xing/) by helping to cover the costs associated with it.

### More advanced ways to contribute
#### Adding fonts via pull request
Our quality standards are very high, and thus, please follow the instructions carefully.
These steps are difficult and take time; be prepared!

1. Make sure the font is open source and its license is eligible for Brick (the SIL license and Apache license are okay, for others, read the license carefully).
2. Make sure you have the original version of the font. These are usually downloaded from the author's website, GitHub, or the foundry's website. If the font exists only in Google Fonts, download the font sources from the [Google Code project](https://code.google.com/p/googlefontdirectory/). Don't download from Google Fonts frontend or FontSquirrel unless you're sure they're the only places the font is hosted.
3. **Using FontForge**, open the font and go to `File > Generate Fonts...` and save as "Web Open Font". **Do not alter the font in any way!**
    1. _Note_: Make sure you convert and upload all font styles and weights available in the family.
4. Using the `specimen.ai` file provided in `fonts/`, create a specimen image. Don't change the preview text. Showcase the different styles and weights of the font. Use the other images as guidelines.
    1. Export as a PNG with transparency enabled, and with a height of 150px.
    2. Optimize the PNG losslessly.
5. Add the font to the catalogue ([`_data/fonts.yaml`](https://github.com/alfredxing/brick/blob/gh-pages/_data/fonts.yaml)).  
This is a standard JSON object. Under each font we find key-value paris. The key is the font weight and style (`700i` for bold italic, etc.), and the value is the local name of the font (find this in FontForge, under `Element > Font Info > Name For Humans`).
7. Make sure you have the latest upstream version, then send a pull request!

##### Using a FontForge script to batch convert fonts
You can use a FontForge script to batch convert for step 3 above:

FontForge script (`script.pe`):
````bash
i=1
while ( i<$argc )
    Open($argv[i])
    Generate($argv[i]:r + ".woff")
    i = i+1
endloop
````

Usage: `fontforge -script script.pe *.otf` (replace `*.otf` with `*.ttf` if necessary)