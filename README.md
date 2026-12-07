
# Augmented Reality Sandbox

### Engineering Design, Fabrication & System Integration

**Developed by:** Fritznel Serdon  
**Institution:** Valencia College  
**Department:** 3D Printing Lab  
**Development Period:** May 2026 – Present  
**Last Updated:** December 7, 2026  

![Status](https://img.shields.io/badge/Status-In_Development-orange)
![Platform](https://img.shields.io/badge/Platform-Linux-blue)
![CAD](https://img.shields.io/badge/Design-CAD-red)
![Manufacturing](https://img.shields.io/badge/Manufacturing-3D_Printing-green)
![Technology](https://img.shields.io/badge/Technology-Augmented_Reality-purple)
![Computer Vision](https://img.shields.io/badge/Computer-Vision-blue)

<!-- Insert current project photograph here -->

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Research and Development](#3-research-and-development)
4. [System Architecture](#4-system-architecture)
5. [Materials and Equipment](#5-materials-and-equipment)
6. [Physical Design and Construction](#6-physical-design-and-construction)
7. [CAD and Additive Manufacturing](#7-cad-and-additive-manufacturing)
8. [Hardware Integration](#8-hardware-integration)
9. [Software Development and Installation](#9-software-development-and-installation)
10. [Engineering Failures and Troubleshooting](#10-engineering-failures-and-troubleshooting)
11. [Testing and Calibration](#11-testing-and-calibration)
12. [Development Timeline](#12-development-timeline)
13. [Current Project Status](#13-current-project-status)
14. [Future Development](#14-future-development)
15. [Educational Applications](#15-educational-applications)
16. [Technical Skills](#16-technical-skills)
17. [Lessons Learned](#17-lessons-learned)
18. [Conclusion](#18-conclusion)
19. [References and Acknowledgments](#19-references-and-acknowledgments)

---

## 1. Project Overview

The Augmented Reality Sandbox is an interactive educational
system that combines physical terrain with computer-generated
visualizations using depth-sensing technology and projection
mapping.

I began working on this project at Valencia College to explore
how mechanical fabrication, computer vision, additive
manufacturing, software development, and augmented reality
could be integrated into a single interactive system.

The concept allows users to physically manipulate sand while
a depth-sensing camera captures changes in terrain elevation.
The captured information is processed by a computer and
projected back onto the sand as elevation colors, contour
lines, and simulated water.

Unlike traditional digital simulations, the system provides
a physical environment where users can interact directly
with the terrain.

My work on this project has included physical construction,
hardware integration, CAD, 3D printing, operating system
installation, software configuration, troubleshooting,
and spatial calibration.

Throughout development, I encountered several mechanical
and technical challenges that required changes to my original
approach.

This repository documents the complete development process,
including successful implementations, unsuccessful attempts,
engineering decisions, and ongoing improvements.

---

## 2. Project Objectives

The primary objective of this project is to develop a
functional augmented reality sandbox that can be used
as an interactive educational resource.

### Mechanical Objectives

- Construct a physical enclosure capable of containing sand.
- Develop an overhead hardware mounting structure.
- Design custom mounting components.
- Integrate the projector and depth sensor into the structure.
- Maintain accessibility for adjustments and maintenance.

### Technical Objectives

- Capture real-time terrain elevation using a depth sensor.
- Establish communication between the Kinect and computer.
- Configure a Linux-based operating environment.
- Implement real-time terrain visualization.
- Align projected imagery with the physical sand surface.
- Implement interactive water simulation.

### Educational Objectives

- Demonstrate topographic mapping.
- Visualize elevation changes.
- Explore water flow and drainage.
- Provide hands-on STEM learning experiences.
- Demonstrate practical applications of augmented reality.

---

## 3. Research and Development

### 3.1 Initial Research

The project began with research into augmented reality,
depth-sensing cameras, real-time terrain generation,
and interactive visualization.

Before selecting a final software platform, I investigated
different approaches to processing Kinect depth information
and converting it into a usable three-dimensional environment.

The primary challenge was determining how to connect physical
changes in the sand to a continuously updated digital
representation.

### 3.2 Unity Development Approach

Unity was one of the initial software environments
I investigated.

The proposed approach involved using Kinect depth information
to generate and manipulate a digital terrain mesh.

The development concept included:

- Kinect depth-data acquisition.
- Real-time mesh generation.
- Terrain deformation.
- Elevation-based coloring.
- Interactive simulation.
- Projection mapping.

Although Unity offered flexibility, this approach would
require developing several major systems independently,
including depth processing, terrain visualization,
water simulation, and projector calibration.

Unity was not selected as the final implementation platform.

### 3.3 TouchDesigner Approach

I also evaluated TouchDesigner as a potential platform
for processing sensor information and generating
interactive visualizations.

TouchDesigner provided another possible approach to
real-time depth-data processing and projection mapping.

However, it was not selected for the current implementation.

### 3.4 UC Davis AR Sandbox

After evaluating different software approaches, I selected
the AR Sandbox software developed at the University of
California, Davis.

The software provides an established framework for:

- Kinect depth sensing.
- Real-time terrain reconstruction.
- Topographic visualization.
- Elevation-based coloring.
- Water simulation.
- Projector calibration.

Selecting this platform allowed me to focus more heavily
on physical construction, hardware integration, system
configuration, and calibration rather than independently
developing every visualization component.

---

## 4. System Architecture

The system combines four primary components:

1. Physical terrain.
2. Depth-sensing hardware.
3. Computer-based processing.
4. Projected visual output.

```mermaid
flowchart TD
    A[Physical Sand Terrain] --> B[Microsoft Kinect]
    B --> C[Depth Data Acquisition]
    C --> D[Kinect Software]
    D --> E[Vrui Framework]
    E --> F[SARndbox Application]
    F --> G[Terrain Visualization]
    F --> H[Water Simulation]
    G --> I[Epson Projector]
    H --> I
    I --> A
```

The Kinect captures the elevation of the sand surface.
The computer processes the depth information and generates
a corresponding visualization.

The projector displays the visualization directly onto
the physical terrain.

This creates a continuous feedback loop between the
physical environment and the digital system.

### 4.1 Software Architecture

```mermaid
flowchart TD
    A[Linux Mint 21.3] --> B[NVIDIA Graphics Driver]
    A --> C[Vrui 8.0-002]
    C --> D[Kinect 3.10]
    C --> E[SARndbox 2.8]
    D --> E
    B --> E
    E --> F[Projected Visualization]
```

---

## 5. Materials and Equipment

### 5.1 Hardware

| Component | Specification |
|---|---|
| Sandbox enclosure | Custom-built |
| Enclosure length | 48 inches |
| Enclosure width | 32 inches |
| Enclosure depth | 10 inches |
| Depth sensor | Microsoft Kinect v1 |
| Kinect model | 1517 |
| Projector | Epson normal-throw projector |
| Computer | Linux-based laptop |
| Graphics processing | NVIDIA |
| Kinect mount | Custom 3D-printed bracket |
| Overhead structure | Custom-built |
| Terrain material | Sand |
| Calibration target | 120 mm CD/DVD, planned |

### 5.2 Software

| Software | Version | Purpose |
|---|---|---|
| Linux Mint Cinnamon | 21.3 | Operating system |
| NVIDIA Driver | Not recorded | Graphics processing |
| Vrui | 8.0-002 | Visualization framework |
| Kinect | 3.10 | Depth-sensor communication |
| SARndbox | 2.8 | Augmented reality visualization |
| Unity | Evaluated | Alternative development platform |
| TouchDesigner | Evaluated | Alternative visualization platform |

### 5.3 Bill of Materials

The complete material inventory and associated costs
are still being documented.

| Item | Quantity | Status |
|---|---:|---|
| Physical enclosure | 1 | Constructed |
| Overhead mounting structure | 1 | Constructed |
| Microsoft Kinect | 1 | Installed |
| Epson projector | 1 | Installed |
| Computer | 1 | Configured |
| Custom Kinect bracket | 1 | Manufactured |
| Sand | TBD | Initial layer installed |
| Structural materials | TBD | Used |
| Fasteners | TBD | Used |
| Hardware cables | TBD | Connected |

---

## 6. Physical Design and Construction

### 6.1 Enclosure Design

One of the first major physical development stages was
constructing the sandbox enclosure.

The enclosure needed to provide enough surface area for
interactive terrain modeling while containing the sand
and supporting the overall system.

The physical design also needed to accommodate the
operating requirements of the projector and Kinect.

### 6.2 Enclosure Dimensions

| Measurement | Imperial | Metric |
|---|---:|---:|
| Length | 48 in | 121.92 cm |
| Width | 32 in | 81.28 cm |
| Depth | 10 in | 25.40 cm |
| Surface area | 10.67 ft² | 0.991 m² |
| Nominal volume | 8.89 ft³ | 0.252 m³ |

The calculated volume represents the nominal rectangular
enclosure volume rather than the final quantity of sand.

<!-- Insert original enclosure design photograph here -->

### 6.3 Construction of the Box

I constructed the physical enclosure to establish the
foundation of the augmented reality system.

The enclosure provides a defined area for manipulating
sand and creating different terrain elevations.

The construction process required consideration of:

- Overall enclosure dimensions.
- Structural stability.
- Sand containment.
- Available workspace.
- Accessibility for users.
- Hardware positioning.
- Future calibration requirements.

The completed enclosure measures approximately
48 inches long, 32 inches wide, and 10 inches deep.

<!-- Insert construction progress photographs here -->

<!-- Insert completed enclosure photograph here -->

### 6.4 Overhead Mounting Structure

After establishing the physical enclosure, I developed
an overhead mounting structure for the projector
and Kinect sensor.

The mounting structure needed to position both devices
above the sand while maintaining appropriate viewing
angles and sufficient coverage.

Important design considerations included:

- Projector throw distance.
- Kinect field of view.
- Vertical clearance.
- Structural stability.
- Hardware alignment.
- Cable accessibility.
- Maintenance and future adjustments.

The structure was successfully assembled and the
hardware was installed.

However, projector coverage became a significant
challenge during subsequent testing.

<!-- Insert overhead structure photograph here -->

### 6.5 Initial Sand Installation

An initial layer of sand was added to the enclosure
to support preliminary hardware testing and calibration.

The final operating sand depth has not yet been
established.

The final sand level will need to be considered when
establishing the reference plane and completing
projector calibration.

<!-- Insert initial sand installation photograph here -->

---

## 7. CAD and Additive Manufacturing

### 7.1 Custom Kinect Mounting Solution

The Kinect required a mounting solution that could
integrate with the custom overhead structure.

I used CAD and additive manufacturing to develop
a custom Kinect mounting bracket.

The bracket was intended to:

- Secure the Kinect above the sandbox.
- Maintain a consistent sensor orientation.
- Integrate with the overhead structure.
- Reduce unwanted movement during operation.
- Support repeatable depth measurements.

<!-- Insert CAD model screenshot here -->

### 7.2 Manufacturing

The mounting component was manufactured using
3D printing.

This allowed me to create a hardware-specific
mounting solution rather than relying entirely
on existing commercial mounting equipment.

<!-- Insert 3D printing photograph here -->

<!-- Insert completed bracket photograph here -->

### 7.3 Installation and Validation

The Kinect was installed using the custom mounting
solution.

Subsequent testing confirmed that the Kinect could
communicate with the computer and capture the
sandbox environment.

The current sensor position later passed five
depth-coverage tests.

The bracket dimensions, filament specifications,
print settings, and design revision history will
be added as supporting records become available.

---

## 8. Hardware Integration

### 8.1 Microsoft Kinect

The system uses a first-generation Microsoft Kinect,
model 1517.

The Kinect serves as the primary depth-sensing device.

Its responsibilities include:

- Capturing the physical sand surface.
- Measuring relative terrain elevation.
- Providing depth information to the computer.
- Supporting spatial calibration.
- Detecting changes in terrain geometry.

The Kinect was successfully connected to the
Linux operating environment.

<!-- Insert installed Kinect photograph here -->

### 8.2 Epson Projector

An existing Epson normal-throw projector was
integrated into the system.

The projector displays the digital terrain
visualization onto the physical sand.

The initial lens-to-sand distance was approximately
34 inches.

This mounting distance created a significant
projection coverage problem during early testing.

The relationship between projector throw distance
and enclosure dimensions became one of the most
important mechanical design challenges.

<!-- Insert installed projector photograph here -->

### 8.3 Computer Integration

A laptop was configured as the primary processing
system for the AR Sandbox.

The computer is responsible for:

- Communicating with the Kinect.
- Processing depth information.
- Running the visualization software.
- Rendering topographic information.
- Generating simulated water.
- Outputting imagery to the projector.

An NVIDIA graphics driver was installed to support
the graphics-processing environment.

### 8.4 Display Configuration

The display configuration identified the laptop
display and external projector as separate outputs.

| Display | Interface |
|---|---|
| Laptop display | eDP-1 |
| Projector output | DP-3 |
| Projector output resolution | 1920 × 1200 |

Display configuration was investigated using:

```bash
xrandr --query
```

The external display must be configured correctly
before final projector calibration.

---

## 9. Software Development and Installation

### 9.1 Operating System

Linux Mint 21.3 Cinnamon was selected as the
operating system for the current implementation.

The Linux environment provides the foundation
required to install and operate the UC Davis
AR Sandbox software.

The operating system installation process
included storage configuration and graphics
driver setup.

### 9.2 Intel RST Installation Issue

During the Linux installation process, Intel
Rapid Storage Technology presented a compatibility
challenge.

This required investigating the relationship
between the computer's storage configuration
and Linux installation requirements.

The exact troubleshooting steps and firmware
configuration changes have not yet been
documented in this report.

The Linux operating environment was eventually
successfully established.

### 9.3 NVIDIA Graphics Driver

The NVIDIA graphics driver was installed to
support the visualization and rendering
requirements of the system.

Proper graphics support is important because
the AR Sandbox continuously processes depth
information and renders updated terrain imagery.

### 9.4 Vrui Installation

Vrui version 8.0-002 was installed as the
visualization framework.

Vrui provides the underlying environment
required by the Kinect software and SARndbox
application.

### 9.5 Kinect Software Installation

Kinect software version 3.10 was installed to
establish communication with the depth sensor.

The Kinect detection utility was used to
verify communication.

```bash
KinectUtil list
```

The Kinect was successfully detected.

The sensor's RGB and depth information could
subsequently be viewed using:

```bash
RawKinectViewer
```

### 9.6 SARndbox Installation

SARndbox version 2.8 was installed as the
primary augmented reality application.

The software provides the framework for
terrain visualization and interactive
water simulation.

The main application can be launched using:

```bash
./bin/SARndbox
```

Installation of the primary software packages
was completed by September 20, 2026.

Successful installation did not mean that
the entire system was operational.

Hardware positioning, spatial measurements,
and projector calibration remained necessary.

---

## 10. Engineering Failures and Troubleshooting

Failures were an important part of the
development process.

Rather than treating unsuccessful attempts
as wasted work, I used them to identify
limitations and improve the implementation.

### Failure 001 — Initial Software Approach

**Category:** Software development

**Problem:**

Developing the entire system through a custom
Unity implementation would require multiple
complex systems to be developed independently.

These included depth processing, terrain mesh
generation, visualization, water simulation,
and projector calibration.

**Investigation:**

I evaluated Unity and TouchDesigner as
potential development environments.

**Design Change:**

I selected the established UC Davis AR Sandbox
software for the current implementation.

**Lesson Learned:**

Selecting an appropriate existing framework
can reduce unnecessary development complexity
while allowing greater focus on system
integration and physical engineering.

**Status:** Alternative approach selected.

---

### Failure 002 — Linux Installation and Intel RST

**Category:** Operating system installation

**Problem:**

Intel Rapid Storage Technology created a
compatibility issue during Linux installation.

**Investigation:**

The computer's storage configuration and
Linux compatibility requirements were
investigated.

**Result:**

Linux Mint 21.3 was successfully installed.

The exact resolution procedure requires
additional documentation.

**Lesson Learned:**

Hardware and firmware compatibility should
be evaluated before selecting an operating
system for a dedicated engineering system.

**Status:** Installation completed.

---

### Failure 003 — Insufficient Projector Coverage

**Category:** Mechanical and optical integration

**Problem:**

The existing Epson projector could not
initially produce an image large enough
to cover the entire sandbox.

The projector lens was approximately
34 inches above the sand surface.

The initial projected image measured
approximately 19.5 × 11.5 inches.

The sandbox measured 48 × 32 inches.

**Measurements:**

| Parameter | Initial Test | Later Test |
|---|---:|---:|
| Image width | 19.5 in | 23.75 in |
| Image height | 11.5 in | 13.25 in |
| Image area | 224.25 in² | 314.69 in² |
| Sandbox coverage | 14.6% | 20.5% |

The sandbox has a total nominal surface
area of 1,536 square inches.

Both early projection measurements were
significantly smaller than the required
coverage area.

<!-- Insert failed projection photograph here -->

**Investigation:**

I evaluated the relationship between:

- Projector mounting distance.
- Projected image dimensions.
- Projector throw characteristics.
- Sandbox dimensions.
- Hardware mounting limitations.

An estimated throw distance of approximately
82 inches was considered for an image
approximately 57 × 32 inches.

This estimate was not verified as a final
mounting configuration.

**Alternative Solutions Considered:**

- Increasing the projector mounting height.
- Changing the projector position.
- Replacing the existing projector.
- Using a short-throw projector.

**Later Observations:**

Subsequent photographs showed the projected
grid covering the usable sand surface and
extending onto portions of the enclosure walls.

This differed significantly from the earlier
measured projection footprint.

Because the measurements and later visual
observations were not directly consistent,
additional verification is necessary.

Projector replacement and structural height
changes were deferred.

**Lesson Learned:**

Projector throw characteristics should be
evaluated before finalizing the dimensions
of an enclosure and overhead mounting system.

**Status:** Improved coverage observed.
Final verification pending.

---

### Failure 004 — Invalid Kinect Depth Regions

**Category:** Computer vision and depth sensing

**Problem:**

Early Kinect testing revealed significant
regions containing invalid depth information.

These regions prevented immediate confidence
in the sensor's ability to capture the
entire sandbox surface.

**Investigation:**

I examined the Kinect depth output using:

```bash
RawKinectViewer
```

One possible explanation was interference
from the projector.

The projector was turned off to investigate
whether projected light was responsible
for the invalid depth regions.

**Result:**

Turning off the projector did not eliminate
the invalid depth regions during that test.

This indicated that the projector was not
the sole explanation for the observed issue.

Further depth-coverage testing was performed.

The Kinect later passed five coverage tests
in its current mounting position.

**Lesson Learned:**

Hardware interference should be investigated
through controlled testing rather than
assuming the cause of a sensor problem.

**Status:** Coverage tests passed.
Original root cause not conclusively identified.

---

### Failure 005 — Hardware Alignment

**Category:** System integration

**Problem:**

The Kinect and projector have different
fields of view and operate using different
coordinate systems.

Installing both devices above the sandbox
does not automatically establish alignment
between their coverage areas.

**Investigation:**

I evaluated the Kinect's depth coverage
independently of the projector calibration.

Five depth-coverage tests were performed.

**Result:**

All five tests passed.

The Kinect's current position was retained
for continued calibration.

**Lesson Learned:**

Individual hardware components should be
validated before attempting complete
system calibration.

**Status:** Kinect coverage validated.
Projector alignment pending.

---

### Failure 006 — Plane Extraction Tool Interaction

**Category:** Software calibration

**Problem:**

During preliminary calibration, I encountered
difficulty interacting with the plane
extraction tool in RawKinectViewer.

The mouse and tool interaction initially
prevented successful extraction of the
sandbox reference plane.

**Investigation:**

The interaction procedure was investigated
and repeated.

**Result:**

The plane extraction tool eventually
returned numerical measurements.

Multiple measurements were collected
to evaluate consistency.

**Lesson Learned:**

Calibration software can introduce
workflow challenges even when the
underlying hardware is functioning.

**Status:** Plane extraction achieved.

---

### Failure 007 — Invalid RMS Error

**Category:** Numerical calibration

**Problem:**

Although the plane extraction tool returned
plane equations and distance measurements,
the root mean square error was reported as:

```text
-nan
```

NaN represents Not a Number.

This means that the reported error value
cannot be used to establish the accuracy
of the extracted plane.

**Investigation:**

Multiple plane measurements were collected.

The measurements demonstrated relatively
small variation between attempts.

However, the RMS error remained invalid.

Potential explanations include:

- Invalid depth samples.
- Insufficient valid measurement data.
- Numerical instability.
- An issue within the plane extraction process.

These remain possible explanations rather
than confirmed root causes.

**Design Decision:**

I have not treated the extracted plane
as a validated final configuration.

**Lesson Learned:**

Repeatable measurements do not necessarily
establish measurement accuracy.

Calibration results must be evaluated
alongside valid error measurements.

**Status:** Unresolved.

---

### Failure 008 — Final Calibration Delay

**Category:** Project integration

**Problem:**

The combination of projector coverage
limitations, sensor testing, and incomplete
plane validation prevented final calibration.

**Impact:**

The following tasks remain incomplete:

- Final reference-plane validation.
- Three-dimensional corner measurements.
- Final BoxLayout configuration.
- Projector calibration.
- Projector transformation matrix generation.
- Complete functional testing.

**Lesson Learned:**

Mechanical design, hardware positioning,
and software calibration are interconnected.

Changes to one component can require
previous calibration work to be repeated.

**Status:** In progress.

---

## 11. Testing and Calibration

### 11.1 Kinect Detection

The Kinect was successfully detected
by the installed Kinect software.

The RGB and depth camera outputs were
successfully displayed using RawKinectViewer.

| Test | Result |
|---|---|
| Kinect detection | Pass |
| RGB camera output | Pass |
| Depth camera output | Pass |
| Sandbox visibility | Pass |

<!-- Insert Kinect detection screenshot here -->

### 11.2 Depth-Coverage Testing

Five coverage tests were performed to
evaluate the Kinect's current position.

| Test | Result |
|---|---|
| Coverage Test 1 | Pass |
| Coverage Test 2 | Pass |
| Coverage Test 3 | Pass |
| Coverage Test 4 | Pass |
| Coverage Test 5 | Pass |

**Total:** 5 out of 5 tests passed.

These results supported retaining the
current Kinect mounting position.

The detailed acceptance criteria for
each individual test require additional
documentation.

<!-- Insert Kinect depth-coverage screenshot here -->

### 11.3 Reference Plane Extraction

The reference plane establishes the
coordinate system used to interpret
terrain elevation.

Three preliminary plane-distance
measurements were collected.

| Measurement | Recorded Distance |
|---|---:|
| Test 1 | -105.100 cm |
| Test 2 | -105.096 cm |
| Test 3 | -105.232 cm |
| Average | -105.143 cm |

The average absolute plane distance
was approximately 41.39 inches.

The difference between the largest
and smallest absolute measurements
was approximately 1.36 millimeters.

Although the measurements demonstrated
consistency, their accuracy has not
been fully established.

### 11.4 Provisional Plane Equation

The most recently recorded plane
equation was:

```text
(-0.00862865, -0.0394383, 0.999185), -105.232
```

The reported RMS error was:

```text
-nan
```

The equation remains provisional
until the error condition is resolved.

<!-- Insert plane extraction screenshot here -->

### 11.5 Sandbox Corner Measurements

The four sandbox corners must be
measured in the Kinect coordinate system.

These measurements will establish
the physical boundaries used by
the visualization software.

| Corner | X | Y | Z |
|---|---|---|---|
| Corner 1 | Pending | Pending | Pending |
| Corner 2 | Pending | Pending | Pending |
| Corner 3 | Pending | Pending | Pending |
| Corner 4 | Pending | Pending | Pending |

### 11.6 BoxLayout Configuration

The BoxLayout.txt configuration file
defines the reference plane and
sandbox boundaries.

The final configuration has not
yet been established.

The provisional plane equation will
not be treated as final until the
measurement process is validated.

### 11.7 Projector Calibration

Projector calibration establishes
the transformation between the
Kinect coordinate system and the
projector coordinate system.

The planned calibration workflow
uses the CalibrateProjector utility.

```bash
./bin/CalibrateProjector -s 1920 1200
```

The calibration process is expected
to use a 120 mm CD or DVD target
at multiple positions and elevations.

The final command and calibration
procedure will be verified against
the installed software version.

Successful calibration is expected
to produce the projector
transformation matrix.

```text
ProjectorMatrix.dat
```

### 11.8 Final Functional Testing

The following functional tests
will be performed after calibration.

| Test | Status |
|---|---|
| Elevation color accuracy | Pending |
| Contour line accuracy | Pending |
| Projection alignment | Pending |
| Terrain response | Pending |
| Water simulation | Pending |
| System stability | Pending |
| Extended operation | Pending |
| User interaction | Pending |

---

## 12. Development Timeline

### May – June 2026

**Initial Research and Development**

- Began investigating augmented reality systems.
- Researched Kinect depth-sensing technology.
- Explored Unity-based development.
- Investigated real-time terrain generation.
- Evaluated alternative visualization approaches.

### June – September 2026

**Physical Construction and Integration**

- Constructed the physical sandbox.
- Developed the overhead mounting structure.
- Manufactured a custom Kinect bracket.
- Installed the Kinect and projector.
- Added an initial layer of sand.
- Investigated Linux compatibility.

### September 20, 2026

**Software Installation**

- Established the Linux Mint environment.
- Installed NVIDIA graphics support.
- Installed Vrui 8.0-002.
- Installed Kinect 3.10.
- Installed SARndbox 2.8.
- Investigated insufficient projector coverage.

### September 24, 2026

**Hardware Troubleshooting**

- Evaluated projection coverage.
- Observed projected grid coverage.
- Investigated invalid Kinect depth regions.
- Tested Kinect behavior with the projector off.
- Deferred immediate projector replacement.

### September – December 2026

**Continued System Development**

- Continued hardware evaluation.
- Investigated calibration requirements.
- Prepared for reference-plane extraction.

### December 7, 2026

**Preliminary Calibration**

- Completed five Kinect coverage tests.
- Retained the current Kinect mounting position.
- Investigated plane extraction interaction issues.
- Collected three preliminary plane measurements.
- Identified an invalid RMS error.
- Established the remaining calibration requirements.

---

## 13. Current Project Status

**Current Phase:** Hardware validation and calibration.

### Research and Development

- [x] Initial project research
- [x] Kinect technology investigation
- [x] Unity evaluation
- [x] TouchDesigner evaluation
- [x] Final software platform selection

### Mechanical Construction

- [x] Physical sandbox construction
- [x] Overhead mounting structure
- [x] Custom Kinect mounting bracket
- [x] Kinect installation
- [x] Projector installation
- [x] Initial sand installation
- [ ] Final operating sand level

### Software Configuration

- [x] Linux Mint installation
- [x] NVIDIA graphics driver installation
- [x] Vrui installation
- [x] Kinect software installation
- [x] SARndbox installation
- [x] Kinect detection

### Calibration

- [x] Kinect RGB camera testing
- [x] Kinect depth camera testing
- [x] Kinect coverage testing
- [x] Preliminary plane extraction
- [ ] Final plane validation
- [ ] RMS error resolution
- [ ] Final projector coverage verification
- [ ] Sandbox corner measurements
- [ ] BoxLayout configuration
- [ ] Projector calibration
- [ ] Projector matrix generation

### Final Validation

- [ ] Topographic visualization testing
- [ ] Contour line testing
- [ ] Water simulation testing
- [ ] Extended operational testing
- [ ] Educational demonstrations
- [ ] Final documentation

---

## 14. Future Development

The next major objective is to complete
system calibration and establish
reliable operation.

### Phase 1 — Calibration

- Establish the final sand level.
- Resolve the invalid RMS error.
- Validate the reference plane.
- Measure all four sandbox corners.
- Complete the BoxLayout configuration.
- Verify projector coverage.
- Complete projector calibration.

### Phase 2 — Functional Testing

- Verify elevation visualization.
- Test contour line accuracy.
- Test real-time terrain response.
- Evaluate water simulation.
- Test projection alignment.
- Evaluate system stability.

### Phase 3 — System Improvements

Potential improvements include:

- Improved cable management.
- Adjustable hardware mounting solutions.
- Simplified startup procedures.
- Automated application launching.
- Improved maintenance accessibility.
- Additional educational demonstrations.
- Improved documentation.

These improvements will be evaluated
after the core system is operational.

---

## 15. Educational Applications

The completed AR Sandbox is intended
to support interactive STEM education.

### Geography

- Topographic map interpretation.
- Elevation visualization.
- Terrain formation.
- Landscape modeling.

### Environmental Science

- Watershed demonstrations.
- Water drainage.
- Flooding simulations.
- Surface runoff.

### Engineering

- Terrain modeling.
- Infrastructure planning concepts.
- Mechanical design.
- System integration.

### Computer Science

- Computer vision.
- Depth-data processing.
- Real-time visualization.
- Coordinate transformations.
- Augmented reality.
- Human-computer interaction.

### Additive Manufacturing

- Custom component design.
- Hardware prototyping.
- Manufacturing for system integration.

---

## 16. Technical Skills

This project has allowed me to apply
knowledge from multiple technical
disciplines.

| Discipline | Application |
|---|---|
| Mechanical Fabrication | Physical enclosure construction |
| Mechanical Design | Overhead mounting structure |
| CAD | Custom hardware mounting components |
| Additive Manufacturing | Kinect bracket production |
| Computer Hardware | Sensor and projector integration |
| Linux Administration | Operating system configuration |
| Graphics Processing | NVIDIA driver configuration |
| Computer Vision | Kinect depth-data acquisition |
| Augmented Reality | Physical and digital integration |
| Mathematics | Plane equations and spatial measurements |
| Troubleshooting | Hardware and software problem solving |
| Quality Assurance | Repeated testing and validation |
| Technical Documentation | Engineering development records |
| Project Management | Planning and development milestones |

The project demonstrates how these
disciplines can be combined to develop
a functional engineering system.

---

## 17. Lessons Learned

### Mechanical Design and Hardware Selection

The projector coverage issue demonstrated
that physical enclosure dimensions cannot
be considered independently of hardware
operating requirements.

Projector throw distance and Kinect field
of view should be evaluated during the
initial mechanical design process.

### Software Selection

Evaluating Unity, TouchDesigner, and the
UC Davis AR Sandbox framework demonstrated
the importance of selecting software
based on project requirements.

A custom implementation is not always
the most practical solution when an
established framework already provides
the required functionality.

### System Integration

Successfully installing individual
components does not guarantee that
the complete system will function.

Mechanical construction, hardware
positioning, operating system
configuration, and calibration must
work together.

### Troubleshooting

The Kinect depth issue demonstrated
the importance of isolating variables
during testing.

Turning off the projector helped
evaluate one possible explanation
without assuming that it was the
confirmed cause.

### Measurement Validation

The invalid RMS error demonstrated
that numerical output alone does
not establish measurement accuracy.

Repeated measurements are useful,
but their validity must also be
established.

### Engineering Documentation

Documenting unsuccessful attempts
is just as important as documenting
successful implementations.

Failures provide information about
system limitations and help guide
future design decisions.

---

## 18. Conclusion

The Augmented Reality Sandbox has been
one of my most challenging and rewarding
technical projects.

What began as an investigation into
depth sensing and augmented reality
developed into a multidisciplinary
engineering project involving physical
construction, custom fabrication,
computer hardware, Linux, computer
vision, and interactive visualization.

Throughout development, I encountered
challenges that required me to evaluate
different approaches and reconsider
original design decisions.

The physical enclosure has been
constructed, the overhead hardware
has been installed, custom mounting
components have been manufactured,
and the primary software environment
has been established.

The Kinect is operational and has
passed preliminary coverage testing.

The remaining development work focuses
on completing spatial calibration,
validating projection accuracy, and
testing the interactive visualization
and water simulation features.

Although the project is not yet
complete, the development process
has provided valuable experience in
engineering design, system integration,
technical troubleshooting, and
problem-solving.

My goal is to complete a reliable
interactive educational system while
continuing to document the engineering
process behind its development.

---

## 19. References and Acknowledgments

### Original AR Sandbox Project

The current implementation utilizes
the AR Sandbox software developed at
the University of California, Davis.

- [UC Davis AR Sandbox](https://arsandbox.ucdavis.edu/)
- [Vrui VR Toolkit](https://web.cs.ucdavis.edu/~okreylos/ResDev/Vrui/)
- [Linux Mint](https://linuxmint.com/)
- [Unity](https://unity.com/)
- [TouchDesigner](https://derivative.ca/)

This repository documents my physical
construction, custom fabrication,
hardware integration, software
configuration, troubleshooting,
testing, and implementation work.

It does not claim authorship of the
original UC Davis AR Sandbox software.

---

## About the Developer

**Fritznel Serdon**

Computing Technology & Software Development  
Valencia College

My technical interests include:

- Software Development
- Computer-Aided Design
- Additive Manufacturing
- Information Technology
- Computer Vision
- Augmented Reality
- Engineering and Prototyping

---

**Project Status:** In Development

**Documentation Revision:** 1.0

**Last Updated:** December 7, 2026

This document will continue to be updated
as additional development, testing,
calibration, and improvements are completed.
