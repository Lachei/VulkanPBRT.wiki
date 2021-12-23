VulkanPBRT accepts the following command line options:
* `--config`: Path to a configuration json file; see config.json.template for an example.
* `--log`: If used, `std::cout` and `std::cerr` are redirected to `out_log.txt` and `err_log.txt`.
* `-i`: Path of the scene/object file to be loaded.
* `-f`: Number of frames to be rendered. If this option is not used, there is no limit on the number of rendered frames.
* `--fly`: Enable fly navigation mode.

In the following options "format" means that the filename should be a c-style format string with a single `%d` where the frame number will be inserted (eg: `"folder/depth_%d.exr"`).
* `--exportDepth`: Filename format of exported depth EXR images.
* `--exportPosition`: Filename format of exported position EXR images.
* `--exportNormal`: Filename format of exported normal EXR images
* `--exportAlbedo`: Filename format of exported albedo EXR images
* `--exportMaterial`: Filename format of exported material EXR images.
* `--exportIllumination`: Filename format of exported final render EXR images.
