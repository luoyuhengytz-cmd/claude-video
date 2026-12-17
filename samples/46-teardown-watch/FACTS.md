# Facts · 一块开源智能手表 (ZSWatch) · sample
- Product: ZSWatch, open-source smartwatch. Case/assembly: github.com/ZSWatch/Watch-3D @799a2f7, step/ZSWatch-Assembled.step ("Full assembly (case, PCB, display, battery)"). Board: github.com/ZSWatch/Watch-HW @269a62a, watch/ZSWatch-Watch.kicad_pcb (KiCad 10, 4 copper layers). License GPL-3.0 (both repos).
- Board-to-case alignment: measured, KiCad (x, y) → STEP (x − 207.68, z − 138.49), from the microphone MK501 (198.821, 129.566) and the STEP body of SPK0641HT4H centred at (−8.86, −8.92); board outline 40.48 × 37.50 mm matches the STEP board.
- "六层": this film's grouping of the STEP parts: cover glass, display, battery + battery holder (insert), board with parts, case with buttons, back plate.
- Main module: footprint M601 value "NORA-B106" (uBlox:NORA-B106). u-blox NORA-B10 series modules are built on the Nordic nRF5340 (dual Arm Cortex-M33: application + network core; Bluetooth Low Energy).
- Straps, logo marks on the module shield and a sticker in the STEP file are left out; the board's solder-mask colour is not given by the files (rendered green).
