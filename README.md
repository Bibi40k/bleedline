# Bleedline

A prepress assistant for Adobe InDesign. It works from a panel inside
InDesign and checks one document at a time.

- **Fix layout** finds what would go wrong in print and proposes a fix for
  each problem. Examples: objects that don't reach the bleed, leftovers on
  the pasteboard, empty or duplicate frames, items hidden behind others,
  missing fonts or links, overset text. You see each fix before and after
  and decide whether to apply it. It works on a copy of your document; the
  original stays untouched until you finalize.
- **Process images** prepares every photo for print in Photoshop: 100 % at
  300 ppi, extended with Generative Expand so it covers its frame, converted
  to CMYK. You edit it if you want, save it, and it goes back to exactly the
  same place in InDesign.

**Full guide:** [Bleedline wiki](https://github.com/Bibi40k/bleedline/wiki):
every check Fix layout makes, Process images step by step, settings,
troubleshooting.

> **Alpha.** This is an early version for testing. Please report anything
> odd: what you did, what you expected, what happened.

## Requirements

- macOS 12 or newer (Apple Silicon or Intel)
- Adobe InDesign 2023 (18.5) or newer
- For Process images: Adobe Photoshop 2024 (25.0) or newer, with Generative Fill

## Install

1. Download **Bleedline-<version>.pkg** from
   [Releases](https://github.com/Bibi40k/bleedline/releases).
2. Double-click it and follow the installer.
3. The installer is not yet signed by Apple, so macOS may say it cannot
   check it. If so, open **System Settings → Privacy & Security**, scroll
   down to the message about Bleedline, click **Open Anyway**, and run the
   installer again.
4. In InDesign, choose **Plugins → Bleedline**.
5. In Photoshop, choose **Plugins → Bleedline** once. You can collapse the
   panel to an icon. Photoshop then opens it by itself every time it starts.

Bleedline starts in the background when you log in. You never have to start
it yourself. If the panel says Bleedline is not running, click
**Start Bleedline** in the panel, or open Bleedline from Applications.

The first time you use it, macOS asks whether Bleedline may control
InDesign and Photoshop. Click **OK**: that is how it works with your
documents.

## Your publication

In the panel, open **⚙ Settings → Publication**. There you can set an
InDesign preflight profile and the PDF export preset whose colour profile
your photos should use. The page size and bleed are read from each
document. **Export profile…** saves your settings to a file; **Import
profile…** loads them on another Mac.

## How Fix layout works

1. Open your document and click **Fix layout**. Bleedline saves a copy next
   to it, named `<name>_BLEEDLINE.indd`, and works only on that copy.
2. Each problem gets a card: what is wrong, and the fix, shown before and
   after. Apply it, skip it, or undo it later. With **Auto mode** on, the
   safe fixes are applied without a card.
3. When you are done, **Finalize** gives the copy the original's name. The
   original goes to the Trash or to an `_original` folder (your choice in
   Settings).

If the original was changed after the copy was made, Bleedline asks
whether to start over from the original or continue on the copy.

## How Process images works

**Which images.** Every image placed in the document in front. These are
listed but left alone:

- **Vector graphics** (logos and drawings: AI, PDF, SVG, EPS from
  Illustrator). They have no resolution and print sharp at any size, so
  there is nothing to resize or extend. Turning them into pixels would
  only make them worse.
- **Missing or modified links.** Update them in InDesign's Links panel
  first, then run again.
- **Embedded images.** Unembed them to a file if you want them processed.

**What happens to each photo.**

1. It is brought to 100 % at 300 ppi in Photoshop: enlarged with Preserve
   Details or reduced, never distorted.
2. If it does not cover its frame, it is extended with Generative Expand.
3. It is converted to CMYK with the colour profile of your PDF preset.
   Grayscale stays grayscale.
4. You can edit it, then save it (Cmd+S). Bleedline saves it in the format
   chosen in Settings and puts it back at exactly the same place in
   InDesign.
5. You compare before and after, then accept or deny. Deny restores the
   original file and placement.

If the same file is placed at clearly different sizes, each size gets its
own copy, so every placement is at 100 %.

**Formats** (⚙ Settings → Process images). **Save photos as** sets the
format for ordinary photos: Keep (its own format), EPS, TIFF, JPG or PSD.
**Save transparent images as** sets it for cut-outs and layered files: Keep,
PSD, TIFF or PNG. These are only formats that keep the transparency. If
the chosen format cannot hold the result, the photo is saved as PSD and
the card says so. A colour PNG is one example, since PNG cannot be CMYK.

**Running it again.** **All images** skips photos you already accepted,
unless the file changed since or the photo was resized or moved in
InDesign (no longer at 100 %, or no longer covering its frame). Photos you
marked **Manual** are yours to finish and are not offered again.
**Selected image** processes the selected photo anyway.

**Keep photo originals** copies each photo to an `_original` folder before
its first change. If a run is interrupted, **Restore** puts the unfinished
photo back as it was.

## Trial and licence

Bleedline runs for **15 days** as a trial. After that, Fix layout and
Process images pause until you add a licence key.

To get a licence, email **bleedline@cadolino.ro**. When the key arrives, copy
it, then click **ⓘ About → Licence → Paste key**. The About tab also
shows your version and how many trial days are left.

## Uninstall

Choose **⚙ Settings → Panel → Uninstall…** in the panel. This removes
the plugins and the app (macOS asks for your password to move the app to
the Trash). Your settings and licence stay, in case you install it again.
