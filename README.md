# SEAM

SEAM is an eight-round word puzzle. Each round shows one unspaced compound word and two clues. Choose the gap that separates the clue answers. A first-try solve earns 100 stitches; a second try earns 60. No timer.

## Play

Open `game/index.html` in desktop Chrome, or serve the `game/` folder with any static server. Click a letter gap or use the arrow keys. Press Enter or click **Check the seam**. The game needs no install, internet, or external files.

## Build the dossier

Requires Node.js 22 or newer. In PowerShell:

```powershell
$env:MAKEFUN_OUTPUT_DIR = "out"
node main.ts
```

`main.ts` copies the game and screenshots, then creates `dossier.json` with the vendored kit helper.
