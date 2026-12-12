# Altium Component Library

Personal Altium Designer component library used in open hardware projects.

## License

Original materials created by the repository author are licensed
under the CERN Open Hardware Licence Version 2 – Permissive
(CERN-OHL-P-2.0). See [LICENSE.txt](LICENSE.txt).

Third-party assets, including 3D models embedded in Altium library
files, retain their original licenses and notices.
See [ASSET_NOTICES.md](ASSET_NOTICES.md) for details.

## Contents

- Schematic symbols
- PCB footprints
- Embedded 3D models
- Integrated libraries
- Database library

The database library is located in `core_components/`.

## Usage

Clone or download this repository, preserving its directory structure.

Add `core_components/core_components.DbLib` to the available
libraries in Altium Designer and verify the database connection.

Keep `core_components.xlsx` and the `sch/` and `pcb/` directories
together with the `.DbLib` file.

Install the required `.IntLib` files in Altium Designer.
Their `.LibPkg`, `.SchLib`, and `.PcbLib` sources are included
alongside each integrated library.

## Library Rules

- Footprints are created according to manufacturer datasheets.
- Pin numbering follows the original component datasheet.
- 3D models are used when available.

## Disclaimer

This project is provided as-is, without any warranty. The design has not necessarily been certified for safety, EMC, regulatory compliance, or production use.

Anyone manufacturing, modifying, or using this design is responsible for verification, validation, and compliance with applicable laws and standards.
