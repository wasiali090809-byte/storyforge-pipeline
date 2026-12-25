# StoryForge Pipeline: Programmatic 2D/3D Animation & Storytelling Toolkit

An open-source collection of **Remotion** video compositions, **Blender Python (`bpy`)** automation scripts, and modular reference workflows designed to help independent creators and developers build reproducible, code-driven educational and narrative animations.

---

## Overview

Creating consistent, high-quality animated storytelling videos manually is time-consuming and hard to scale. **StoryForge Pipeline** bridges the gap between programmatic video production and 3D storytelling by providing reusable templates and automation scripts that eliminate repetitive editing tasks.

### Key Features
- **Remotion Video Compositions:** Modular React-based templates for map animations, explainer overlays, kinetic typography, and multi-scene video assembly.
- **Blender Python Automation:** Scripts for automated scene layouts, procedural camera rigs, lighting setups, and batch rendering.
- **Consistent Reference Workflows:** Structured pipelines for maintaining character, environment, and style consistency across scenes (including Blender-to-Unreal Engine handoffs).
- **Creator-Friendly Architecture:** Clean, well-documented code designed to be forked, customized, and extended by other developers and technical artists.

---

## Project Structure

```text
storyforge-pipeline/
├── remotion/               # Modular Remotion compositions & map animation templates
│   ├── src/
│   └── package.json
├── blender-scripts/        # Blender Python (bpy) scripts for cameras, layouts & automation
│   ├── camera_rig.py
│   └── scene_builder.py
├── workflows/              # Reference pipeline guides (Blender -> Unreal Engine / Remotion)
└── README.md
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18+) for Remotion compositions
- **Blender** (v4.0+) for running Python automation scripts
- **Git** for cloning and contributing

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/storyforge-pipeline.git
   cd storyforge-pipeline
   ```

2. **Run Remotion templates:**
   ```bash
   cd remotion
   npm install
   npm start
   ```

3. **Run Blender Python scripts:**
   - Open Blender and switch to the **Scripting** workspace.
   - Load any script from the `blender-scripts/` directory and click **Run Script** (or run headless via `blender --background --python blender-scripts/scene_builder.py`).

---

## Roadmap

- [ ] Expand reusable Remotion map and data-driven storytelling templates
- [ ] Add automated multi-camera rig presets for Blender
- [ ] Improve Blender-to-Unreal Engine export/import automation scripts
- [ ] Add step-by-step documentation and example projects for new contributors

---

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork this repository, open an issue, or submit a pull request to help improve open-source programmatic storytelling tools.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
