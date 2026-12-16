Programming Fonts
================

Test drive programming fonts [online in your browser](https://www.programmingfonts.org/). The interactive counter part of the [Tumblr Blog](https://programmingfonts.tumblr.com).

ProgrammingFonts.org makes it easier to find monospaced fonts. All fonts in one place, with proper credits towards the creators. It's not a download portal, no tracking, monetization or business plan: it's strictly by nerds and designers for nerds and designers.

## Buy me a coffee

This website is powered by coffee. No ads, no monetization, no business model. We do have some costs for the domain name however.
Please feel free to make a little donation via to keep this labour of love running. It's much appreciated!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/G2G21VT3Z6)

## Project layout / contributing

- All information about the fonts is stored in [fonts.json](https://github.com/braver/programmingfonts/blob/gh-pages/fonts.json).
  - Which adheres to [a schema](https://github.com/braver/programmingfonts/blob/gh-pages/fonts-schema.json).
- Font files are stored in [fonts/resources](https://github.com/braver/programmingfonts/tree/gh-pages/fonts/resources).
  - We store only 4 variants (if available), in `.woff2` format: regular, italic, bold, bold+italic.
  - If you don't have a `.woff2` you can use `tools/convert.py` to create them off the ttf/otf file.
- All font files (and directories) are normalized to lowercase, without `-mono` unless it's really part of the name.
- Each font lives in a directory named after its alias, and the variant files within follow a consistent naming scheme based on that alias:
  - regular: no suffix, e.g. `iosevka/iosevka.woff2`
  - italic: `-italic`, e.g. `iosevka/iosevka-italic.woff2`
  - bold: `-bold`, e.g. `iosevka/iosevka-bold.woff2`
  - bold+italic: `-bold-italic`, e.g. `iosevka/iosevka-bold-italic.woff2`
- Alongside the variants, each font directory should also include the font's license file (e.g. `iosevka/license.md`, `agave/LICENSE`, `audio-link/OFL.txt`), exactly as shipped by the creator.
  - The license needs to allow serving in a website, or an agreement with the font creators needs to be made.

### Development

- Running `make` installs dependencies, lints, validates `fonts.json`, and builds the stylesheet.
- Run `make serve` to preview the site locally (`python3 -m http.server`).
- Run `make list` to print an updated list of all the fonts, be sure to update this README with your addition.
- Run `python3 tools/info.py --name yourfont` to add glyph, character and language counts.

## Limitations of this project

There are sometimes near infinite variations of certain fonts. Take for instance the variable weights and all the options of a configurable font like [Commit Mono](https://commitmono.com). Certain fonts also come with dozens of (OpenType) variations to change shapes of characters, zero styles, ligatures, etc. We hint at these possibilities in programmingfonts.org, but for details you really need to explore the websites of these fonts, and tools like [FontDrop](https://fontdrop.info).

Therefore:

- We only include the basic 4 styles of any font to ensure correct rendering in the preview, but don't let you explore all the weights and variations.
- Open type alternatives for zero style, and others (for instance all the different variations possible with [Input Mono](https://input.djr.com)) are not exposed.
- Programming ligatures (e.g. `=>`) are switched on, but if you don't like them most editors will allow you to switch them off.
- We display number of languages supported per script, as reported by [Hyperglot](https://hyperglot.rosettatype.com/). Not all the hundreds of languages individually. This also means that if a font supports Katakana, but not also Hiragana and Kanji, its support for Katakana is not mentioned since there are not enough characters in the font to cover a complete language. 

## Notable omissions

A complete list of fonts in this project is all the way at the bottom of this README. However, some fonts are not included in the project:

### Commercially licensed fonts

We've been able to license some commercial fonts for programmingfonts.org, but there are simply too many out there... including:

- Aeonik Mono: https://cotypefoundry.com/our-fonts/aeonik-mono/
- Akkurat Mono: https://lineto.com/typefaces/akkurat-mono
- Andale: https://learn.microsoft.com/en-us/typography/font-list/andale-mono
- Aperçu: https://www.colophon-foundry.org/typefaces/apercu
- Berkeley Mono: https://berkeleygraphics.com/typefaces/berkeley-mono/
- Consolas: https://learn.microsoft.com/en-us/typography/font-list/consolas
- Courier (New): https://learn.microsoft.com/en-us/typography/font-list/courier-new
- Dank Mono: https://philpl.gumroad.com/l/dank-mono
- Everson Mono: https://www.evertype.com/emono/licence.html
- GT America Mono: http://www.gt-america.com
- GT Pressura Mono: https://gt-pressura.com
- Letter Gothic: https://fonts.adobe.com/fonts/letter-gothic
- Lucida Console: https://learn.microsoft.com/en-us/typography/font-list/lucida-console
- Maison Mono: https://www.myfonts.com/products/maison-mono-pack-package-944927
- Menlo: https://en.wikipedia.org/wiki/Menlo_(typeface)
- Monaco: https://en.wikipedia.org/wiki/Monaco_(typeface)
- Native: https://fortfoundry.com/fonts/native
- Operator: https://www.typography.com/fonts/operator/overview
- Pitch: https://klim.co.nz/retail-fonts/pitch/
- PragmataPro: https://fsd.it/shop/fonts/pragmatapro/
- Presite Elite: https://www.myfonts.com/collections/prestige-elite-font-urw
- San Francisco Mono: https://developer.apple.com/fonts/
- Triplicate: https://practicaltypography.com/triplicate.html
- Wumpus Mono: https://vaughantype.com/wumpus-mono-pro/

### Curious "Free" Fonts

To date we've been unable to find a reliable source of information or downloads for these fonts, although we know they're out there:

- Cruft
- Espresso Mono (from the [Espresso editor](https://espressoapp.com) - [forked here](https://github.com/properly-strawberry/espresso-mono))
- Selectric
- Topaz-8
- TI92PLUS
- Natural Mono

### Bitmap FON files

Some bitmap fonts are only available in (Windows) FON files. Sometimes conversions to TTF are available, but they don't always work. Sadly we can't include these on the website:

- Dina: https://www.dcmembers.com/jibsen/download/61/
- Glean: https://github.com/benwr/glean
- Neep: https://github.com/nikolas/jmk-x11-fonts
- Tamsyn: http://www.fial.com/~scott/tamsyn-font/
- Terminus: https://sourceforge.net/projects/terminus-font/ (TTF/OTF conversions are included, but not quite the same)
- Triskweline: http://www.netalive.org/tinkering/triskweline/
- UW ttyp0: https://people.mpi-inf.mpg.de/~uwe/misc/uw-ttyp0/
- Zevv-peep: https://github.com/netyaroze/zevv-peep

### Old school

For "the world's biggest collection of classic text mode fonts, system fonts and BIOS fonts from DOS-era IBM PCs and compatibles", please have a look here: https://int10h.org/oldschool-pc-fonts/.

The PICO-8 project combines and tweaks several fonts for PICO-8 programming: https://github.com/juanitogan/p8-programming-fonts

### Conversions and re-creations

We won't add conversions of existing proportional fonts (see [full explanation](https://github.com/braver/programmingfonts/issues/246#issuecomment-7245449786)), i.e. "monospacification" . They are however at times very well done and interesting. Some examples:

- Garamonto Code: https://rizese.github.io/garamonto-code/ ([original](https://fonts.google.com/specimen/EB+Garamond))
- Luciole Mono: https://scriptor-pro.github.io/luciole-mono/ ([original](https://luciole-vision.com))

Similarly, we won't add open source (typically Iosevka-based) fonts that are meant to very closely re-create commercially available fonts (see [full explanation](https://github.com/braver/programmingfonts/pull/239#issuecomment-6424919864)). Examples:

- Hari Mono: https://zorinto.com/hari-mono/ ([Berkeley Mono](https://usgraphics.com/products/berkeley-mono))
- Ioskeley Mono: https://ahatem.github.io/IoskeleyMono/ (also [Berkeley Mono](https://usgraphics.com/products/berkeley-mono))

## All the fonts

- [Adwaita Mono](https://gitlab.gnome.org/GNOME/adwaita-fonts) _SIL OFL_ ([view](https://www.programmingfonts.org/#adwaita-mono))
- [Agave](https://github.com/agarick/agave) _MIT_ ([view](https://www.programmingfonts.org/#agave))
- [Anka/Coder](https://github.com/loafer-mka/anka-coder-fonts) _SIL OFL_ ([view](https://www.programmingfonts.org/#anka-coder))
- [Annotation Mono](https://qwerasd205.github.io/AnnotationMono/) _SIL OFL_ ([view](https://www.programmingfonts.org/#annotation-mono))
- [Anonymous Pro](http://www.marksimonson.com/fonts/view/anonymous-pro) _SIL OFL_ ([view](https://www.programmingfonts.org/#anonymous-pro))
- [APL2741](http://apl385.com/fonts/index.htm) _public domain_ ([view](https://www.programmingfonts.org/#apl2741))
- [APL385](http://apl385.com/fonts/index.htm) _public domain_ ([view](https://www.programmingfonts.org/#apl385))
- [Aporetic Sans Mono](https://github.com/protesilaos/aporetic) _SIL OFL_ ([view](https://www.programmingfonts.org/#aporetic-sans))
- [Aporetic Serif Mono](https://github.com/protesilaos/aporetic) _SIL OFL_ ([view](https://www.programmingfonts.org/#aporetic-serif))
- [Arboryx Mono](https://github.com/wmarklloyd/arboryx) _SIL OFL_ ([view](https://www.programmingfonts.org/#arboryx-mono))
- [Atkinson Hyperlegible Mono](https://www.brailleinstitute.org/freefont/) _SIL OFL_ ([view](https://www.programmingfonts.org/#atkinson-hyperlegible))
- [AudioLink Mono](https://audiolink.dev) _SIL OFL_ ([view](https://www.programmingfonts.org/#audio-link))
- [Aurulent Sans Mono](https://www.fontsquirrel.com/fonts/Aurulent-Sans-Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#aurulent))
- [Average Mono](http://openfontlibrary.org/en/font/average-mono) _GNU GPL_ ([view](https://www.programmingfonts.org/#average))
- [Azeret Mono](https://github.com/displaay/Azeret) _SIL OFL_ ([view](https://www.programmingfonts.org/#azeret))
- [B612 Mono](https://github.com/polarsys/b612) _SIL OFL_ ([view](https://www.programmingfonts.org/#b612-mono))
- [Bedstead](https://bjh21.me.uk/bedstead/) _public domain_ ([view](https://www.programmingfonts.org/#bedstead))
- [Best Choice](https://www.monospacedfonts.com/) _commercial_ ([view](https://www.programmingfonts.org/#best-choice))
- [BigBlue Terminal](https://int10h.org/blog/2015/12/bigblue-terminal-oldschool-fixed-width-font/) _CC BY-SA 4.0_ ([view](https://www.programmingfonts.org/#bigblue-terminal))
- [Binchotan Sharp](https://rvklein.me/proj/binchotan/) _SIL OFL_ ([view](https://www.programmingfonts.org/#binchotan-sharp))
- [Bitstream Vera Sans Mono](http://www.fontsquirrel.com/fonts/Bitstream-Vera-Sans-Mono) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#bitstream-vera))
- [Borg Sans Mono](https://github.com/marnen/borg-sans-mono) _Apache_ ([view](https://www.programmingfonts.org/#borg-sans-mono))
- [BPmono](http://www.fontsquirrel.com/fonts/BPmono) _CC BY-ND 3.0_ ([view](https://www.programmingfonts.org/#bpmono))
- [Brass Mono](https://github.com/fonsecapeter/brass_mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#brass-mono))
- [Bront DejaVu Sans Mono](https://github.com/chrismwendt/bront) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#bront-dejavu))
- [Bront Ubuntu Mono](https://github.com/chrismwendt/bront) _none_ ([view](https://www.programmingfonts.org/#bront-ubuntu))
- [Calling Code](https://www.monospacedfonts.com/) _commercial_ ([view](https://www.programmingfonts.org/#calling-code))
- [CamingoCode](http://www.janfromm.de/typefaces/camingomono/camingocode) _CC BY-ND 3.0_ ([view](https://www.programmingfonts.org/#camingocode))
- [Cartograph](https://connary.com/cartograph.html) _commercial_ ([view](https://www.programmingfonts.org/#cartograph))
- [Cascadia Code](https://github.com/microsoft/cascadia-code) _SIL OFL_ ([view](https://www.programmingfonts.org/#cascadia-code))
- [Casclairedia Code](https://github.com/ClaireCJS/clairecjs_bat/tree/main/BAT-and-UTIL-files-1/Casclairedia_Code) _SIL OFL_ ([view](https://www.programmingfonts.org/#casclairedia-code))
- [Chivo Mono](https://www.omnibus-type.com/fonts/chivo/) _SIL OFL_ ([view](https://www.programmingfonts.org/#chivo))
- [Cilantro Code Mono](https://github.com/DraftingDreamer/FontCilantroCode) _SIL OFL_ ([view](https://www.programmingfonts.org/#cilantro-code-mono))
- [Computer Modern Unicode Typewriter](https://cm-unicode.sourceforge.io) _SIL OFL_ ([view](https://www.programmingfonts.org/#cm-unicode))
- [Code New Roman](https://fontlibrary.org/en/font/code-new-roman) _SIL OFL_ ([view](https://www.programmingfonts.org/#code-new-roman))
- [Code Saver](https://www.monospacedfonts.com/) _commercial_ ([view](https://www.programmingfonts.org/#code-saver))
- [Comic Mono](https://dtinth.github.io/comic-mono-font/) _MIT_ ([view](https://www.programmingfonts.org/#comic-mono))
- [Comic Shanns](https://github.com/shannpersand/comic-shanns) _MIT_ ([view](https://www.programmingfonts.org/#comic-shanns))
- [Commit Mono](https://commitmono.com) _SIL OFL_ ([view](https://www.programmingfonts.org/#commit-mono))
- [Consola Mono](http://openfontlibrary.org/en/font/consolamono) _SIL OFL_ ([view](https://www.programmingfonts.org/#consolamono))
- [IBM Courier](https://github.com/dse/font-og-courier) _permissive_ ([view](https://www.programmingfonts.org/#courier-ibm))
- [IBM Courier (dot)](https://github.com/dse/font-og-courier) _permissive_ ([view](https://www.programmingfonts.org/#courier-ibm-dotted))
- [IBM Courier (slash)](https://github.com/dse/font-og-courier) _permissive_ ([view](https://www.programmingfonts.org/#courier-ibm-slashed))
- [Courier Prime](https://quoteunquoteapps.com/courierprime) _SIL OFL_ ([view](https://www.programmingfonts.org/#courier-prime))
- [Courier Prime Code](https://quoteunquoteapps.com/courierprime) _SIL OFL_ ([view](https://www.programmingfonts.org/#courier-prime-code))
- [Courier Prime Sans](https://quoteunquoteapps.com/courierprime) _SIL OFL_ ([view](https://www.programmingfonts.org/#courier-prime-sans))
- [Cousine](http://www.fontsquirrel.com/fonts/cousine) _Apache_ ([view](https://www.programmingfonts.org/#cousine))
- [Cozette](https://github.com/slavfox/Cozette) _MIT_ ([view](https://www.programmingfonts.org/#cozette))
- [Cutive Mono](https://fonts.google.com/specimen/Cutive+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#cutive))
- [D2Coding](https://github.com/naver/d2codingfont) _SIL OFL_ ([view](https://www.programmingfonts.org/#d2coding))
- [DaddyTimeMono](https://github.com/BourgeoisBear/DaddyTimeMono) _SIL OFL_ ([view](https://www.programmingfonts.org/#daddytimemono))
- [Debugger](https://www.monospacedfonts.com/) _commercial_ ([view](https://www.programmingfonts.org/#debugger))
- [DejaVu Mono](https://dejavu-fonts.github.io) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#dejavu))
- [DejaVu Markup](https://bdtechconcepts.com/DejaVu-Markup-Font.html) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#dejavu-markup))
- [Departure Mono](https://departuremono.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#departure-mono))
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#dm-mono))
- [DPSDbeyond](https://backpacker.gr/fonts/11) _SIL OFL_ ([view](https://www.programmingfonts.org/#dpsdbeyond))
- [Drafting* Mono](https://indestructibletype.com/Drafting/) _SIL OFL_ ([view](https://www.programmingfonts.org/#drafting))
- [Droid Sans](https://www.fontsquirrel.com/fonts/droid-sans-mono) _Apache_ ([view](https://www.programmingfonts.org/#droid-sans))
- [Edlo](https://github.com/ehamiter/Edlo) _SIL OFL_ ([view](https://www.programmingfonts.org/#edlo))
- [Effects Eighty](http://openfontlibrary.org/en/font/effects-eighty) _SIL OFL_ ([view](https://www.programmingfonts.org/#effects-eighty))
- [Eirian](https://ggbot.itch.io/eirian-font) _SIL OFL_ ([view](https://www.programmingfonts.org/#eirian))
- [Ellograph CF](https://connary.com/ellograph.html) _commercial_ ([view](https://www.programmingfonts.org/#ellograph))
- [Envy Code B](https://damieng.com/blog/2006/11/06/envy-code-b-font-available-in-ttf-format/) _none_ ([view](https://www.programmingfonts.org/#envy-code-b))
- [Envy Code R](https://damieng.com/blog/2008/envy-code-r-preview-7-coding-font-released/) _SIL OFL_ ([view](https://www.programmingfonts.org/#envy-code-r))
- [Fairfax](http://www.kreativekorp.com/software/fonts/fairfax.shtml) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax))
- [Fairfax Hax](http://www.kreativekorp.com/software/fonts/fairfax.shtml) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax-hax))
- [Fairfax HD](http://www.kreativekorp.com/software/fonts/fairfaxhd.shtml) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax-hd))
- [Fairfax Hax HD](http://www.kreativekorp.com/software/fonts/fairfaxhd.shtml) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax-hd-hax))
- [Fairfax Serif](https://www.kreativekorp.com/software/fonts/fairfax/) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax-serif))
- [Fairfax Serif Hax](https://www.kreativekorp.com/software/fonts/fairfax/) _SIL OFL_ ([view](https://www.programmingfonts.org/#fairfax-serif-hax))
- [Fantasque Sans Mono](https://github.com/belluzj/fantasque-sans) _SIL OFL_ ([view](https://www.programmingfonts.org/#fantasque-sans))
- [Fifteen](http://openfontlibrary.org/en/font/fifteen) _SIL OFL_ ([view](https://www.programmingfonts.org/#fifteen))
- [Fira Mono](https://github.com/mozilla/Fira) _SIL OFL_ ([view](https://www.programmingfonts.org/#fira))
- [Fira Code](https://github.com/tonsky/FiraCode) _SIL OFL_ ([view](https://www.programmingfonts.org/#firacode))
- [Fixedsys](https://web.archive.org/web/20160316105117/http://www.moviecorner.de/en/font-fixedsys-ttf/description) _GNU GPL_ ([view](https://www.programmingfonts.org/#fixedsys))
- [Fixedsys Excelsior](https://github.com/kika/fixedsys) _public domain_ ([view](https://www.programmingfonts.org/#fixedsys-ligatures))
- [IBM 3270](https://github.com/rbanffy/3270font) __ ([view](https://www.programmingfonts.org/#font3270))
- [Fragment Mono](https://github.com/weiweihuanghuang/fragment-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#fragment-mono))
- [Generic Mono II](http://luc.devroye.org/fonts-75172.html) _SIL OFL_ ([view](https://www.programmingfonts.org/#generic))
- [Geist Mono](https://vercel.com/font/mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#geist))
- [Gintronic](https://markfromberg.com/projects/gintronic/) _commercial_ ([view](https://www.programmingfonts.org/#gintronic))
- [GNU Freefont](https://www.gnu.org/software/freefont/) _GNU GPL_ ([view](https://www.programmingfonts.org/#gnu-freefont))
- [Go Mono](https://blog.golang.org/go-fonts) _MIT_ ([view](https://www.programmingfonts.org/#go-mono))
- [Gohufont 11](https://font.gohu.org) _WTFPL_ ([view](https://www.programmingfonts.org/#gohufont-11))
- [Gohufont 14](https://font.gohu.org) _WTFPL_ ([view](https://www.programmingfonts.org/#gohufont-14))
- [Google Sans Code](https://github.com/googlefonts/googlesans-code) _SIL OFL_ ([view](https://www.programmingfonts.org/#google-sans-code))
- [Hack](https://github.com/chrissimpkins/Hack) _MIT_ ([view](https://www.programmingfonts.org/#hack))
- [Hack Ligatured](https://github.com/gaplo917/Ligatured-Hack) _GNU GPL_ ([view](https://www.programmingfonts.org/#hack-ligatured))
- [Hasklig](https://github.com/i-tu/Hasklig) _SIL OFL_ ([view](https://www.programmingfonts.org/#hasklig))
- [Hermit](https://pcaro.es/p/hermit/) _SIL OFL_ ([view](https://www.programmingfonts.org/#hermit))
- [Heterodox Mono](https://github.com/hckiang/font-new-heterodox-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#heterodox-mono))
- [iA Writer Mono](https://ia.net/topics/a-typographic-christmas) _SIL OFL_ ([view](https://www.programmingfonts.org/#ia-writer-mono))
- [IBM VGA 9x16](https://int10h.org/oldschool-pc-fonts/fontlist/font?ibm_vga_9x16) _CC BY-SA 4.0_ ([view](https://www.programmingfonts.org/#ibm-vga))
- [Inconsolata](https://levien.com/type/myfonts/inconsolata.html) _SIL OFL_ ([view](https://www.programmingfonts.org/#inconsolata))
- [Inconsolata-g](http://leonardo-m.livejournal.com/77079.html) _SIL OFL_ ([view](https://www.programmingfonts.org/#inconsolata-g))
- [InconsolataGo](https://levien.com/type/myfonts/inconsolata.html) _SIL OFL_ ([view](https://www.programmingfonts.org/#inconsolata-go))
- [Inconsolata OTF](https://levien.com/type/myfonts/inconsolata.html) _SIL OFL_ ([view](https://www.programmingfonts.org/#inconsolata-otf))
- [Indicate Mono](https://jonastype.com/indicate-mono) _commercial_ ([view](https://www.programmingfonts.org/#indicate))
- [Input Mono](https://input.djr.com) _commercial_ ([view](https://www.programmingfonts.org/#input))
- [Input Mono (DejaVu / Menlo style)](https://input.djr.com) _commercial_ ([view](https://www.programmingfonts.org/#input-menlo))
- [Intel One Mono](https://github.com/intel/intel-one-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#intel-one-mono))
- [Iosevka](http://be5invis.github.io/Iosevka/) _SIL OFL_ ([view](https://www.programmingfonts.org/#iosevka))
- [Iosevka Extended](http://be5invis.github.io/Iosevka/) _SIL OFL_ ([view](https://www.programmingfonts.org/#iosevka-extended))
- [Iosevka Slab](http://be5invis.github.io/Iosevka/) _SIL OFL_ ([view](https://www.programmingfonts.org/#iosevka-slab))
- [Iosevka Slab Extended](http://be5invis.github.io/Iosevka/) _SIL OFL_ ([view](https://www.programmingfonts.org/#iosevka-slab-extended))
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) _SIL OFL_ ([view](https://www.programmingfonts.org/#jetbrainsmono))
- [JuliaMono](https://juliamono.netlify.app) _SIL OFL_ ([view](https://www.programmingfonts.org/#julia-mono))
- [Kibernetyk Mono](https://pavlokilko.github.io/KibernetykMono/) _SIL OFL_ ([view](https://www.programmingfonts.org/#kibernetyk))
- [Latin Modern Mono](http://www.gust.org.pl/gust/projects/e-foundry/latin-modern) _GUST font license_ ([view](https://www.programmingfonts.org/#latin-modern))
- [League Mono](https://www.tylerfinck.com/leaguemono/) _SIL OFL_ ([view](https://www.programmingfonts.org/#league))
- [Lekton](http://www.fontsquirrel.com/fonts/lekton) _SIL OFL_ ([view](https://www.programmingfonts.org/#lekton))
- [Liberation Mono](https://www.fontsquirrel.com/fonts/liberation-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#liberation))
- [Lilex](https://github.com/mishamyrt/Lilex) _SIL OFL_ ([view](https://www.programmingfonts.org/#lilex))
- [Lotion](https://font.nina.coffee) _SIL OFL_ ([view](https://www.programmingfonts.org/#lotion))
- [Luculent](http://eastfarthing.com/luculent/) _SIL OFL_ ([view](https://www.programmingfonts.org/#luculent))
- [Luxi Mono](http://www.fontsquirrel.com/fonts/Luxi-Mono) _Luxi License_ ([view](https://www.programmingfonts.org/#luxi))
- [Lyth Mono](https://github.com/why-trv/LythMono) _SIL OFL_ ([view](https://www.programmingfonts.org/#lyth-mono))
- [Maple Mono](https://github.com/subframe7536/maple-font) _SIL OFL_ ([view](https://www.programmingfonts.org/#maple))
- [Martian Mono](https://github.com/evilmartians/mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#martian-mono))
- [MD IO](https://io.mass-driver.com) _commercial_ ([view](https://www.programmingfonts.org/#md-io))
- [Mensch](https://robey.lag.net/2010/06/21/mensch-font.html) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#mensch))
- [Meslo LG](https://github.com/andreberg/Meslo-Font) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#meslo))
- [Miracode](https://github.com/IdreesInc/Miracode) _SIL OFL_ ([view](https://www.programmingfonts.org/#miracode))
- [Monaspace Argon](https://monaspace.githubnext.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#monaspace-argon))
- [Monaspace Krypton](https://monaspace.githubnext.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#monaspace-krypton))
- [Monaspace Neon](https://monaspace.githubnext.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#monaspace-neon))
- [Monaspace Radon](https://monaspace.githubnext.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#monaspace-radon))
- [Monaspace Xenon](https://monaspace.githubnext.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#monaspace-xenon))
- [Mona Sans Mono](https://github.com/github/mona-sans) _SIL OFL_ ([view](https://www.programmingfonts.org/#mona-sans-mono))
- [Monocraft](https://github.com/IdreesInc/Monocraft) _SIL OFL_ ([view](https://www.programmingfonts.org/#monocraft))
- [Monoflow](https://finaltype.de/en/projects/monoflow) _commercial_ ([view](https://www.programmingfonts.org/#monoflow))
- [Monofoki](https://github.com/datMaffin/monofoki) _SIL OFL_ ([view](https://www.programmingfonts.org/#monofoki))
- [monofur](http://www.dafont.com/monofur.font) _freeware_ ([view](https://www.programmingfonts.org/#monofur))
- [Monoid](http://larsenwork.com/monoid/) _MIT_ ([view](https://www.programmingfonts.org/#monoid))
- [MonoLisa](https://www.monolisa.dev) _commercial_ ([view](https://www.programmingfonts.org/#monolisa))
- [mononoki](https://github.com/madmalik/mononoki) _SIL OFL_ ([view](https://www.programmingfonts.org/#mononoki))
- [Myna](https://github.com/sayyadirfanali/Myna) _SIL OFL_ ([view](https://www.programmingfonts.org/#myna))
- [M PLUS 1 Code](https://mplusfonts.github.io) _SIL OFL_ ([view](https://www.programmingfonts.org/#mplus))
- [Nanum Gothic Coding](https://github.com/naver/nanumfont) _SIL OFL_ ([view](https://www.programmingfonts.org/#nanum-gothic-coding))
- [Nimbus Mono PS](https://www.fontsquirrel.com/fonts/nimbus-mono) _GNU GPL_ ([view](https://www.programmingfonts.org/#nimbus-mono))
- [NK57 Monospace](https://www.dafont.com/nk57-monospace.font) _public domain_ ([view](https://www.programmingfonts.org/#nk57))
- [Nordwand Mono](https://tywr.github.io/Nordwand-Mono/) _SIL OFL_ ([view](https://www.programmingfonts.org/#nordwand-mono))
- [NotCourierSans](http://www.fontsquirrel.com/fonts/NotCourierSans) _GNU GPL_ ([view](https://www.programmingfonts.org/#notcouriersans))
- [Noto Sans Mono](https://www.google.com/get/noto/) _SIL OFL_ ([view](https://www.programmingfonts.org/#noto))
- [Nova Mono](https://fonts.google.com/specimen/Nova+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#nova))
- [Office Code Pro](https://fontlibrary.org/en/font/office-code-pro) _SIL OFL_ ([view](https://www.programmingfonts.org/#office-code-pro))
- [Old Timey Code](https://github.com/dse/old-timey-mono-font) _SIL OFL_ ([view](https://www.programmingfonts.org/#old-timey))
- [OpenDyslexic Mono](https://www.opendyslexic.org) _SIL OFL_ ([view](https://www.programmingfonts.org/#opendyslexic))
- [Overpass Mono](http://overpassfont.org) _SIL OFL_ ([view](https://www.programmingfonts.org/#overpass))
- [0xProto](https://github.com/0xType/0xProto) _SIL OFL_ ([view](https://www.programmingfonts.org/#oxproto))
- [Oxygen Mono](https://fonts.google.com/specimen/Oxygen+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#oxygen))
- [Paper Mono](https://github.com/paper-design/paper-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#paper))
- [IBM Plex Mono](https://github.com/IBM/plex) _SIL OFL_ ([view](https://www.programmingfonts.org/#plex-mono))
- [Press Start 2P](https://github.com/codeman38/PressStart2P) __ ([view](https://www.programmingfonts.org/#press-start-2p))
- [ProFont](http://tobiasjung.name/profont/) _MIT_ ([view](https://www.programmingfonts.org/#profont))
- [Proggy Clean](https://github.com/bluescan/proggyfonts/) _MIT_ ([view](https://www.programmingfonts.org/#proggy-clean))
- [Proggy Vector](https://github.com/bluescan/proggyfonts/) _MIT_ ([view](https://www.programmingfonts.org/#proggy-vector))
- [psudoFont Liga Mono](https://github.com/psudo-dev/psudofont-liga-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#psudo))
- [PT Mono](https://www.paratype.com/fonts/pt/pt-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#pt))
- [Quinze](http://openfontlibrary.org/en/font/fifteen) _SIL OFL_ ([view](https://www.programmingfonts.org/#quinze))
- [Recursive](https://www.recursive.design) _SIL OFL_ ([view](https://www.programmingfonts.org/#recursive-mono-linear))
- [Reddit Mono](https://redditsans.s-ings.com) _SIL OFL_ ([view](https://www.programmingfonts.org/#reddit-sans))
- [Red Hat Mono](https://www.redhat.com/en/about/brand/standards/typography) _SIL OFL_ ([view](https://www.programmingfonts.org/#redhat))
- [Ricty Diminished](https://rictyfonts.github.io/diminished) _SIL OFL_ ([view](https://www.programmingfonts.org/#ricty-diminished))
- [Roboto Mono](https://fonts.google.com/specimen/Roboto+Mono) _Apache_ ([view](https://www.programmingfonts.org/#roboto))
- [Sarasa Mono](https://github.com/be5invis/Sarasa-Gothic) _SIL OFL_ ([view](https://www.programmingfonts.org/#sarasa-mono))
- [Sarasa Mono Slab](https://github.com/be5invis/Sarasa-Gothic) _SIL OFL_ ([view](https://www.programmingfonts.org/#sarasa-mono-slab))
- [saxMono](http://www.fontsquirrel.com/fonts/saxMono) _freeware_ ([view](https://www.programmingfonts.org/#sax))
- [Scientifica](https://github.com/nerdypepper/scientifica) _SIL OFL_ ([view](https://www.programmingfonts.org/#scientifica))
- [Senpai Coder](https://www.monospacedfonts.com/) _commercial_ ([view](https://www.programmingfonts.org/#senpai-coder))
- [Sergamon](https://sgmonda.com/sergamon) _SIL OFL_ ([view](https://www.programmingfonts.org/#sergamon))
- [Serious Shanns](https://kabeech.github.io/serious-shanns/) _MIT_ ([view](https://www.programmingfonts.org/#serious-shanns))
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#share-tech))
- [Sinclair QL](https://fontstruct.com/fontstructions/show/917532) _CC BY-SA 3.0_ ([view](https://www.programmingfonts.org/#sinclair-ql))
- [Sinclair QL Extended](https://fontstruct.com/fontstructions/show/1104062) _CC BY-SA 3.0_ ([view](https://www.programmingfonts.org/#sinclair-ql-extended))
- [Sk-Modernist](https://seankanedesign.gumroad.com/l/sk-modernist) _commercial_ ([view](https://www.programmingfonts.org/#sk-modernist))
- [Sligoil Micro](https://velvetyne.fr/fonts/sligoil/) _SIL OFL_ ([view](https://www.programmingfonts.org/#sligoil))
- [Sometype Mono](http://monospacedfont.com/) _SIL OFL_ ([view](https://www.programmingfonts.org/#sometype-mono))
- [Sono](https://etceteratype.co/pages/sono) _SIL OFL_ ([view](https://www.programmingfonts.org/#sono))
- [Source Code Pro](https://github.com/adobe-fonts/source-code-pro) _SIL OFL_ ([view](https://www.programmingfonts.org/#source-code-pro))
- [Space Mono](https://fonts.google.com/specimen/Space+Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#space))
- [Spleen](https://www.cambus.net/spleen-monospaced-bitmap-fonts/) _BSD-2-Clause_ ([view](https://www.programmingfonts.org/#spleen))
- [Sudo](https://www.kutilek.de/sudo-font/) _SIL OFL_ ([view](https://www.programmingfonts.org/#sudo))
- [Terminus (Consoleet)](https://inai.de/projects/consoleet/terminus) _SIL OFL_ ([view](https://www.programmingfonts.org/#terminus-consoleet))
- [Terminus (Consoleet, smooth)](https://inai.de/projects/consoleet/terminus) _SIL OFL_ ([view](https://www.programmingfonts.org/#terminus-consoleet-smooth))
- [Terminus (TTF)](https://files.ax86.net/terminus-ttf) _SIL OFL_ ([view](https://www.programmingfonts.org/#terminus-ttf))
- [TeX Gyre Cursor](http://www.gust.org.pl/projects/e-foundry/tex-gyre) _GUST font license_ ([view](https://www.programmingfonts.org/#tex-gyre-cursor))
- [Tiny5 Mono](https://github.com/Gissio/font_Tiny5Mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#tiny5))
- [Topaz (A1200)](https://github.com/rewtnull/amigafonts) _GNU GPL_ ([view](https://www.programmingfonts.org/#topaz-a1200))
- [Topaz (A500)](https://github.com/rewtnull/amigafonts) _GNU GPL_ ([view](https://www.programmingfonts.org/#topaz-a500))
- [Twilio Sans Mono](https://github.com/twilio/twilio-sans-mono) _SIL OFL_ ([view](https://www.programmingfonts.org/#twilio-sans-mono))
- [Ubuntu Mono](http://font.ubuntu.com) _Ubuntu Font Licence_ ([view](https://www.programmingfonts.org/#ubuntu))
- [GNU Unifont](http://www.unifoundry.com/unifont.html) _GNU GPL_ ([view](https://www.programmingfonts.org/#unifont))
- [UnifontEX](https://github.com/stgiga/UnifontEX) _GNU GPL_ ([view](https://www.programmingfonts.org/#unifontex))
- [Verily Serif Mono](https://www.fontsquirrel.com/fonts/Verily-Serif-Mono) _Bitstream Vera_ ([view](https://www.programmingfonts.org/#verily))
- [Victor Mono](https://rubjo.github.io/victor-mono/) _MIT_ ([view](https://www.programmingfonts.org/#victor-mono))
- [VT323](https://fedoraproject.org/wiki/VT323_Fonts) _SIL OFL_ ([view](https://www.programmingfonts.org/#vt323))
- [ZhiMa Mono](https://github.com/ouonline/ZhiMaMono) _SIL OFL_ ([view](https://www.programmingfonts.org/#zhima-mono))
