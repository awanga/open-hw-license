# OHWL Formal Rationale and FAQ

## Overview

The Open Hardware Weak Copyleft License (OHWCL) is intended to fill a gap between:
* software-oriented weak copyleft licenses such as GNU Lesser General Public License and Mozilla Public License,
* and hardware-focused reciprocal licenses such as CERN Open Hardware Licence Version 2.

The License attempts to:
* preserve openness of reusable components
* permit proprietary larger systems
* clarify HDL and hardware integration boundaries
* explicitly address synthesis and generated artifacts
* remain succinct, understandable and commercially usable
* remain compatible in spirit with GPL/LGPL/Apache ecosystems


## Design Goals

### 1. Weak Copyleft

The License applies reciprocity only to the licensed Work itself, and direct modifications to that Work.

The License does not attempt to impose reciprocity on:
* surrounding proprietary systems
* independent modules
* firmware communicating through interfaces
* larger integrated hardware systems

### 2. Hardware-Aware Semantics

Existing software licenses often leave ambiguity around:
* HDL module instantiation
* FPGA synthesis
* generated netlists
* bitstreams
* chip packaging
* and hardware manufacturing

This License explicitly addresses those areas.

### 3. Generated Artifacts Are Not Copylefted

One of the primary goals is to avoid “artifact contagion.”

Examples:
* FPGA bitstreams
* generated netlists
* masks
* parameter-expanded HDL
* elaborated designs
* compiled firmware images
* placed-and-routed outputs
* manufactured devices

These may contain or derive from the Work but are not themselves forced under copyleft solely because they were generated from the Work.

The obligation is instead that modifications to the Work itself must remain open.

This is conceptually similar to how compilers do not impose copyleft on compiled binaries merely because GPL compilers were used.

### 4. Explicit Interface Boundary

The License attempts to define a predictable interoperability boundary.

Communication through:
* buses,
* APIs,
* protocols,
* register maps,
* or HDL interfaces
does not itself create a Modification.

This is intended to reduce uncertainty for:
* SoC integration,
* FPGA systems,
* embedded firmware,
* hardware accelerators,
* chiplets,
* and reusable IP blocks.

### 5. Commercial Compatibility

The License is intentionally designed to permit:
* proprietary firmware,
* proprietary applications,
* proprietary SoCs,
* proprietary board designs,
* proprietary ASICs,
* and proprietary larger systems.

The intent is to allow open, reusable building blocks in commercial and/or proprietary systems while contributing improvements to the community.

## Compatibility Goals

The License is intended to be broadly compatible in philosophy with:
* GNU General Public License
* GNU Lesser General Public License
* Apache License

However, formal compatibility analysis remains incomplete and is an area for review and feedback.

Potential concerns include:
* patent language interaction,
* interpretation of derivative works,
* and handling of generated artifacts.

## Areas Explicitly Out of Scope

The License currently does not attempt to address:
* network copyleft / SaaS use
* anti-tivoization
* ethical restrictions
* export restrictions
* manufacturing obligations
* open PDK requirements
* mandatory documentation disclosure
* patent pool governance

These may be handled separately by projects or future versions.

## Known Weaknesses

### 1. Derivative Work Ambiguity

Hardware copyright law remains less mature than software copyright law in many jurisdictions.

Questions remain around:
* generated HDL
* parameterized modules
* elaborated designs
* synthesized outputs
* mixed proprietary/open designs

The License attempts to minimize ambiguity but cannot eliminate it entirely.

### 2. Potential Evasion Through Interfaces

A party could potentially:
* minimize the open portion
* expose narrow interfaces
* keep substantial logic proprietary

This is an inherent tradeoff in weak copyleft systems - here simplicity is valued over a complicated and difficult to enforce provision around intent.

### 3. OSI Approval Uncertainty

OSI review may focus on:
* whether hardware-specific concepts are sufficiently precise
* whether generated artifact language is enforceable
* whether interoperability boundaries are legally predictable

Community review is requested on these topics.

## Requested Feedback

The authors particularly seek feedback on:
1. Is the definition of “Modification” sufficient?
2. Is the definition of “Generated Artifact” sufficiently precise?
3. HDL and synthesis semantics
4. Patent retaliation scope
5. Is GPL/LGPL compatibility feasible?
6. Treatment of generated netlists and bitstreams
7. ASIC manufacturing implications
8. Whether the interface boundary is sufficiently clear
9. Whether the License is too permissive or too restrictive
10. OSI suitability and SPDX considerations


## Intended Use Cases

The License is intended for projects including:
* reusable FPGA IP,
* reusable HDL libraries,
* embedded firmware components,
* open ASIC blocks,
* bus fabrics,
* peripheral controllers,
* DSP modules,
* reusable verification components,
* reference hardware designs,
* open schematics,
* open board designs,
* and mixed hardware/software platforms.

It is not intended primarily for:
* strongly reciprocal copyleft ecosystems,
* network service copyleft,
* or mandatory-open-hardware business models.
