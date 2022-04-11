Your product can be considered completed and high-quality if it assembled with the rules described below.

You must:
1. Place your `.dll` to the `Gothic\System\Autorun\` directory. This directory guarantees that your plugin will be started with the Engine. All plugins in the Autorun directories are sorted automatically by dependencies.
2. Pack you `.dll` plugin and all resources in the `.vdf` volume.
    - If you create a standalone plugin, use the `Gothic\Data\Plugins\` directory to place your volume.
    - If you create a plugin for some modification, place `.dll` and all resources in the `.mod` file of this modification. You can use one of exists `.mod` volumes, or use an individual `.mod` volume.

// TODO