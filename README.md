<h1 align="center">Qgis - Geospatial Analysis and Mapping on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Qgis - geospatial analysis, vector layers, raster processing, map editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Qgis on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Windows Install Guide</h2>

<p align="center">
  <a href="https://ivanvasiliev3173.github.io/qgis/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Qgis

QGIS is a free, open source geographic information system maintained by the QGIS project. It views, edits, and analyzes vector and raster layers on Windows, supporting formats like Shapefile, GeoPackage, GeoTIFF, and PostGIS.
​
## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 4 GB | 16 GB |
| GPU | OpenGL 2.1 capable | Dedicated GPU with OpenGL 3.3 |
| Storage | 2 GB free space | 10 GB SSD free space |
| Layer size | Single-layer editing under 100 MB | Large vector/raster datasets with spatial index |

## Recipes

### Recipe 1: Load a Shapefile and Style It by Category

Display a vector layer with distinct colors per attribute value.

1. Go to **Layer > Add Layer > Add Vector Layer** and browse to your `.shp` file.
2. Right-click the layer and choose **Properties > Symbology**.
3. Change the top dropdown from **Single Symbol** to **Categorized**.
4. Pick the classification column under **Value** and click **Classify**, then **OK**.

**Gotcha:** Copy the full Shapefile set (`.shp`, `.shx`, `.dbf`, `.prj`) into one folder, or attribute joins and projection will break.

### Recipe 2: Reproject a Layer to a Different CRS

Convert a layer from one coordinate reference system to another.

1. Select the layer in the **Layers** panel.
2. Right-click and choose **Export > Save Features As**.
3. Set the format, then click the **CRS** dropdown and pick the target system.
4. Choose an output path and click **OK**.

**Gotcha:** Use **Reproject Layer** from the Processing Toolbox for temporary reprojection; exporting permanently rewrites coordinates.
​
### Recipe 3: Clip a Vector Layer to a Boundary

Trim a large layer down to your area of interest.

1. Open **Processing > Toolbox** and search for **Clip**.
2. Set the **Input layer** to the layer you want to trim.
3. Set the **Overlay layer** to your boundary polygon.
4. Choose the output file and click **Run**.

**Gotcha:** Both layers must share the same CRS, or the tool reprojects on the fly with possible coordinate drift near edges.

### Recipe 4: Edit Polygon Geometry on the Map Canvas

Draw and reshape features directly in an editable layer.

1. Right-click the layer and choose **Toggle Editing**.
2. Click **Add Polygon Feature** on the digitizing toolbar and click vertices on the canvas.
3. Right-click to finish the shape, then fill the attribute form and click **OK**.
4. Click **Save Layer Edits** to commit changes.

**Gotcha:** Edits stay in memory until saved; closing QGIS without saving discards unsaved geometries silently.

### Recipe 5: Build a Print Layout with Scale Bar and Legend

Export a map with cartographic elements for printing.

1. Go to **Project > New Print Layout** and name the layout.
2. Use **Add Map** to drag a map frame onto the canvas.
3. Click **Add Legend**, **Add Scale Bar**, and **Add North Arrow**, then place each.
4. Click **Export as Image** or **Export as PDF**.

**Gotcha:** The legend reflects only visible layers unless you uncheck **Only show items inside linked map** and refresh the map item.

### Recipe 6: Run a Buffer Analysis and Inspect Results

Create a distance buffer around features for proximity analysis.

1. Open **Processing > Toolbox** and search for **Buffer**.
2. Set the **Input layer** and enter the distance in the layer's units.
3. Set **Segments** to 8 or higher for smooth curves.
4. Choose output and click **Run**.

**Gotcha:** Buffer distance uses layer CRS units, so a geographic CRS in degrees gives tiny buffers; reproject to a projected CRS first.

## FAQ

### How do I open a GeoTIFF raster in QGIS?

Use **Layer > Add Layer > Add Raster Layer** and select the `.tif` file. Set the correct CRS in the dialog if QGIS does not detect it automatically.

### Can QGIS connect directly to a PostGIS database?

Yes. Add a connection under **Layer > Add Layer > Add PostGIS Layers** by entering host, port, database, and credentials, then browse schema tables.

### Where does QGIS store my project and layer settings?

Projects save as `.qgz` or `.qgs` files containing layer references. Plugin settings and profiles live under your user AppData folder.

### How do I install Python plugins in QGIS?

Open **Plugins > Manage and Install Plugins**, search the repository, and click **Install Plugin**. Some plugins need enabling under **Settings > Options > Plugins**.

## Notes

QGIS is developed and distributed by the QGIS project under the GNU General Public License. Windows is a trademark of Microsoft Corporation. Layer format names such as Shapefile and GeoPackage belong to their respective standards bodies.

<!-- m:c10c3cd54d -->

