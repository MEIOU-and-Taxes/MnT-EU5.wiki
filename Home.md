# Quicklinks
* [Mod Vision](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/MEIOU-and-Taxes-for-EU5-%E2%80%90-Mod-Vision)
* [Onboarding Guide](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/Onboarding-%E2%80%90-M&T-for-EU5-Development)
* [Development Process](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/Development-Process)

# Documentation

## RGO substitution rundown

### TLDR;
We replaced RGOs with buildings, its not really balanced yet, but the basics are there and it seems to be working.

We are stopping major changes on this branch to inform the rest of the team and ask for input/feedback. Also this branch has grown very big and the amount of changes is huge. We have arrived at a point where it seems to all work, its not perfect, but the basics are there and we'd like to request your feedback. 

### Why do we want to replace RGOs in the first place?
- There can only be 1 single RGO per location
- RGO cannot have input, which does not respect having a closed-loop economy
- RGO cannot have multiple PMs
### Changelog:
- RGOs are fully replaced by buildings
  - `in_game\events\MnT_rgo_removal.txt`: The event that triggers RGO replacement
  - `in_game\common\scripted_effects\MnT_rgo_removal.txt`: Defines the logic for preparation & replacement of RGOs
  - `in_game\common\building_types\RGO_buildings.txt`: Defines the RGO buildings
  - `in_game\common\script_values\MnT_RGO_removal.txt`: Defines the initial & maximum levels
  - `in_game\common\scripted_triggers\MnT_RGO_substitution.txt`: Defines the locations the RGO-buildings can be spawned in
  - `in_game\common\goods_demand\MnT_building_construction_costs.txt`: Defines the good demands for construction

- Basegame RGO sizes hard-locked to zero by removing all base RGO size
- Added new RGO replacement buildings, localized them, gave them the pictures of the previous RGOs
- Buildings that have similar functionality as RGOs are now merged 
	- e.g. lumbermill (lumber), sand pits (sand), claypits (clay) & fruit orchards (fruit)
- Full replace of Vanilla building_types folder (using filenames overwrite, `replace_path` is broken atm)
- Balance changes done with calculation in excel spreadsheet

#### Spreadsheet
##### PM
- RGO-buildings now produce their full output in their 2nd PM, which now requires some input
- The 1st PM produces a weakened output, and they still require very little input
	- They were initially designed not to require anything, so that they can bootstrap the economy, but:
		- There are errors complaining about profitability and they suggest there is an overflow
			- This overflow results in the PM not working at all (its output does not reach the market)
		- The economy still boostraps even if all PMs have input
- Some RGO-buildings have a 3rd PM, unlocked by an advance
- Some PM inputs can be replaced, e.g. 
	- livestock with horses, for transportation
	- wheat with millet (sturdy grains), for animal feed
##### Config tab
![Config tab](https://i.imgur.com/97QQGm9.png)
- Buildings are assigned categories
- So that the output for multiple buildings can be changed simultaneously by editing cells in the column `Output w/o tools`
- Same logic for `tool consumption`, for the the 2nd PM
##### Goods tab (main)
 ![Goods tab](https://i.imgur.com/ocRqDmE.png)

| Category | Column     | Type    | Description                                                                  |
| -------- | ---------- | ------- | ---------------------------------------------------------------------------- |
|          | Good       | Input   | Good name                                                                    |
|          | Type       | Input   | Good type                                                                    |
|          | Price      | Input   | Default good price                                                           |
|          | Category   | Input   | Type of building, list is in config tab                                      |
| Basic PM | Output     | Formula | First/basic PM output, assigned based on `Category`                          |
| Basic PM | Qty        | Input   | Input quantity of `Basic PM > Good` the first PM takes                       |
| Basic PM | Good       | Input   | Which good the first PM consumes                                             |
| Basic PM | Cost       | Formula | How much the input goods cost                                                |
| Basic PM | Profit     | Formula | Profit of first/basic PM, assuming default good price                        |
| 2nd PM   | $ GOOD $   | Input   | Input quantity for every good for the 2nd PM                                 |
| 2nd PM   | Output     | Input   | Output quantity for 2nd PM                                                   |
| 2nd PM   | Profit     | Formula | Output value - Input cost, assuming default good price                       |
| 2nd PM   | Difference | Formula | Difference in profits between first & second PM, assuming default good price |
- 3rd PM's group of columns are analogous with the 2nd PM's

### Caveats: 
- Because our RGO buildings are buildings, their output is reduced by market access. 
  - To balance this out we increased outputs
    - Setting market access per building is impossible, the only way to circumvent this issue would be set market access to 100% everywhere which creates a plethora of problems
- Every production method of any building needs an input. 
  - If we give output without input in a PM, like Vanilla RGOs have, the profit calc for the PM can overflow, which bricks the entire production method. 
    - That is why we added small inputs everywhere. 
- UI will need a lot of adjustments, but not before we have deemed the current state of the RGO-substitution branch ready to merge. 

## Code generators

### pm_profitability_excel

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/ebc54694-be6f-4fa2-8581-f6966d9be75d" />


This code fetches all goods, all PMs & advances from the game, so that it creates a table of all PMs, with its consumed & produced goods

- if it hasn't been run before, it will generate a config file, `tools\shared\config.ini`, where the game path has to be provided

### rgo_building

This code fetches all *non-produced* goods from the game to generate a text file based on a template text file, where `$GOOD$` is replaced with each good

- if it hasn't been run before, it will generate a config file, `tools\shared\config.ini`, where the game path has to be provided
- prepare template in `tools\generators_from_game_data\generators\rgo_building\input_templates`
- make sure the new text file is encoded as `UTF-8`, without `BOM`
- run `tools/generators_from_game_data/generators/rgo_building/rgo_building.py` with working directory `tools/generators_from_game_data/`
- fetch the generated text file, which shares the name of the template file, from `tools\generators_from_game_data\generators\rgo_building\output`

## Plotter
<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/af1da70f-eda1-4d29-a62f-17b59a4f51b2" />

To allow plotting to have data, logging has to be enabled, by opening the console in the game and running: 
- `event LOGGER_CHARTS.01` - for getting yearly non-country information
- `event LOGGER_CHARTS.05` - for getting yearly country information

In either case, you _will_ get feedback in the `error.log` file that the logging is activated.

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
    - buildings built over time in a region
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
- Press `A` to open data analysis toolkit

- Filter-switch buttons have associated function key hotkeys (e.g. `F1`, `F2`) for quickly setting certain filters.

### Data analysis toolkit
- This is opened from the plotter, by pressing the `Data analysis toolkit` button or pressing the 'A' hotkey
- This has to be run from a generated .csv, as opposed to parsing the logs every time the new window is created, so it is faster this way

#### Export analysis statistics
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6074264e-afff-4675-805d-a663ae08c4c8" />

- Generates a CSV file, listing every logged numeric country variable its minimum, 25th percentile, mean, 75th percentile, maximum and standard deviation
- If the statistics are grouped by a categorical variable (e.g. continent, country_type, government_type), then it will generate an Excel file with a sheet for every state of categorical variable

#### Correlation matrix
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/50d3a4c8-2a16-49c1-ada4-57e6f32bfd1b" />

- Gets the correlation relationship between every pair of numeric logged country variable, where positive values mean the two variables tend to grow/decrease together and negative means they tend to have an opposite effect on each other. The absolute variable determines the correlation strength:
  - `> ±0.7` -> strong/high
  - between `±0.5` and `±0.7` -> moderate
  - between `±0.3` and `±0.5` -> weak/low
  - close to `0` -> no correlation

#### Top correlation pairs
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/26799ea7-99a6-40cb-b7be-287564020f3a" />

- Finds the strongest relationships between country variables from the logs
The number of top pairs to find can be configured

## Script Profiler
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/b3920b03-e858-4346-911b-d62d26306f48" />

Script Profiler is an in-game debugging tool to analyze the performance characteristics of scripts. It can be opened using console command `Script.Profiling.Gui` in debug-mode. 

The most useful information that profiler provides includes the total execution time, execution time on the slowest thread, and times of invocations for scripts elements such as on_actions, event triggers and effects, script_value calculation. By clicking on it, you can go into the call stack of items listed in the `Callers` and `Callees` sections. 

It's noteworthy that the profiler can analyze much, but not the entirety of the scripts. Specifically, things like auto-modifiers and many scripted guis might not show up in the profiler. Those have to be analyzed by doing manual timings.

### General advice
- The most useful mode is the default `Total time (inclusive)`, which shows the total execution time across all threads including the scripts that are called by the current thread. This means, for example, that an on_actions block that contains multiple events will combine the time spent on every event into their total execution time. This can be used to quickly see the most performance intensive sections of the code easily. Then, you can use `Total time (exclusive)` to see the impact of particular script lines.
- I find that it's often useful to calculate the ratio between script's execution time to the total captured time rather than looking at the raw values.
- Doing a controlled profiling run in observe mode, zoomed into a sea tile with no ui element in sight, matching the game's state with the profiler's on/off button, and disabling auto-save usually gives you pretty consistent results.
- We can analyze whether a script is being parallelized by looking at its `Total time` and `Bottleneck time`. If they are the same, that means the script is run single-threadedly.

### Some observations
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/89f5fca8-9172-49b1-a56a-6263ba1e765c" />

- Iterators (such as `every_location_in_the_world`) are generally executed in a single thread.

<img width="900" height="350" alt="image" src="https://github.com/user-attachments/assets/954e0db6-3050-44a1-b5d0-715ee0537567" />

- The code inside `effect` blocks (including inside `on_action`) is generally run in a serial manner.

<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/551f11a3-ff2d-4cd4-b7af-93878c8b0136" />

- Events in `on_action` blocks are generally triggered and executed in a parallel manner. It might be preferable to change a huge iterator over the world into monthly country pulses, provided that there's no strict requirement for code execution order, and that the effects are performance intensive enough to justify the overhead of event calling.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/cbc14204-f5ae-4f07-abf6-fecd297fd89e" />

- Conditions in triggers and `if` blocks are evaluated from top to bottom, and the evaluation has short-circuiting, meaning that a false condition will skip all subsequent condition checks. This can occasionally be useful if the condition checks are expensive, where putting conditions that might more frequently fail first will reduce the number of such expensive checks.

<img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/03f2ec41-7612-4257-81e8-da63688c1f8d" />

- `script_value` seems to be recalculated whenever it's accessed. This explains why alliance related scripts are some of the most performance intensive parts of vanilla scripts. If a complex script value is going to be used later in a script block, it's usually better to cache them in variables.

