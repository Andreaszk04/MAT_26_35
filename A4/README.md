# A4 – Exterior wall GWP tool
### About the tool
Every building project has to assess the environmental impact of the materials it uses, and since BR18 introduced limit values for GWP, this assessment is also a regulatory requirement. Today an LCA is often a time-consuming, separate task. Quantities and material specifications are taken manually from drawings or models and entered into LCA software, which is why the assessment is often done late in the project, when the material choices are already locked.

The aim of the tool is to make LCA easier and faster. It calculates the GWP directly from the IFC model, so the environmental impact of the material choices can be assessed continuously throughout the design, instead of once at the end.

In short, the tool combines two sources of information:
- **A spreadsheet** with environmental data (GWP per m³ over 50 years) for general material classes, based on generic EPD data.
- **The IFC model**, which holds the actual quantities (layer thickness, length, height, volume) and material specifications of the building.

The tool connects the two by sorting the material names from the model into the material classes in the spreadsheet. The GWP is then calculated as volume × GWP factor for each material, summed for the building and checked against BR18.

Because the environmental data is kept in a separate spreadsheet, the tool is not limited to exterior walls or to the current material classes. The same method could assess the GWP of the whole project, provided that:
1. EPD data for the relevant materials is collected in the spreadsheet, and
2. the material names in the IFC model can be matched to the classes in the spreadsheet, either through consistent naming or by extending the filter rules.

This makes the tool scalable: the more EPD data is added and the more consistent the material naming in the model, the larger a share of the building's GWP the tool can assess.

### Description of the tool
The tool calculates the global warming potential (GWP) of all **exterior walls** in an IFC
model over a 50-year period and compares it with the BR18 limit values.

| Step | File | What it does |
| --- | --- | --- |
| CAPT | `capt.py` | Finds walls with `Pset_WallCommon.IsExternal = True`, reads each material layer and calculates its volume `V = thickness × length × height` |
| CONN | `conn.py` | Sorts the IFC material names into general material classes (composite → insulation → other materials) and attaches the GWP factor from `Input/GWP_General_materials.xlsx` |
| CALC | `calc.py` | GWP per class = volume × GWP factor; total GWP divided by floor area and 50 years |
| CHEK | `chek.py` | Compares kg CO2e/m²/year with the BR18 limit values |
| COMM | `comm.py` | Report: GWP, BR18 check, GWP per material, materials not included |

`exterior_wall_gwp/src/main.py` contains the callable function `analyse(model)`, which runs
the steps in this order. Another tool can reuse it:

```python
from exterior_wall_gwp.src.main import analyse
result = analyse(model)               # asks for the floor area
result = analyse(model, area=1250.0)  # or give it directly
```

### Folder structure

```text
A4/
  README.md                   this report
  CHANGELOG.md                dated changes
  requirements.txt            Python packages
  settings.py                 MODEL_PATH – path to your local IFC
  runall.py                   runs the analysis and saves the result
  exterior_wall_gwp.ids       IDS: what the model must contain
  exterior_wall_gwp/
    src/
      main.py                 analyse(model)
      capt.py conn.py calc.py chek.py comm.py
      Input/GWP_General_materials.xlsx
    results/run-.../result.json
  tests/
    test_exterior_wall_gwp.py
```

### Instructions to run the tool
1. Install the packages (once):
   ```bash
   python -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt        # macOS / Linux
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt   # Windows
   ```
2. Set the path to your IFC model in `settings.py`, e.g. `MODEL_PATH = r"C:\Models\building.ifc"`.
   The IFC model is **not** part of the repository.
3. Run from the `A4` folder:
   ```bash
   python runall.py
   ```
4. Enter the floor area of the building when asked.
5. The report is printed in the terminal, and all results are saved in
   `exterior_wall_gwp/results/run-<time>/result.json`.

Run the tests: `python -m unittest discover -s tests`

BPMN-diagram
![A2e](/A2/A2e_exterior_wall_gwp_tool.svg)  

## Advanced Building Design

### Design stage (A, B, C or D)
Stage B and C. The tool needs exterior walls with material layers and thicknesses, which are first modelled when the design is developed. At the same time, material choices can still be changed in these stages. The tool can then be run again each time the design changes, to follow the GWP through the project.

### Which subjects might use it?
- **Sustainability / LCA (materials consultant):** comparing material options and documenting compliance with BR18.
- **Architecture:** choosing façade and wall build-ups with a lower GWP.
- **Structural engineering:** seeing the climate impact of load-bearing materials such as concrete, steel and timber.
- **Project management / client:** using the report as a basis for decisions.

### What information is required in the model?
Checked by `exterior_wall_gwp.ids`:
- every `IfcWall` has `Pset_WallCommon.IsExternal` (walls without it are left out),
- exterior walls have an `IfcMaterialLayerSet` with named materials and layer thicknesses
  (or a single `IfcMaterial`),
- exterior walls have `Qto_WallBaseQuantities.Length` and `Height`
  (if missing, the tool uses the wall geometry instead).

The floor area of the building is entered by the user when the tool runs.
