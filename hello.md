# Stardance 2026 - Hardware Project Repository

Welcome to the **Stardance 2026** repository! This project contains the complete design files for the Hackpad, a custom hardware device built with KiCad for electronics and Fusion 360 for mechanical design.

## 📋 Project Overview

The Stardance 2026 project includes:
- **Hackpad**: A custom PCB-based hardware device with integrated push button controls
- **Hackpad Cover**: A 3D-modeled enclosure/cover for the device

This repository serves as a complete source of truth for the hardware design, allowing collaborators to view, modify, and contribute to the project.

## 📁 Repository Structure

```
Stardance-2026/
├── Hackpad/
│   └── Hackpad/
│       ├── Hackpad.kicad_sch          # Electrical schematic
│       ├── Hackpad.kicad_pcb          # PCB layout & design
│       ├── Hackpad.kicad_pro          # Project configuration
│       ├── fp-lib-table               # Footprint library references
│       ├── sym-lib-table              # Symbol library references
│       └── .history/                  # KiCad automatic backups
├── Hackpad Cover/
│   └── Hackpad Cover.f3d              # 3D mechanical design (Fusion 360)
└── README.md                           # This file
```

## 🛠️ Tools Required

To work with this project, you'll need:

### For Electronics Design:
- **KiCad** (version 10.0 or later) - Free, open-source PCB design software
  - Download: https://www.kicad.org/

### For Mechanical Design:
- **Fusion 360** - CAD software for 3D modeling and mechanical design
  - Download: https://www.autodesk.com/products/fusion-360/

## 🚀 Getting Started

### 1. **Viewing the Schematics**
   - Open `Hackpad/Hackpad/Hackpad.kicad_sch` in KiCad
   - This shows all electrical components and connections

### 2. **Viewing the PCB Layout**
   - Open `Hackpad/Hackpad/Hackpad.kicad_pcb` in KiCad
   - This shows the physical PCB design with traces and components

### 3. **Viewing the 3D Model**
   - Open `Hackpad Cover/Hackpad Cover.f3d` in Fusion 360
   - This shows the mechanical enclosure design

### 4. **Cloning & Contributing**
   ```bash
   git clone https://github.com/devEta10/Stardance-2026.git
   cd Stardance-2026
   ```

## 📦 What's Included

### Electronics (Hackpad)
- **Schematic**: Contains push button switches and integrated components
- **PCB Design**: Board layout with electrical traces and component placement
- **Libraries**: Symbol and footprint libraries for design consistency

### Mechanical (Hackpad Cover)
- **3D Model**: Complete cover/enclosure design in Fusion 360 format
- **Integration**: Designed to work with the PCB assembly

## 🔄 Workflow

1. **Design Updates**: Modify designs in KiCad or Fusion 360
2. **Commit Changes**: Save progress with descriptive commit messages
3. **Push to GitHub**: Share updates with the team
4. **Collaborate**: Use GitHub issues and pull requests for feedback

## 📝 Notes

- KiCad automatically saves local history snapshots in `.history/` folders
- Always test design changes before finalizing
- Keep mechanical and electrical designs in sync
- Reference component datasheets when selecting parts

## 🤝 Contributing

To contribute:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your changes"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## 📞 Support & Issues

For questions or issues, please open a GitHub issue on this repository or contact the project maintainers.

---

**Last Updated**: 2026-07-03  
**Project Lead**: devEta10  
**Repository**: https://github.com/devEta10/Stardance-2026