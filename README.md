## File Descriptions and Functionality

- **dataCollection.js**:
  - **Purpose**: Manages Sentinel-1 SAR data retrieval and filtering.
  - **Functions**:
    - `getFilteredCollection`: Filters Sentinel-1 ImageCollection by date, bounds (e.g., a point in California), VV polarization, and IW mode.
    - `getDates`: Constructs start/end dates for two time periods based on user-selected years and month.
    - `updateSizeLabels`: Updates UI labels with the size (image count) of filtered collections.
    - `calculateChanges`: Placeholder for change calculations (logic in `main.js`).
  - **Libraries/Algorithms**:
    - **GEE API (`ee`)**: Uses `ee.ImageCollection`, `ee.Filter`, `ee.Geometry` for data filtering.
    - **Algorithm**: Rule-based filtering (no ML).
  - **Use**: Provides filtered SAR data for change detection.

- **uiComponents.js**:
  - **Purpose**: Creates reusable UI elements for user interaction.
  - **Functions**:
    - `createUI`: Builds the main UI panel with dropdowns, labels, and buttons.
    - Helpers: `createYearDropdown`, `createMonthDropdown`, `createSizeLabel`, `createRunButton`, `createClearButton` for UI widgets.
  - **Libraries/Algorithms**:
    - **GEE API (`ui`)**: Uses `ui.Select`, `ui.Label`, `ui.Button` for UI components.
    - **Algorithm**: None (UI setup only).
  - **Use**: Provides interactive interface for inputting years, months, and triggering actions.

- **colorPalettes.js**:
  - **Purpose**: Defines color schemes for map visualizations.
  - **Content**: Exports palettes (`urbanNew`: green, `urbanLost`: red, `waterNew`: lightblue, `waterLost`: purple).
  - **Libraries/Algorithms**: None (static color arrays).
  - **Use**: Supplies colors for visualizing change layers on the map.

- **main.js**:
  - **Purpose**: Core script for orchestrating the application, handling user inputs, performing change detection, and visualizing results.
  - **Functions**:
    - Initializes Sentinel-1 collection and UI panel.
    - `AOIDraw`: Enables rectangle drawing for AOI.
    - `updateCollection`: Filters collections, checks sizes, and triggers change detection.
    - `clearMap`: Clears map layers and drawings.
    - `onAOIDrawn`: Computes AOI area, applies thresholds (-3 dB for urban, -13 dB with MODIS mask for water), detects new/lost areas, calculates areas (sq. km), and adds map layers.
  - **Libraries/Algorithms**:
    - **GEE API**: Uses `ee.ImageCollection`, `ee.Image`, `ee.Geometry`, `Map`, `ui` for data processing, visualization, and UI.
    - **Data**: Sentinel-1 GRD (SAR), MODIS Land Cover (water mask).
    - **Algorithm**: Rule-based thresholding and logical operations (`.gt()`, `.and()`, `.not()`) for change detection; no ML.
  - **Use**: Central hub for processing and displaying results.

- **mapLayers.js**:
  - **Purpose**: Visualizes change detection results on the map.
  - **Functions**:
    - `visualizeResults`: Adds layers for new/lost urban areas using color palettes.
  - **Libraries/Algorithms**:
    - **GEE API**: Uses `Map.addLayer` for visualization.
    - **Algorithm**: None (visualization only).
  - **Use**: Displays processed change data on the map.

- **drawingTools.js**:
  - **Purpose**: Manages AOI drawing on the map.
  - **Functions**:
    - `enableDrawingTool`: Activates rectangle drawing and triggers callback on completion.
    - `clear`: Removes drawing layers.
  - **Libraries/Algorithms**:
    - **GEE API**: Uses `Map.drawingTools` for interactive drawing.
    - **Algorithm**: None (drawing tool management).
  - **Use**: Allows users to define AOI via map interaction.

- **uiLayout.js**:
  - **Purpose**: Configures the UI panel layout.
  - **Functions**:
    - `createLayout`: Arranges UI widgets (dropdowns, labels, buttons) in a vertical panel.
  - **Libraries/Algorithms**:
    - **GEE API**: Uses `ui.Panel` for layout.
    - **Algorithm**: None (UI structuring).
  - **Use**: Organizes UI elements for user interaction.

## Libraries and Algorithms
- **Libraries**:
  - **Google Earth Engine API**:
    - `ee`: For data access (`ee.ImageCollection`, `ee.Image`), filtering (`ee.Filter`), geometry (`ee.Geometry`), and reductions (`reduceRegion`).
    - `ui`: For UI components (`ui.Select`, `ui.Label`, `ui.Button`, `ui.Panel`).
    - `Map`: For visualization (`Map.addLayer`) and drawing (`Map.drawingTools`).
  - **Data Sources**:
    - Sentinel-1 GRD: SAR data for backscatter analysis.
    - MODIS Land Cover: Water mask to refine water detection.
  - **No External Libraries**: All code runs in GEE’s JavaScript environment using internal `require` for modularity.

- **Algorithms**:
  - **Rule-Based Change Detection**: Uses fixed thresholds (-3 dB for urban, -13 dB with MODIS mask for water) and logical operations (AND, NOT) to identify new/lost areas.
  - **Area Calculation**: Sums pixel areas using `ee.Image.pixelArea()` and `reduceRegion`.
  - **No Machine Learning**: Relies on empirical thresholds, not ML models like Random Forest or CNNs, for simplicity and efficiency in GEE.

## How They Work Together
1. **Initialization** (`main.js`):
   - Loads Sentinel-1 data and sets up drawing tools.
   - Uses `uiComponents.js` and `uiLayout.js` to create and arrange the UI panel (year/month dropdowns, buttons, labels).
2. **User Input** (`main.js`, `uiComponents.js`, `uiLayout.js`):
   - User selects years and month via dropdowns, clicks "Run" to trigger `AOIDraw`.
   - `drawingTools.js` enables rectangle drawing for AOI.
3. **Data Processing** (`main.js`, `dataCollection.js`):
   - `updateCollection` in `main.js` uses `getDates` and `getFilteredCollection` from `dataCollection.js` to filter Sentinel-1 data for two periods.
   - Checks collection sizes; if valid, calls `onAOIDrawn`.
4. **Change Detection** (`main.js`):
   - `onAOIDrawn` selects images, applies thresholds, detects new/lost urban and water areas, and calculates areas (sq. km).
   - Uses MODIS water mask for water detection.
5. **Visualization** (`main.js`, `mapLayers.js`, `colorPalettes.js`):
   - Adds layers (original images, new/lost areas) to the map with palettes from `colorPalettes.js`.
   - `mapLayers.js` can be used for additional visualizations.
   - Displays area results in a UI panel.
6. **Reset** (`main.js`, `drawingTools.js`):
   - "Clear geometry" button calls `clearMap` and `clear` to reset layers and drawings.

## Explanation for an Interviewer
This project is a Google Earth Engine application for detecting man-made changes (urban expansion, water body changes) using Sentinel-1 SAR data. It’s modular, with files handling specific tasks: `main.js` orchestrates the workflow, `dataCollection.js` filters SAR data, `uiComponents.js` and `uiLayout.js` create an interactive UI, `drawingTools.js` manages AOI drawing, `mapLayers.js` visualizes results, and `colorPalettes.js` defines map colors. Users select two time periods and draw an AOI, and the app applies rule-based thresholds (-3 dB for urban, -13 dB with MODIS mask for water) to detect changes, calculating areas in sq. km. It uses the GEE API (`ee`, `ui`, `Map`) and Sentinel-1/MODIS data, with no ML, relying on logical operations for simplicity. The modular design ensures scalability, and GEE’s cloud processing handles large datasets efficiently.