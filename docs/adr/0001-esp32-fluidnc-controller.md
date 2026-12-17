# Use an ESP32 running FluidNC as the controller

The brush plotter is driven by an ESP32 running FluidNC with four or more TMC2209 drivers at 24 V, not the Arduino Uno with a CNC shield and GRBL that the README and the simulation describe. The ESP32 was chosen for dual-Y squaring and Wi-Fi control; the cost is a newer, config-file setup, and the chosen board's FluidNC support must be confirmed before ordering.
