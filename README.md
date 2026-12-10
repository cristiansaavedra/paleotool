![PaleoTool T-rex logo](images/paleotool_logo.png)

# PaleoTool v1.4

**A 3D-printed folding multitool for young fossil hunters: 11 tools in one.**

![PaleoTool open, with its 11 tools numbered](images/paleotool_overview.jpg)

Hammer · Tweezers · Compass · Magnifier · Pliers · Ruler · Trowel · Shovel · Brush · Chisel · Knife

PaleoTool folds like a real multitool (think Leatherman), but every tool is one a young paleontologist actually needs in the field. It was designed, printed, broken, fixed and printed again by two kids and a dad for a school science fair.

> **Start here:** open [`index.html`](index.html). From there you can open the [**Interactive 3D Viewer**](1_PaleoTool_v1.4_3D_Model.html) (a web page: turn it, open every tool, explode it), read the [**Build Guide**](2_PaleoTool_v1.4_Build_Guide.html), and download the [**STL files**](STL_for_Cura/) to print.

---

## How it started

The original idea came from **[Teammate's name]**: *one tool with everything a young fossil hunter needs.* He drew the first blueprint and explained what it was for: you should be able to dig, brush, measure, look closer and pick up small fossils without carrying a whole bag of tools.

Then **[Son's name]** and his dad took that blueprint and turned it into a real object. They used **Claude AI** as an assistant. It made mistakes, and they fixed them together, try after try. It also checked on the computer that nothing crashed and every part stopped where it should (end-stop test). Both kids developed the idea together, and the decisions came from them: which 11 tools, a ruler that starts at 0 at the end, a magnifier that hides inside the handle, a brush that looks real, and the T-rex logo.

## How it became real

The computer model was only the start. The real plastic always taught us something new:

| Version | What changed |
|---|---|
| v0.1 | First shapes of the handles and tools |
| v0.5 | Working pliers |
| v1.0 | Everything folds into the handles |
| v1.1 | Ruler added |
| v1.2 | Swing-out magnifier |
| v1.3 | **First full print**, the one presented at the science fair |
| v1.4 | All the fixes we learned from v1.3 |

The table shows the 7 main versions. Getting there took **more than 20 iterations**. An iteration is one try: change the design, print or test it, and fix what failed. Some versions needed several tries before they worked.

After all those tries, these were the biggest lessons:

- **The magnifier took 4 tries.** The first frame was too tall (5.9 mm in a 5.3 mm slot). Super glue fogged the second lens. The third latch was too tight and the fourth too loose. The winner is a glue-free snap-fit, like a coin battery holder.
- **The lock got stuck.** We filed it by hand and cut the notches deeper. Then we added a cap because the button was too short. In v1.4 the button is longer and has two springs.
- **Holes printed too small.** We drilled the tweezers tunnel and the lock pin hole by hand. v1.4 makes them bigger.
- **Heat can bend PLA.** We left the tool in a hot car and the sun bent the lock area. PLA gets soft at about 55 °C.
- **The handles swung too far.** v1.4 adds a stop block, so each handle stops when it is straight with the pliers.

**Final test:** the two teammates used PaleoTool to dig the dinosaur out of a toy paleontology egg. It worked, and it was strong enough.

### What we learned

- It does not work on the first try. A computer model is a great start, but the real thing needs extra work.
- Engineering needs patience: measure, change one thing at a time, test again.
- Simple science is everywhere: levers, springs, friction and lenses.
- Teamwork helps turn ideas into real things.

---

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | **Start page**: links to everything below |
| `gallery.html` + `gallery/` | **Photos** of the real prototype and the final test (faces blurred, no photo metadata) |
| `1_PaleoTool_v1.4_3D_Model.html` | **Interactive 3D Viewer** (web page, not for printing). Turn it 360°, open every tool, explode it, make the handles see-through. Works offline. |
| `2_PaleoTool_v1.4_Build_Guide.html` | Step-by-step build guide with pictures, written for kids 10+ |
| `3_PaleoTool_v1.4_Build_Guide_PRINT.pdf` | The same guide, ready to print (14 pages) |
| `4_PaleoTool_Magnifier_Iterations.pdf` | One page: the 4 magnifier tries |
| `5_PaleoTool_How_We_Built_It.pdf` | One page: our engineering design process |
| `STL_for_Cura/` | **The files to print**: the 12 STL parts (P1–P12), the 4 Cura plates (`.3mf`) and their G-code (`.gcode`, only for a Creality Ender 3 S1 Plus with PLA) |
| `images/` | Logo and photo used in this README |

## Build your own

1. **Print** the 12 parts in PLA (Creality Ender 3 S1 Plus + UltiMaker Cura, or any similar printer). The files are already turned the right way. The build guide has the slicer settings.
2. **Buy** the small parts: M4 × 30 mm and M3 × 25 mm flat-head screws with nuts, an M5 × 8 mm Chicago screw, two small springs, a 2 × 30 mm steel pin, a 20 mm lens, a 20 mm button compass, Swiss-Army-size tweezers, and blue threadlocker. The full list with sizes is in the guide.
3. **Build** it with the guide. A grown-up should help with cutting the springs and anything sharp.

---

## Credits

- **Original idea, blueprint and purpose:** [Teammate's name]
- **Idea developed by:** [Teammate's name] and [Son's name]
- **Prototype, building and testing:** [Son's name], with his dad
- **Final test:** [Teammate's name] and [Son's name]
- **Design assistant:** Claude AI (Anthropic). We guided it and fixed its mistakes.

## License

PaleoTool © 2026 [Teammate's name], [Son's name] and [Dad's name].

This project is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

You are free to:
- **Share**: copy and redistribute the files in any medium or format.
- **Adapt**: remix, change and build on the design.

As long as you:
- **Give credit**: name the authors, link to this license and say whether you made changes.
- **Non-commercial**: do not use it for commercial purposes. You can print it for yourself, your school, your club or a gift, but you cannot sell prints, kits or modified versions.
- **Share alike**: if you remix or change the design, you must share your version under the same license.

Full license text: <https://creativecommons.org/licenses/by-nc-sa/4.0/>

### Commercial use

Want to sell PaleoTool, include it in a kit, or use it in a paid product or course? Please contact us first at **[contact email]**. Commercial use needs a separate written agreement with the authors, including payment to the authors.

*Made by young engineers. If you print one, we'd love to see a photo!*
