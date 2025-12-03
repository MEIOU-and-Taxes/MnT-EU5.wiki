# Quicklinks
* [Development Process](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/Development-Process)

# Documentation
## Plotter
<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/af1da70f-eda1-4d29-a62f-17b59a4f51b2" />

To allow plotting to have data, logging has to be enabled, by opening the console in the game and running: 
`event LOGGER_CHARTS.01`. You _will_ get feedback in the `error.log` file that the logging is activated.

When satisfied with the data, run `MT_grapher.py` & follow the short instructions (assigning in file `config.ini` the path to the log folder)

The plot can have a time filter, a region filter or others.

There are 2 types of charts, based on the selected filters:
- If a year is selected, then there will be plotted a bar chart.
- Otherwise, it will be a line chart.

Tooltip is displayed, showing the 20 closest lines to the cursor (it wouldn't fit in the tooltip otherwise)
Hovered line is thickened for emphasis

It comes with predefined filter buttons, for quickly switching between sets of filters for the current plot. They can be personalized in the `key_configs.json` file.

Hotkeys:
- When chart table is closed (e.g. when the app is started), the number hotkeys (e.g. 1, 2, 3) can be pressed any time to switch between charts.
  - Press 1 to jump to **building types by region** plot. You can see 
    - built buildings in a certain year in all regions, 
    - certain building built over time in all regions or 
    - buldings built over time in a region
  - Press 2 to jump to **goods prices by region** plot. You can see 
    - the prices of different goods in a certain year, 
    - the price of a good over time in all regions or 
    - the evolution of prices of different goods in a region
  - Press 3 to jump to **market statistics** plot, where you can track a certain property of markets over time:
    - Burgher imports & exports
    - Food
    - Food price
    - Food stockpile (%)
    - Food max stockpile
    - Monthly food (balance)
    - Merchant capacity
    - Total value added
  - Press 4 to jump to **population by region** plot. Can check:
    - population over time in all regions or in a specific region
  - Press 5 to jump to **road type by region** plot. Can track: 
    - regional coverage over time for a certain type of road or 
    - coverage for every type of road in a specific region


- Press `` ` `` (backquote) to open table of the 3 charts with their corresponding hotkey
- Press `Tab` to quickly jump between UI elements
- When combobox is selected, can press `up`/ `down` to quickly navigate between filters (e.g. time, regions, goods, building types, markets)
- Can press right-click on combobox to reset filter
- Press `F` for full-screen
- Press `Shift+S` to reload the data (to keep the app open & have the data updated as you play the game)
- Press `Ctrl+S` to export the data (to prevent it from getting overwritten, if it is in the default logs folder)

- Filter-switch buttons have associated function key hotkeys (e.g. `F1`, `F2`) for quickly setting certain filters.

## Development roadmap graph
### View & edit
The graph is a .graphml file, designed to be edited with the [yEd Graph Editor desktop app](https://www.yworks.com/products/yed/download) or [yEd Live web app](https://www.yworks.com/yed-live/).
### Compare
#### Steps to enable command 'git diff-roadmap':
1. Get https://github.com/Dev2150/graphml-yed-diff-tool
2. ABSOLUTE_PATH = the absolute path to 'graphml-yed-diff-tool\ **main.py**'
3. Make sure the separator is '/', not '\\'
4. Add to the file MnT-EU5/.git/config & replace ABSOLUTE_PATH:
- `[alias]
    diff-roadmap = "!sh -c 'py "ABSOLUTE_PATH" \"$@\" -- \"MEIOUandTaxes/Documentation/Development roadmap.graphml\"' -"`
- Example:
  - `[alias]
    diff-roadmap = "!sh -c 'py "C:/graphml-yed-diff-tool/main.py" \"$@\" -- \"MEIOUandTaxes/Documentation/Development roadmap.graphml\"' -"`
5. Make sure debugging is disabled: 
- Set environment variable DEBUG_GRAPHML_DIFF=0
6. If you want debugging to be enabled, 
- run 'pip install pydevd-pycharm' & set DEBUG_GRAPHML_DIFF=1
#### Usage examples:
- git diff-roadmap
- git diff-roadmap HEAD~3
- git diff-roadmap HEAD1 HEAD3
- git diff-roadmap a1b2c3d 9f8e7d6
