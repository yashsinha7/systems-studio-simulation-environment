# Yashwant Sinha - Systems Studio Simulation Environment

A no-dependency, browser-based embedded systems design and multidomain simulation environment.

## Features

- Mechanical, electrical, electromechanical, computing, and general-purpose component libraries
- Configurable electrical sources (voltage, current, or power) and mechanical sources (force, displacement, torque, velocity, speed, or angle)
- DC and sine-wave source shapes with editable source parameters
- Amplifiers, resistors, diodes, transformers, power calculators, springs, gears, levers, pulleys, and torque models
- Electromechanical conversion blocks: DC motor, generator, solenoid actuator, piezo actuator, and piezo sensor
- Kinetic and spring potential energy calculations, an energy-to-force relationship, and a spring-energy-to-voltage example
- Configurable output meters for voltage, current, power, and mechanical quantities, shown numerically or as waveforms
- Click-to-add blocks, draggable canvas, and output-to-input connections
- Inline quick-edit controls on component blocks and one-click full settings access
- Editable component names, parameters, and output functions
- Safe arithmetic expression parser with common math functions, comparisons, and simulation-time variables
- Controller profiles with pin annotations for Generic MCU, Arduino Uno/Nano, and ESP32
- Live controller I/O map and selectable signal waveform plot
- Five ready-to-run examples: temperature-controlled fan, DC motor drive, signal processing, spring-to-voltage transducer, and tank-level pump controller
- Configurable simulation time step, run/pause, stop-and-rewind, and one-step controls
- Zoom in/out, fit-to-view, browser-local autosave, and project JSON import/export
- Collapsible component library and a canvas fit control

Saved projects remain in the current browser unless exported as JSON, so students can work independently. The simulator evaluates editable component equations as a functional system model. Controller pin assignments help document a design; this version does not compile firmware or model electrical pin timing.

## Run locally

Open `dist/index.html` in a modern browser. No packages or server are required.

## Component functions

Each block defines an output equation or transducer transfer function in terms of its input port names and parameters. The example spring model links sinusoidal displacement and velocity to spring force, kinetic and potential energy, piezoelectric voltage, and numeric or waveform meters. For example, the resistor block defines `current = voltage / resistance`, an operational amplifier uses a gain and rail limit, and a lever multiplies force according to its arm lengths. Students can change those parameters and equations or add their own reusable components.

Source formulas can use simulation time `t` (seconds), `PI`, and `E`; for example, `offset + amplitude * sin(2 * PI * frequency * t)`. Waveform meters record the selected signal at each simulation step.

Supported operators include `+ - * / % ** ^`, comparisons, `&&`, `||`, parentheses, and functions such as `abs`, `sqrt`, `sin`, `cos`, `tanh`, `min`, `max`, and `clamp`.

## Embedded design support

- Drag an output port onto an input port, or keep using click-output-then-input wiring. Common physical quantities are labeled, and clearly mismatched known units are rejected.
- Unit delay, integrator, and first-order lag blocks add discrete-time behavior. Stop rewinds their internal state.
- Board checks flag unassigned and duplicated pins, analog inputs assigned to digital-only pins, non-PWM pins used for modeled PWM actuators, and ESP32 input-only or flash-reserved GPIOs.
- The Firmware & challenges workspace generates an Arduino sketch scaffold from assigned I/O pins, provides a basic structural and pin check, and downloads `.ino` files. This quick check does not compile the sketch; compile and validate it in the Arduino IDE or another board-specific toolchain before hardware use.
- Guided reviews give students a prompt and check whether their model has connected components, valid equations, and plausible current pin assignments.

The simulator remains a browser-local, independent-work environment. Saved work is stored in the current browser or can be shared by exporting a project JSON file; live multi-user collaboration is not included.


## Publish with GitHub Pages

The standalone page is also at the repository root as `index.html`. To host it with GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Once GitHub finishes publishing, the page URL is `https://yashsinha7.github.io/systems-studio-simulation-environment/`.


## Pair activities

The Systems Studio includes two student activities designed for pairs:

1. **Platform Skills Check (15 minutes):** practice with the temperature-controlled fan example, change inputs, predict outputs, inspect simulation controls and board pins, and complete an eight-question check.
2. **Tank Level and Overflow Design (30 minutes):** configure a level controller, PWM pump, and high-level alarm; test 35%, 75%, and 92% level readings; and explain one model limitation and a physical-system improvement.

Open the **Pair activities** button in the Live I/O and waveform dock. The panel includes partner roles, step instructions, equations, acceptance tests, notes, and a scoring rubric. Projects remain in the student’s browser unless they are exported as JSON.
