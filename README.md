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

In the panel, open **⚙ Settings → Publication**. There you set the page
size and bleed every document must have (leave the size at 0 to accept any
format), and optionally an InDesign preflight profile and the PDF export
preset whose colour profile your photos should use. **Export profile…**
saves all of this to a file; **Import profile…** loads it on another Mac.

## Trial and licence

Bleedline runs for **15 days** as a trial. After that, Fix layout and
Process images pause until you add a licence key.

To get a licence, email **bleedline@cadolino.ro**. When the key arrives, copy
it, then click **⚙ Settings → Licence → Paste key**.

## Uninstall

Choose **⚙ Settings → Bleedline → Uninstall…** in the panel. This removes
the plugins and the app (macOS asks for your password to move the app to
the Trash). Your settings and licence stay, in case you install it again.
