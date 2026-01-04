# Introduction
Last update: 4 Jan 2026   
This wiki will document the long term goals of this project, which started with the creation of the GitHub repository **_Symbolic-modified-nodal-analysis_**. There are now two related repositories:

1. _Symbolic-Modified-Nodal-Analysis-using-Python_: a GitHub pages HTML book which documents the Python MNA code.
1. _SymMNA_: a repository for the Python module that holds the MNA function.

Repository 1) is the documentation in book form and 2) is the Python module. At some point, repository 1) will be up dated and the old code will be purged. 

## ToDo List

- [x] In Github /backup, delete folder and create new backup folder. Add note.
- [x] Archive current version to Github /backup.
- [x] merge the two transient analysis chapters
- [x] label archived version as old organized book. Revision history needs to annotate this update
- [ ] remove old unused files from the build folder
- [ ] Update and add boost converter chapter
- [x] update quarto.yml and organize new chapters, remove old chapters
- [x] Rewrite index.qmd - the "About" or "Welcome" page
- [x] merge the two Preface versions
- [x] merge and update the two introduction versions 
- [x] merge chapter 32 and chapter 2, MNA History and Theory
- [x] move chapter 4 to the end of chapter 3
- [x] research GitHub Actions – this is a paid service
- [x] added git to \docs folder
- [x] Linking git to GitHub
- [ ] update the list of variables
- [x] test the search feature, which serves as an index.
- [ ] finish the design of the cover
- [x] remove chapter 22 – phasor analysis is repeated
- [x] update change log
- [x] Make a table of schematic element types: RLC, independent and controlled sources, Op Amp, etc.
- [x] Table of Laplace transforms
- [x] Need a plan for keeping and using the odt source files – see folder: odt_source_files
- [x] find old master ToDo list or make new one found here - /home/jeff32/Documents/Quarto_projects/Symbolic-Modified-Nodal-Analysis-using-Python/draft_docs/To Do List.odt
- [x] put this file in the Wiki
- [ ] add chapter summary to chapters, draft a template below
- [x] update Github pages
- [x] update SymMNA example notebook
- [x] update SymMNA readme.md, follow examples for good readme's
- [ ] write a Python script to extract all the schematic file names and find the .asc files and archive to GitHub. Some schematic names might not be exact matches. Reconcile these as part of the effort. Maybe generated a contact sheet. 
- [ ] Write a Python script to make a list of the book's dependencies, (see shutil)
- [ ] Update links to GitHub source code.
# HTML Book
GitHub pages HTML book.
## Chapter Status
A table to keep track of chapter edits and updates.

| Chapter/file name | Status | Notes |
|:---|:---:|:---|
| index.qmd | 1  |  |
| Preface.qmd | 1 |  |
| Introduction.qmd | 1 |  |
| Basic_concepts.qmd | 0 |  |
| Modified_Nodal_Analysis.qmd | 1 |  |
| MNA_with_python.ipynb | 2 |  |
| Resistive_networks.ipynb | 0 | need to clean up notes and comments, remove large blocks of commented text |
| RLC_networks.ipynb | 0 |  |
| Transfer_function.ipynb | 0 |  |
| Transient_analysis.ipynb | 0 |  |
| Mutual_inductance.ipynb | 0 |  |
| Initial_conditions.ipynb | 0 | Still investigating the use of a step function for the inductor's initial conditions since the results don't look correct. |
| Example-problems.qmd | 1 |  |
| Two port parameters.ipynb | 1 |  |
| Thevenin equivalent circuit.ipynb | 1 |  |
| State-variable-filter.ipynb | 1 |  |
| Superposition.ipynb | 1 |  |
| 2nd_order_BRF.ipynb | 1 |  |
| Elliptic-function-LPF.ipynb | 1 |  |
| Bridge-T.ipynb | 1 |  |
| Pi-Filter.ipynb | 1 |  |
| SIDO-low-pass-filter.ipynb | 1 |  |
| Super-node.ipynb | 1 |  |
| Modeling Op Amps.ipynb | 1 |  |
| Op Amp circuits.ipynb | 1 |  |
| Two amplifier RIAA Phono Preamp.ipynb | 2 |  |
| mech-sys.ipynb | 2 |  |
| Klon Centaur part 1.ipynb | 2 |  |
| Klon Centaur part 2v0.ipynb | 2 |  |
| Klon Centaur part 3v1.ipynb | 2 |  |
| Wien bridge oscillator.ipynb | 2 |  |
| Diode Circuit.ipynb | 2 |  |
| Bridged-T-coil_v2.ipynb | 2 |  |
| Validation-tests.qmd | 2 |  |
| test_1.ipynb | 1 |  |
| test_2.ipynb | 1 |  |
| test_3.ipynb | 1 |  |
| test_4.ipynb | 1 |  |
| test_5.ipynb | 1 |  |
| test_6.ipynb | 1 |  |
| test_7.ipynb | 1 |  |
| test_8.ipynb | 0 | See note, some clean up required |
| test_9.ipynb | 1 |  |
| test_10.ipynb | 1 |  |
| test_11.ipynb | 1 |  |
| test_12.ipynb | 1 |  |
| test_13.ipynb | 1 |  |
| test_14.ipynb | 1 |  |
| test_15.ipynb | 1 |  |
| References.qmd | x |  |
| SymMNA_py.qmd | 2 |  |
| Change-log.qmd | 1 |  |
| Google Colab.qmd | 2 |  |
| SMNA_mobile.ipynb | 2 |  |
| EasyEDA_schematic_editor.qmd | 2 |  |
| History_of_Electric_Circuit_Analysis.qmd | 0 |  |
| Quick_ref.qmd | 0 |  |

Status:  a number starting at 0 and increasing to indicate state of maturity. A status of zero would indicate an initial draft, whereas a numbers higher than 1 would indicate one or multiple edit and proofreading passes have taken place.
 
Initial_conditions Notes   

- @Hayt1978 see pages 720 and 721
- @Johnson1978 see pages 
- /home/jeff32/Documents/Solving Electrical Engineering Problems with Python Blog/MNA Problem Circuits/Boost Converter
- /home/jeff32/Documents/Solving Electrical Engineering Problems with Python Blog/MNA Problem Circuits/Initial conditions
- /home/jeff32/Documents/JupyterLab/Node Analysis/MNA_problem_circuits/Boost Converter.ipynb


## Work Flow
The source material is located in:
- JupyterLab notebooks
- odt files
- qmd files

Editing of the source material will touch many of the files as the project matures. Now that the HTML book can be updated with a git commit and push, updates can be incremental. Small incremental updates will have a commit comment that describes the change. Substantial updates will get an entry in the Revision history table and the publish date on the home readme.md page and _quarto.yml will be updated to the push date.  

I probably should render the book at least once a month during the development of the book. This could coincide with additions to the change log table in the appendix. This will keep ToC, chapter index and references up to date. 

### Commit Comments
- Incremental commit: (filename[s])-fix spelling, grammar, code and/or narrative.
- Commits coinciding with Change_log.qmd updates: major-see Change log in Appendix.    

## Chapter Summary
Make the chapter summaries consistent.
- recap
- why this chapter is important
-  Bulleted list of the most important points

## Front Matter
The file _index.qmd_ serves as the Front Matter normally found in a physical book. Quarto generates the table of contents displayed in the left side margin.

There is no Table of Figures or Table of Tables generated by Quarto.

## Updates to change log

See Table B.2 Book Change History in appendix for detailed description of changes.

  


## Editing

Which of these types of editors are needed for a technical book?

- Developmental editing
- Technical editing
- Copy editing
- Proofreading

Writing and publishing a technical book is a rigorous process because you aren't just checking for grammar—you are ensuring technical accuracy and instructional clarity.

To produce a high-quality technical book, you actually need all four types of editors, as they each handle a different layer of the manuscript.

### Developmental Editing

This is the "big picture" phase. A developmental editor looks at the structure, scope, and flow of the book.

- Their Focus: Does the order of chapters make sense? Is the difficulty curve too steep? Are there missing concepts that a reader would need to understand Chapter 5?
- Why it matters: It prevents you from writing 300 pages only to realize the core premise is confusing.

### Technical Editing (Subject Matter Expert)

This is unique to technical publishing. A technical editor (often a peer in the industry) verifies the "truth" of your content.

- Their Focus: Does the code actually run? Are the architectural diagrams correct? Is the advice following current best practices?
- Why it matters: Technical readers are notoriously sensitive to errors. One broken code snippet can ruin the book's credibility.

### Copy Editing

Once the structure and technical facts are solid, the copy editor polishes the prose.

- Their Focus: Grammar, style, tone, and consistency. They ensure you use the same capitalization for "Web site" vs "website" throughout and check that your "Voice" is professional yet accessible.
- Why it matters: It removes distractions, allowing the reader to focus on learning the material rather than tripping over typos.

### Proofreading

This is the final safety net before the book goes to print or digital distribution.

- Their Focus: Catching "orphans" or "widows" (stray lines of text), checking page numbers, ensuring images are aligned with their captions, and spotting any lingering typos missed in previous rounds.
- Why it matters: It’s the last chance to ensure the book looks polished and professional.

### Editing Workflow

| Editor Type | Phase | Primary Goal |
|:---|:---|:---|
| Developmental | Early / Drafting | Logical flow and structure |
| Technical | Mid / Review | Accuracy of code and concepts |
| Copy Editing | Late / Final Polish | Style, grammar, and readability |
| Proofreading | Final | Formatting and "last-look" errors |


# Physical Book
One day, take some of the material contained in the HTML book and create a physical book to publish on Kindle. The HTML book would be rewritten to be an online resource for the physical book. 

# Python MNA Module
The Readme.md file for this Python module has been updated.

