<img src="https://github.com/user-attachments/assets/7544e3be-2b39-4286-b679-6bc42e2b2f41" alt="QuEra Animation Toolbox Logo" style="width:100%; height:auto;">

# Quantum Animation Toolbox

**Disclaimer** this library was initially developed as an internship project at QuEra. It is **not** an official QuEra producted and is **not maintained by QuEra**.

This library was made to create quantum circuits and qubit visualization of QuEra processors in [ManimGL](https://github.com/3b1b/manim), as well as providing QuEra styling for animations. 

QuEra logos, images and stylings can be found on [our website](https://www.quera.com/media-kit).

Thank you to [Grant Sanderson](https://github.com/3b1b) for creating the Manim framework on which this package is based. Note that this package runs on [ManimGL](https://github.com/3b1b/manim) (also known as 3b1b Manim) as opposed to ManimCE. Ensure you are using the correct version on Manim to run this package, the ManimGL installation guide can be found [here](https://3b1b.github.io/manim/getting_started/installation.html). Documentation for ManimGL can be found [here](https://3b1b.github.io/manim/).

This package is broken up into the modules:

## [Qubit Visualization Toolkit](Qubit-Visualization-Toolkit)

This module allows for the animation of qubit operations within a neutral-atom quantum computer. There are two sets of qubit operations - those that are implementable on QuEra's 2025 Gemini quantum computer as well as hardware-independent abstract operations that could be performed on a any machine. 

### Key Features:

* Initialization of linear, bilinear, grid and bigrid qubit arrays
<img style="width:100%; height:auto;" alt="Qubit Array Laouts" src="https://github.com/user-attachments/assets/394888fe-1456-4113-bdcc-a273acb34e55" />

* Abstract unitary operations and entanglements, as well as hardware blasts to points, lines or planes with either entanglement or unitary operations

<img style="width:100%; height:auto;" alt="Qubit Operation Demo" src="https://github.com/user-attachments/assets/0b9b7937-d109-42ef-b51e-677468286a18" />

* Synchronized motion of multiple qubits with or without lasers either between vacancy indices or points on the screen

https://github.com/user-attachments/assets/e176ccd0-647c-4c95-b8c2-b9271a858c73

## [Quantum Circuit Toolkit](Quantum-Circuit-Toolkit)

This module provides a full-featured circuit diagram renderer built on top of ManimGL. It enables the construction, customization, and animation of quantum circuits with support for visual accuracy, pulse effects, gate layering, classical/quantum wires, and morphing transitions. Every gate, wire, and annotation is a Manim mobject and can be styled or animated using standard Manim calls.

### Key Features:

* Slot-based gate placement system for wires with customizable spacing and alignment


* Built-in support for single-, two-qubit, and controlled gates with automatic labeling and shape options (square, round, D-box)


* Wire-level control including classical wires, wire bundling, and index labeling with automatic positioning


* Custom gates and boxes spanning multiple wires/slots for visual grouping of logical units or algorithms


* Morphing animation between two circuits via .morph_to() for intuitive transitions

https://github.com/user-attachments/assets/65556e38-50ee-4253-b2f8-aa7d525fcc88

* Pulse-based gate highlighting that sweeps across the circuit



* Permutation of wires which re-indexes the wires after the swap, carrying all of the gates, styling, pulses, and labels to the new wire end

https://github.com/user-attachments/assets/b3c58dbd-00f7-4a0c-97b4-2756f3de90fe

## [QuEra Styling Toolkit](QuEra-Styling-Toolkit)

This module defines QuEra’s custom styling system, including brand colors, SVG logos, slide backgrounds, and standardized text components. It allows animations to integrate seamlessly into presentations and videos styled to match QuEra’s visual identity.

### Key Features:

- Predefined brand colors for use in styling gates, dots, labels, and slide backgrounds



- QuEra logo components including animated QuEraBanner, static logos with/without text, and compact variants

https://github.com/user-attachments/assets/a97985ef-5300-49d7-b53f-7412d4e01a94

- Manim-friendly slide backgrounds designed to match QuEra internal presentation templates

| <img style="width:30%; height:auto;" alt="slide_bg_00" src="https://github.com/user-attachments/assets/1e3967b7-a2f2-426c-9cb7-0712192da96c" /> | <img style="width:30%; height:auto;" alt="slide_bg_01" src="https://github.com/user-attachments/assets/8ee1d660-42eb-40ac-9fb4-99f198a6d105" /> | <img style="width:30%; height:auto;" alt="slide_bg_02" src="https://github.com/user-attachments/assets/a3da9037-c6c0-49dc-8e05-e69277f84680" /> |
|:--:|:--:|:--:|
| **slide_bg_00** — Purple Title and Textbox | **slide_bg_01** — White Logo Blank | **slide_bg_02** — Dark Purple Title and space |

| <img style="width:30%; height:auto;" alt="slide_bg_03" src="https://github.com/user-attachments/assets/a1edf010-5e17-4729-b16a-2da59b58a2e8" /> | <img style="width:30%; height:auto;" alt="slide_bg_04" src="https://github.com/user-attachments/assets/cb9370f2-bc2d-40b7-b298-500043e5e0a8" /> | <img style="width:30%; height:auto;" alt="slide_bg_05" src="https://github.com/user-attachments/assets/803e7e15-4ecf-4b51-b76b-6aa182c2603a" /> |
|:--:|:--:|:--:|
| **slide_bg_03** — Light Purple Blank | **slide_bg_04** — White Title and space | **slide_bg_05** — Dark Purple Blank |

- Slide-ready text components like QuEraSlideTitle and QuEraSlideText for consistent formatting

<img style="width:100%; height:auto;" alt="QuEraSlide" src="https://github.com/user-attachments/assets/d8cd0978-2b65-4fb2-bf5b-34b1a9a98c29" />

- Utility classes like BackgroundColor to rapidly set full-scene themes