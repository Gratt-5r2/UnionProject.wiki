[← Home](https://github.com/Gratt-5r2/UnionProject/wiki)

The virtual file disk system (VDFS) is a file manager which organizes files and accelerates reading speed. This system works with a `.vdf` (`.mod`) file volumes. VDF volumes are different by priority. Priority in the VDFS is a timestamp specified by the developer. Higher time = higher priority.

If the `.dll` has a **version** - priority will be defined by `.dll` version (not a `.vdf` timestamp). This allow to use a distributable (helper) plugins in your volume without being afraid that the highest priority volume will have an outdated version of the same distributable library.

Union VDFS has two additional directories to publish some volumes:
- `Gothic\Data\Plugins\` - this directory intended for publication `.vdf` volumes with `.dll` plugins.
- `Gothic\Data\Patches\` - reserved for Ninja or special plugins with fixes. You can use this directory if the specifics of your project fit the 'patch' definition.

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Plugin-packaging) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Zipped-VDF-and-optimization)