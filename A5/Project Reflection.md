## Group 35

# A5 – Project Reflection

**Focus area:** Materials / LCA

**Group members:**
- Krists Sturmanis (✏️ sXXXXXX)
- ✏️ Name (sXXXXXX)
- ✏️ Name (sXXXXXX)

This reflection ties together the work of the course:

| Assignment | Outcome | Link |
| --- | --- | --- |
| A2 – Use case | Claim from report 2608 (new materials should be chosen by lowest GWP), BPMN diagrams of the current process and of our tool | [A2](../A2/README.md) |
| A3 – Tutorial | Tutorial on the IFC data structure (classes, types, properties, quantities) and openBIM workflows (IDS, BCF), with a notebook of IfcOpenShell commands | [A3](../A3/IFC-Classification-Tutorial.md) |
| A4 – Tool | Exterior wall GWP tool (CAPT → CONN → CALC → CHEK → COMM) in the course starter structure, with an IDS for the required model information | [A4](../A4/README.md) |
| A5 – Reflection | This document | – |

---

## Our learning experience for the concept we focused on (group)

<img width="612" alt="BIM levels" src="https://github.com/timmcginley/41934/assets/3524250/76aa9086-ad7b-45d7-849d-ed4cfa3ae6de" />

**Our level at the beginning and at the end of the course**

In A2 we each placed ourselves at level 2. We had used BIM as modellers in previous courses and jobs (Revit, AutoCAD), but only through the authoring software. We had never looked at a model as data. By the end of the course we see ourselves one level higher ✏️ *(check the level name in the figure)*. We can open an IFC model with IfcOpenShell, find the information we need in property sets, quantity sets and material layer sets, and build a tool that turns that information into an answer to a design question.

**What we learned**

- **IFC is a data structure, not just a 3D model.** Writing the A3 tutorial forced us to understand classes, types, property sets and quantity sets well enough to explain them to others. This was the foundation for the tool in A4.
- **The model is only as good as its data.** Our tool depends on `Pset_WallCommon.IsExternal`, and we found walls such as gypsum linings and an acoustic ceiling marked as external. Our IDS showed that 21 of 863 exterior walls had no length and height in their quantities. A script cannot correct information that was never modelled correctly.
- **Connecting material names to environmental data is the hardest step.** IFC material names are free text ("Structure, Wood Joist/Rafter Layer, Batt Insulation", "Damp-proofing"), while EPD data is organised in standard material classes. Our filter chain in CONN works, but it needs careful ordering and is sensitive to naming.
- **Units matter.** The same model stores lengths in millimetres and volumes in cubic metres, and a wrong conversion silently gives results that are off by orders of magnitude.
- **LCA according to BR18** has its own method. This includes which life cycle modules are counted, how material lifetimes and replacements are handled, and that the limit values (7.5 and 8.0 kg CO2e/m²/year) apply to the whole building, not to a single building part.

**What we still need to learn**

- The LCA method in more depth: replacements during the reference period (module B4), lifetimes from the BUILD lifetime table, and how biogenic carbon in wood is counted at the end of life.
- Automatic and reliable mapping of materials, e.g. through classification systems or linked data (bSDD), instead of keyword rules.
- How to handle non-homogeneous layers, openings and elements without layer sets in the quantity take-off.
- Using the results back in the model, e.g. colouring walls by GWP in Bonsai/Blender, so that designers can see the impact directly.

**How we might use OpenBIM in the future**

To make LCA a continuous part of the design instead of a separate task at the end. A tool like ours can be run every time the model changes and can show early which material choices drive the GWP.

---

## Our process of developing the tutorial (group)

**Did the process of the course enable us to answer or define questions we might need later for our thesis?**

Yes, mainly by defining questions rather than answering them. The course showed us where the real problems are when combining BIM and LCA: missing or inconsistent model information, the mapping between model materials and EPD data, and the choice of method. Questions such as *"how much of a building's GWP can be calculated automatically from the model, and how reliable is it?"* are relevant for a thesis in sustainable buildings or energy systems.

**Would we have preferred to have been given less choice in the use cases?**

✏️ *Agree in the group – draft:* No, but more guidance early on would have helped. Choosing our own claim from the reports made the tool feel meaningful, because it answered a question from a real design project. At the same time, it took a long time to narrow the scope. We started with GWP, U-value and cost for the whole envelope (A2) and ended with GWP of exterior walls only (A4). Examples of well-scoped use cases from earlier years would have helped us to reach that scope faster.

**Was the number of tools ok – should there be more or less?**

✏️ *Agree in the group – draft:* The number was reasonable. Python with IfcOpenShell was the core of our work. BPMN helped us to plan the tool, and IDS was a good way to state what the model must contain. GitHub and Markdown took some time to get used to, but were useful for working together. We used Blender/Bonsai and Speckle the least, and would rather have spent that time on IfcOpenShell and on how to structure a tool. Clearer guidelines for A4 – including the starter template – earlier in the course would have saved us from restructuring our code late in the process.

---

## Summary of the feedback we received on our tutorial (group)

**Feedback from our peers**

✏️ *Add the feedback you actually received at the presentation, e.g.:*
1. ✏️ …
2. ✏️ …
3. ✏️ …

**Did the tool address the use case we identified?**

Partly. The claim we chose from report 2608 is that new materials will be selected by the lowest GWP while still satisfying the other roles. Our tool calculates the GWP of the exterior walls directly from the IFC model, shows which materials contribute most, lists the materials it could not include, and compares the result with the BR18 limit values. This gives the materials consultant the basis for that decision.

The tool does not yet compare alternative materials or "reuse versus replace" scenarios, which is what the claim is ultimately about. Since the environmental data is kept in a separate spreadsheet of material classes, the natural next step is to let the user swap a material class (e.g. a different insulation or brick) and compare the GWP of the alternatives.

**What stage does the tool work in Advanced Building Design?**

Stage B and C. The tool needs exterior walls with material layers and thicknesses, which are first modelled when the design is developed. At the same time, material choices can still be changed in these stages, and the tool can be run again each time the design changes.

---

## Our future for advanced use of OpenBIM (individual)

### Krists Sturmanis

✏️ *Draft – rewrite in your own words.*

**Am I likely to use OpenBIM tools in my thesis?**

My MSc is in Sustainable Energy Systems, so my thesis will most likely focus on energy systems rather than on BIM itself. ✏️ *Adjust to your thesis plans.* However, if it involves buildings – for example their energy demand or embodied carbon – I would consider using IfcOpenShell to take data directly from building models instead of entering it by hand.

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

Yes. When I worked as a junior engineering consultant, I used Revit and AutoCAD, and a lot of time went into transferring information between models, documents and calculations by hand. This course showed me that much of this can be automated when the model is treated as open data. With LCA now a legal requirement in Denmark, I expect tools that calculate GWP directly from the model to become a normal part of design projects.

### ✏️ Name (sXXXXXX)

**Am I likely to use OpenBIM tools in my thesis?**

✏️

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

✏️

### ✏️ Name (sXXXXXX)

**Am I likely to use OpenBIM tools in my thesis?**

✏️

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

✏️

---

## Wrap up (individual)

### Krists Sturmanis

✏️ *Draft – rewrite in your own words.*

I came into the course with experience in BIM from the modelling side: Revit and AutoCAD from my work on infrastructure projects, and Python from my MSc courses. What was new was combining the two.

In **A1 and A2** I learned to see the building model as data, and we found our claim in report 2608: that new materials should be chosen by their GWP. Drawing the BPMN diagrams made us think about where in the process such a check actually belongs.

In **A3** we wrote a tutorial on the IFC data structure. Explaining classes, property sets and quantity sets to others was the point where I really understood how the information is organised – and it was exactly what we needed later for the tool.

**A4** was the most demanding part. Our first versions included roofs and floors, U-values and alternative insulation, and we gradually narrowed the tool down to the GWP of the exterior walls. Most of the work was not the calculation itself, but making the model data usable: matching material names, handling units, and finding walls that were wrongly marked as external. Restructuring the code into the course template also taught me how to make a tool that someone else can run and reuse.

In **A5**, looking back, my main takeaway is that the quality of a BIM-based analysis depends more on the information in the model than on the code. That is something I will bring with me into future projects, whether as the one writing the tool or the one delivering the model.

### ✏️ Name (sXXXXXX)

✏️

### ✏️ Name (sXXXXXX)

✏️
