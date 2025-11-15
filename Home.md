# Quicklinks
* [Development Process](https://github.com/MEIOU-and-Taxes/MnT-EU5/wiki/Development-Process)

# Documentation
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
