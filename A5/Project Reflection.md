## Group 35

# A5 – Project Reflection

**Focus area:** Materials / LCA

**Group members:**
- Krists Sturmanis (s253191)
- Frederik Teisen (s245345)
- Andreas Espensen (s264040)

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

In A2 we each placed ourselves at level 2. We had used BIM as modellers in previous courses and jobs (Revit, AutoCAD), but only through the software. We had never looked at a model as data. By the end of the course we see ourselves as self learners. We can open an IFC model with IfcOpenShell, find the information we need in property sets, quantity sets and material layer sets, and build a tool that turns that information into an answer to a design question.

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

To make LCA a continuous part of the design instead of a separate task at the end. A tool like ours can be run every time the model changes and can show early which material choices influence the GWP.

---

## Our process of developing the tutorial/tool (group)

**Did the process of the course enable us to answer or define questions we might need later?**
Yes, mainly by defining questions rather than answering them. The course showed us where the real problems are when combining BIM and LCA: missing or inconsistent model information, the mapping between model materials and EPD data, and the choice of method. Questions such as *"how much of a building's GWP can be calculated automatically from the model, and how reliable is it?"* are relevant. Broader questions on the tradoffs when implementing openBIM into a workflow are also relevant, such as *"how do we handle strict modelling requirements, when evaluating the functionality and time saving aspects of a tool"*.

**Would we have preferred to have been given less choice in the use cases?**

It depends, more guidance early on and clearer structures for the course would have helped. Choosing our own claim from the reports made the tool feel meaningful, because it answered a question from a real design project. At the same time, it took a long time to narrow the scope. We started with GWP, U-value and cost for the whole thing (A2) and ended with GWP of exterior walls only (A4). A better understanding of the structure and data integrated in IFC and the models from the begining(A3), would have made the concept development simpler and less complicated. Examples of well-scoped use cases from earlier years would have helped us to reach that scope faster. 

**Was the number of tools ok – should there be more or less?**

The number was reasonable. Python with IfcOpenShell was the core of our work. BPMN helped us to plan the tool, and IDS was a good way to state what the model must contain. GitHub and Markdown took some time to get used to, but were useful for working together. We used Blender/Bonsai and Speckle the least, and would rather have spent that time on IfcOpenShell and on how to structure a tool. Clearer guidelines for A4, including the starter template, earlier in the course would have saved us from restructuring later in the process.

---

## Summary of the feedback we received on our tutorial/tool (group)

**Feedback from our peers**

We were told that our inclusion of IDS and BCF were good. Furthermore they seemed pleased with our structure and concept.

**Did the tool address the use case we identified?**

Partially. The claim we chose from report 2608 is that new materials will be selected by the lowest GWP while still satisfying the other roles. Our tool calculates the GWP of the exterior walls directly from the IFC model, shows which materials contribute most, lists the materials it could not include, and compares the result with the BR18 limit values. This gives the materials consultant the basis for that decision.

The tool does not yet compare alternative materials or "reuse versus replace" scenarios, which is what the claim is ultimately about. Since the environmental data is kept in a separate spreadsheet of material classes, the natural next step is to let the user swap a material class (e.g. a different insulation or brick) and compare the GWP of the alternatives.

**What stage does the tool work in Advanced Building Design?**

Stage B and C. The tool needs exterior walls with material layers and thicknesses, which are first modelled when the design is developed. At the same time, material choices can still be changed in these stages, and the tool can be run again each time the design changes.

---

## Our future for advanced use of OpenBIM (individual)

### Krists Sturmanis (s253191)

**Am I likely to use OpenBIM tools in my thesis?**

My MSc is in Sustainable Energy Systems, so my thesis will most likely focus on energy systems rather than on BIM itself. However, if it involves buildings – for example their energy demand or embodied carbon – I would consider using IfcOpenShell to take data directly from building models instead of entering it by hand.

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

Yes. When I worked as a junior engineering consultant, I used Revit and AutoCAD, and a lot of time went into transferring information between models, documents and calculations by hand. This course showed me that much of this can be automated when the model is treated as open data. With LCA now a legal requirement in Denmark, I expect tools that calculate GWP directly from the model to become a normal part of design projects.

### Frederik (s245345)

**Am I likely to use OpenBIM tools in my thesis?**

I think it depends on a lot of factors. Personally I think that, OpenBIM provides a universal and collaborative way of thinking and structuring theory, tools and knowledge within different aspects of the building industry. Essentially I think this means, that regardless of the chosen topic for my thesis, it is important to have a focus collaborativity and accesibility. 

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

In A3 we tried to communicate the structural concepts of communication and standardization within OpenBIM. I personally think that OpenBIM provides great tools and ways of working independently across focus areas, while effectively being able to reach goals as a team. Therefore I think that I am very likely to use OpenBIM in my professional life.

### Andreas (s264040)

**Am I likely to use OpenBIM tools in my thesis?**

Yes, I hope so. I am hoping to write my thesis about absolute sustainability in the built environment in Denmark. Ideally the thesis turns into a 'tool' of sorts that can help the sustainability engineer to make informed decisions, that benefits the planet and its citizens. To develope the tool, I think I need to make it 'openBIM', so everyone in the building industry who might find it useful, can access it.

**Am I likely to use OpenBIM tools in my professional life in the next 10 years?**

Yes, I hope so. Generally, I do think there is a consensus within the building industry that we should be moving towards more openBIM workflows - at least on paper. It is difficult to say where the building industry will be in 10 years, but I do believe that openBIM and IFC will become a more integral part of how we design, construct and manage buildings. Personally, I would also like to work more with the restoration and transformation of existing buildings, as I believe this will become a more common than constructing new buildings from the ground up. I also think that many of the buildings we are constructing today are, in my opinion, not particularly good and don't necessarily reflect our current needs, let alone those of future generations. If we can make building information more accessible through openBIM, I believe we can learn a lot from the existing buildings - both what has worked well and what hasn't. This will hopefully make us able to make even better buildings. 

## Wrap up (individual)

### Krists Sturmanis

Before this course my experience with BIM was mainly from the modelling side. I had used Revit and AutoCAD when working as a junior engineering consultant, and I knew Python from my MSc courses, but I had never combined the two. I had worked *in* models, but never really worked *with* the information inside them. So for me, the biggest change in this course was starting to see the model as a database rather than a drawing.

In **A1** and **A2**, I found it interesting how much information can be extracted from an IFC model with just a few lines of Python. Choosing our claim from report 2608 was harder than expected, since many of the claims in the reports were broad and difficult to check with the data actually available in the models. The BPMN diagrams helped a lot, as they forced us to think about where in the design process a GWP check actually belongs and what steps the tool would need.

In **A3** we wrote a tutorial on the IFC data structure. Having to explain classes, property sets and quantity sets to others made me realise that I did not understand them as well as I thought. In hindsight, this was probably the assignment where I learned the most about IFC itself, and it turned out to be exactly the knowledge we needed when developing the tool.

**A4** was the most demanding part for me. The calculation itself was not the hard part, it is basically volume times a GWP factor. The difficult part was making the model data usable: matching free-text material names to material classes, handling different units within the same model, and discovering walls that were marked as external but clearly were not. It was also a lesson in scoping, since our tool went through several versions before we landed on the GWP of the exterior walls. Restructuring the code into the course template at the end was frustrating at the time, but it taught me how to make a tool that someone else can actually run and reuse.

To wrap up, my main takeaway is that a BIM-based analysis is only as good as the information in the model. The code can be correct, and the result can still be wrong if the model is not. I think this is something the industry still struggles with, and something I will bring with me into future projects, both if I am the one writing a tool, and if I am the one delivering the model that someone else's tool depends on.

### Frederik

From the beginning I had a pretty good idea of the theory surrounding IFC and OpenBIM, and also practical experience in modelling in Blender with IFC (I have had the OpenBIM course). What I think I was missing, was experience with the collaborative elements of OpenBIM.

A1 and A2 were fairly straightforward since I already had experience in analysing and working with IFC-models in blender. Prior project work also made the interpretation of project-reports manageable.

A3 was more of a challenge. The structure of the assignment was hard to understand, and choosing a topic was confusing. I think we ended up with a respectable tutorial on more broad themes, than a specific tutorial on a tool.

A4 was at it's core fairly well defined. The actual challenge lied in the scoping process. It was initially challenging to fathom all implications and requirements of different tool concepts. Eventually I think we managed and narrowed the idea down to a useful and efficient tool. 

To wrap things up I think, that I have learned that structure of learning processes are important. Freedom within learning can be engaging and 
a good way to learn by doing. But at it's core I think it requires a common and basic understanding of concepts and processes, that can enable and facilitate a deeper understanding and and work within and around themes and problems.

### Andreas

Reflecions on the course in general: Coming into this course, I had some good experince with IFC, BIM and OpenBIM - which I think was helpful. I kind of already knew what, atleast some of the problems with BIM are, and how to accomidate them. I think this was also a key element in the course (with the BoxBuild for example), but i think this could maybe also be more explicit. I think the key to this problem is to use an openBIM workfolw, but Im still unsure how to actually impliment it in my future work life. I think most people in the building industry are aware of this, but I think maybe there should be more emphasis on how to minimize the 'implimintation gap'. That being said, I still I learned a lot and got more experince with openBIM. 

In **A1** and **A2**, we/ I learned how to extract data from IFC models using Python. I found this to be a fun exercise, which I also think is very useful in practice. I also think BPMN was a good way of illustrating what we wanted to develop in our code and which claims we wanted to check. It made it easier to assess what actually needed to be included in the code and to understand the different steps involved. Furthermore, I think it was good that the emphasis was on the information within the model rather than on the model itself. To me, the 3D-visual of a BIM model is more of a visual and geometrical tool rather than an informative one.

In **A3** we reflected on a concept we have learned during class, that might be useful for the next semester of students to know. We chose IFC, IDM and BCF, as we thought theese are some good concepts to know before starting the course. This was for me more of a 'learning how to teach' assignment more than it was a technical assignment. I think it is a vital skill to be able to explain a concept or something you have laerned, but it also felt a bit disconnected from the other assignments. Initially we thought we were suppose to explain the idea behind our tool.

In **A4**, we developed the tool itself - which I wthin turned out pretty well. I think the main 'issue' in this assignment wasn't the code itself, but limit oneself in regards to what the tool should be able to do with the available time. Of course, there is some trial and error to get the code to function, but overall i think we made a tool that is able to do what we hoped it would. Somethin we were discussing about the tool was teh usefulness of it. I think it is important to consider whether the tool provides real value and how it could be used in practice. Does it solve an actual problem, or is it mainly an interesting technical exercise? I think this is important to consider when developing tools like this.

Finally, I think we made a useful tool and we learned a lot along the way. It was interesting to see the guest lectures and how they work with BIM and opeenBIM in practices. Also, I think we discorvered that modelling issues are a hugh problem for tools like this to be resourceful. I think a tool that could actually asses all the modeling issues should be a priority, before extracting and using the information. 
