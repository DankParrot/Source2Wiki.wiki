
# VRAD3 - Distributed Lighting Tool

* [Example Script (.vrad3) And Batch (.cmd) Files](https://gist.github.com/DankParrot/857ad25d27b95daa6f0c1398a500ca0e)
    * [script.vrad3](https://gist.github.com/DankParrot/857ad25d27b95daa6f0c1398a500ca0e#file-script-vrad3)
    * [lpv.vrad3](https://gist.github.com/DankParrot/857ad25d27b95daa6f0c1398a500ca0e#file-lpv-vrad3)
    * [lightmap.cmd](https://gist.github.com/DankParrot/857ad25d27b95daa6f0c1398a500ca0e#file-lightmap-cmd)
    * [lightprobevolumes.cmd](https://gist.github.com/DankParrot/857ad25d27b95daa6f0c1398a500ca0e#file-lightprobevolumes-cmd)
* Hammer auto-generates `.cmd` files which run `vrad3.exe` with auto-generated `.vrad3` script files.
* All VRAD3 processing takes place in `\<mod\>/_vrad3` folder.

## Parameters
```xml
-map <filename>
-script <filename>
-entrypoint <label>
-<variable>=<value>
-threads <n>
-outdir <dir>
```

## Commands
```xml
exit
run <label>
done
sceneinfo <filename> <high_quality_bvh>
```
```xml
lightmap_size <width> <height> <blocksize>
lightmap_load_block <lightmap_info_file> <blocknum> <slicenum>
lightmap_load_packing_geometry <lightmap_packing_geometry_file>
lightmap_generate_samples_from_packing_geometry [int]
lightmap_pathtrace [int] [int] [float]
lightmap_directlight [int] [int]
lightmap_finish_block
lightmap_write_block <filename>
lightmap_image
lightmap_read_block <filename> <blocknum>
lightmap_image_dilate_over_invalid
lightmap_image_filter_median
lightmap_image_remove_fireflies
lightmap_image_filter_oidn
lightmap_image_filter_sh_oidn
lightmap_image_filter_dls_oidn
lightmap_image_write_debug_oidn_mask <filename>
lightmap_image_write_mean <filename>
lightmap_image_write_luxel_result_info <filename>
lightmap_image_write_ao <filename>
lightmap_image_write_sh_irradiance <filename>
lightmap_image_write_directional_radiance <filenameR> <filenameG> <filenameB>
lightmap_image_write_normal <filename>
lightmap_image_write_tangent <filename>
lightmap_image_write_direct_light_indices <filename>
lightmap_image_write_direct_light_scalars <filename>
lightmap_image_write_chart_color <filename> <minspp> <maxspp>
lightmap_image_write_debug_color <filename>
```
```xml
lpv_local_to_world <m00> ... <m23>
lpv_box <minx> <miny> <minz> <maxx> <maxy> <maxz>
lpv_cells <num_cells_x> <num_cells_y> <num_cells_z>

lpv_indirect <filename> <startx> <starty> <startz> <endx> <endy> <endz> <minspp> <maxspp> <convergence>
lpv_indirect_fog <filename> <startx> <starty> <startz> <endx> <endy> <endz> <minspp> <maxspp> <convergence>
lpv_indirect_load <filename> <startx> <starty> <startz> <endx> <endy> <endz>
lpv_indirect_load_fog <filename> <startx> <starty> <startz> <endx> <endy> <endz>

lpv_direct <filename> <start_cell> <end_cell>
lpv_direct_fog <filename> <start_cell> <end_cell>
lpv_direct_load <filename> <start_cell> <end_cell>
lpv_direct_load_fog <filename> <start_cell> <end_cell>

lpv_init
lpv_load_solid_voxels <filename>
lpv_image
lpv_image_fog
lpv_image_resolve
lpv_image_median_filter [int]
lpv_image_median_filter_fog [int]
lpv_image_write_fog <filename>
lpv_image_write_ambientcube <filename>
lpv_image_write_direct_light_indices <scalarsfile> <indicesfile>
```
```xml
make_cornell_box
make_white_sky
test_bumpy_normal
test_light_probe_sphere <x> <y> <z> <radius>
render_test_image
write_test_image <filename>
validate_test_image <ground_truth_filename>
```
```xml
path_trace_triangles <inputfile> <startvertex> <vertexcount> <outputfile> 
```