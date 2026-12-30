# Stash Plugins

Community plugins for [Stash](https://github.com/stashapp/stash), a media organizer for your adult music and video library.

## Installation

### Via Stash Plugin Manager (recommended)

1. In Stash, go to **Settings → Plugins**
2. Click **Add Source**
3. Enter: `https://straightishshooter0.github.io/stash-plugins/main/index.yml`
4. Find the plugin you want in **Available Plugins** and click **Install**

### Manual Installation

1. Download the plugin folder from this repository
2. Copy it to your Stash plugins directory:
   - **Windows:** `%USERPROFILE%\.stash\plugins\`
   - **Linux/macOS:** `~/.stash/plugins/`
3. In Stash, go to **Settings → Plugins** and click **Reload Plugins**

## Available Plugins

### tag-recommender

A Stash plugin that suggests tags while you edit a scene, from association statistics mined **read-only** from your own library. No generative AI: the model is naive Bayes over shrunk conditional frequencies.

**Features:**
- Self-contained: builds its model in your browser (Web Worker)
- No server-side components or external dependencies
- Read-only: never modifies your library
- Fast: ~20-30 seconds to build model for 88k scenes
- Smart suggestions based on co-occurrence, performers, studios, and more

**Source Code:** [straightishshooter0/stash-tag-recommender](https://github.com/straightishshooter0/stash-tag-recommender)

The source repository contains the build process, evaluation scripts, and development history. This repository distributes the built plugin artifacts.

[Full documentation →](plugins/tag-recommender/README.md)

## Development

Each plugin lives in its own directory under `plugins/`. To add a new plugin:

1. Create a new directory: `plugins/your-plugin-name/`
2. Add your plugin manifest: `plugins/your-plugin-name/your-plugin-name.yml`
3. Include all necessary files (JavaScript, CSS, etc.)
4. The build system will automatically package and index it

### Build System

The `build_site.sh` script (used by GitHub Actions) automatically:
- Scans `plugins/` for plugin manifests
- Packages each plugin into a zip file
- Generates `index.yml` with metadata and checksums
- Publishes to GitHub Pages

## Contributing

Contributions welcome! Please ensure:
- Plugins are read-only by default
- No external dependencies or server components
- Clear documentation in each plugin directory
- Follow Stash plugin guidelines

## License

MIT License - see [LICENSE](LICENSE) file for details.

This repository structure and build system is based on [stashapp/plugins-repo-template](https://github.com/stashapp/plugins-repo-template).