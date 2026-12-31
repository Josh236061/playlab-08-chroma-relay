# Chroma Relay

Dr. JT DemoLab release #08 in **Technology**. Compare RGB332, RGB565, and RGB888 over the original *Glasshouse after rain* illustration.

Open `index.html` directly in a modern browser. Use **Original width** to reveal the reference image, choose a format and a dithering mode, then tap or click the illustration to inspect a pixel. Focus the canvas to move the sample with the arrow keys, or Shift + Arrow to move 10 pixels.

Conversion operates on the canvas's 8-bit RGB channel values. The ordered option uses a fixed 4×4 Bayer threshold pattern. The pixel readout shows the original and expanded RGB values plus the converted value packed with red in the highest bits. Raw size is the uncompressed pixel payload for the selected format at 840×510. It excludes headers, row padding, and compression.

The art is rendered from original paths, gradients, and seeded textures in `chroma.js`. The project loads no assets or libraries from other sites.

[Open Chroma Relay in Dr. JT DemoLab](https://josh236061.github.io/dr-jt-playlab/#play/chroma-relay)
