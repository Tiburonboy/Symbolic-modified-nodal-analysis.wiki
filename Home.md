# Introduction
Last update; 31 Dec 2025   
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
- [ ] write some code to find the book dependencies and links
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

# HTML Book
GitHub pages HTML book.
## Chapter Status

| Chapter | Draft Status |
|:---|:---|
| index.qmd | done | 
| Preface.qmd | done | 
| Introduction.qmd | done | 
| Basic_concepts.qmd | done | 
| Modified_Nodal_Analysis.qmd | done | 
| MNA_with_python.ipynb | done for now, but need to update narrative and summary | 
| resistive_networks.ipynb | done for now, but need to update narrative and summary | 
| RLC_networks.ipynb | done for now, but need to update narrative and summary | 
| Transfer_function.ipynb | done for now, but need to update narrative and summary | 
| Transient_analysis.ipynb | done for now, but need to update narrative and summary | 
| Mutual_inductance.ipynb | update narrative and summary | 
| Initial_conditions.ipynb | update narrative and summary | 
| Example problems | review all | 

: {tbl-colwidths="[20,80]"}

"done" means ready to commit a new version of the book.

| Chapter/file name | Status | Notes |
|:---|:---:|:---|
| index.qmd |  |  |
| Preface.qmd |  |  |
| Introduction.qmd |  |  |
| Basic_concepts.qmd |  |  |
| Modified_Nodal_Analysis.qmd |  |  |
| MNA_with_python.ipynb |  |  |
| Resistive_networks.ipynb |  |  |
| RLC_networks.ipynb |  |  |
| Transfer_function.ipynb |  |  |
| Transient_analysis.ipynb |  |  |
| Mutual_inductance.ipynb |  |  |
| Initial_conditions.ipynb |  |  |
| Example-problems.qmd |  |  |
| Two port parameters.ipynb |  |  |
| Thevenin equivalent circuit.ipynb |  |  |
| State-variable-filter.ipynb |  |  |
| Superposition.ipynb |  |  |
| 2nd_order_BRF.ipynb |  |  |
| Elliptic-function-LPF.ipynb |  |  |
| Bridge-T.ipynb |  |  |
| Pi-Filter.ipynb |  |  |
| SIDO-low-pass-filter.ipynb |  |  |
| Super-node.ipynb |  |  |
| Modeling Op Amps.ipynb |  |  |
| Op Amp circuits.ipynb |  |  |
| Two amplifier RIAA Phono Preamp.ipynb |  |  |
| mech-sys.ipynb |  |  |
| Klon Centaur part 1.ipynb |  |  |
| Klon Centaur part 2v0.ipynb |  |  |
| Klon Centaur part 3v1.ipynb |  |  |
| Wien bridge oscillator.ipynb |  |  |
| Diode Circuit.ipynb |  |  |
| Bridged-T-coil_v2.ipynb |  |  |
| Validation-tests.qmd |  |  |
| test_1.ipynb |  |  |
| test_2.ipynb |  |  |
| test_3.ipynb |  |  |
| test_4.ipynb |  |  |
| test_5.ipynb |  |  |
| test_6.ipynb |  |  |
| test_7.ipynb |  |  |
| test_8.ipynb |  |  |
| test_9.ipynb |  |  |
| test_10.ipynb |  |  |
| test_11.ipynb |  |  |
| test_12.ipynb |  |  |
| test_13.ipynb |  |  |
| test_14.ipynb |  |  |
| test_15.ipynb |  |  |
| References.qmd |  |  |
| SymMNA_py.qmd |  |  |
| Change-log.qmd |  |  |
| Google Colab.qmd |  |  |
| SMNA_mobile.ipynb |  |  |
| EasyEDA_schematic_editor.qmd |  |  |
| History_of_Electric_Circuit_Analysis.qmd |  |  |
| Quick_ref.qmd |  |  |

## Work Flow
The source material is located in:
- JupyterLab notebooks
- odt files
- qmd files

Editing of the source material will touch many of the files as the project matures. Now that the HTML book can be updated with a git commit and push, updates can be incremental. Small incremental updates will have a commit comment that describes the change. Substantial updates will get an entry in the Revision history table and the publish date on the home readme.md page and _quarto.yml will be updated to the push date.  

I probably should render the book at least once a month. This will keep ToC, chapter index and references up to date. 

### Commit Comments
- Incremental updates commit comment: incremental-fix spelling, grammar and narrative.
- Commits coinciding with Change_log.qmd updates: major-see Appendix Change log chapter.    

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

  

<br><br>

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

<!--

**Would you like me to help you create a checklist for a technical review or help you draft a "Style Guide" for your specific book project?**


To help you get started, I’ve put together a **Technical Review Checklist**. This is what you would hand to a Subject Matter Expert (SME) to ensure your technical content is bulletproof before it reaches a general editor.

---

### ## Technical Review Checklist

**Goal:** Verify accuracy, safety, and functionality.

* **Code & Syntax:** Does every code snippet run without errors in the specified environment?
* **Version Accuracy:** Are the software versions, libraries, or API calls up to date (e.g., Python 3.12 vs. 3.8)?
* **Security:** Are there any "anti-patterns" or security vulnerabilities (e.g., hardcoded API keys, SQL injection risks)?
* **Completeness:** Are there any "magic steps" where the author skipped a setup instruction that the reader needs?
* **Visual Alignment:** Do the screenshots and diagrams match the current UI of the software being discussed?
* **Terminology:** Is the technical jargon used correctly and consistently?

---

### ## Drafting Your Style Guide

A Style Guide ensures your book feels professional and cohesive. Even if you are the only writer, you should decide on these "Micro-Rules" early to avoid massive cleanup later.

#### **1. Code Formatting**

* **Inline code:** Use `monospaced font` for variable names or file paths (e.g., `app.py`).
* **Code Blocks:** Will you use line numbers? Will you use **bold text** to highlight specific changes in a snippet?
* **Comments:** Should code comments be full sentences or fragments?

#### **2. Tone and Voice**

* **Perspective:** Are you using "I" (Personal), "We" (Tutorial-style), or "You" (Instructional)?
* **Difficulty:** Should you define basic terms (e.g., "What is an API?"), or assume the reader is an expert?

#### **3. Text Conventions**

* **UI Actions:** Use **Bold** for buttons (e.g., Click **Submit**).
* **Keyboard Shortcuts:** Use Title Case with plus signs (e.g., **Ctrl + Alt + Delete**).
* **Lists:** Should bullet points end with periods or be fragments?

---

### ## Next Steps

To make this more concrete for your project, I can help you draft a specific section of your guide.

**Would you like me to generate a "Sample Chapter Template" that includes these styles, or should we focus on writing a formal "Call for Technical Reviewers" to help you find SMEs?**


Since you said "yes" to both, I’ve put together a two-part package for you: a **Sample Chapter Template** to keep your writing consistent, and a **Recruitment Pitch** to find the right technical reviewers.

---

### Part 1: Sample Chapter Template

Copy and paste this into your word processor to use as a structural guide.

> ## Chapter [X]: [Title]
> 
> 
> ### **Chapter Overview**
> 
> 
> *A brief 2-3 sentence summary of what the reader will build or learn.*
> ### **Prerequisites**
> 
> 
> * List software versions (e.g., Node.js v20.x).
> * List required prior knowledge.
> 
> 
> ### **[Section 1: The Concept]**
> 
> 
> *Explain the "Why" before the "How." Use diagrams here if possible.*
> ### **[Section 2: Implementation]**
> 
> 
> * **The Task:** "We will now configure the `database.yml` file."
> * **Code Block:**
> ```python
> # Ensure you replace 'your_password' with your actual secret
> def connect_db():
>     connection = "active"
>     return connection
> 
> ```
> 
> 
> * **Analysis:** Explain the key lines of the code above.
> 
> 
> ### **Summary & Key Takeaways**
> 
> 
> * Bulleted list of the most important points.
> 
> 

---

### Part 2: "Call for Technical Reviewers" (SME Outreach)

Use this template when reaching out to peers or experts on LinkedIn, X (Twitter), or internal company Slack channels.

> **Subject:** Technical Reviewer Request: [Book Title/Topic]
> **Hi [Name],**
> I am currently writing a technical book on **[Topic]** and am looking for a Subject Matter Expert to provide a technical review of the manuscript.
> Given your expertise in **[Expert's Specific Skill]**, I’d love to get your eyes on the technical accuracy of the code and concepts in **[Chapter X or the full book]**.
> **What I’m looking for:**
> * Verification that code snippets run as expected.
> * Feedback on technical clarity and best practices.
> * Highlighting any outdated libraries or security risks.
> 
> 
> **Timeline:** I would need feedback by **[Date]**.
> **In exchange:** I will include you in the **Acknowledgments** section of the book and provide you with a **[digital/physical copy]** upon release (and a coffee/lunch on me!).
> Are you interested and available for this?
> Best,
> [Your Name]

---

### One final tip for your "Style Guide":

If you haven't already, decide on your **Case Convention** for headers. Most technical books use **Title Case** (The Quick Brown Fox) for Level 1 headers and **Sentence case** (The quick brown fox) for Level 2 and 3 headers to help the reader distinguish between sections visually.

**Would you like me to help you brainstorm a table of contents for your book based on your specific topic?**

Building a table of contents for **Electrical Circuit Analysis** requires a logical progression: starting with the fundamental physics of electricity, moving into steady-state DC, and finally tackling the "math-heavy" AC and frequency domains.

Here is a comprehensive structure designed for a textbook or a deep-dive technical guide.

---

### ## Table of Contents: Mastering Circuit Analysis

#### **Part I: The Foundations**

* **Chapter 1: Basic Concepts**
* Systems of Units and Notation
* Charge, Current, Voltage, and Power
* Passive vs. Active Elements


* **Chapter 2: Basic Laws**
* Ohm’s Law and Resistance
* Nodes, Branches, and Loops
* Kirchhoff’s Current Law (KCL) and Voltage Law (KVL)
* Series and Parallel Resistors
* Wye-Delta () Transformations



#### **Part II: Analysis Techniques (DC Circuits)**

* **Chapter 3: Systematic Analysis Methods**
* Nodal Analysis (The Node-Voltage Method)
* Mesh Analysis (The Mesh-Current Method)


* **Chapter 4: Circuit Theorems**
* Linearity and Superposition
* Thévenin’s Theorem
* Norton’s Theorem
* Maximum Power Transfer



#### **Part III: Energy Storage & Transient Response**

* **Chapter 5: Capacitors and Inductors**
* Energy Storage Mechanisms
* Series and Parallel Combinations
* Integrator and Differentiator Circuits


* **Chapter 6: First-Order Circuits (RC and RL)**
* The Source-Free Response
* Step Response and Time Constants ()


* **Chapter 7: Second-Order Circuits (RLC)**
* The Characteristic Equation
* Overdamped, Underdamped, and Critically Damped Responses



#### **Part IV: AC Circuit Analysis**

* **Chapter 8: Sinusoids and Phasors**
* Sinusoidal Steady-State
* The Phasor Concept and Complex Numbers
* Impedance and Admittance


* **Chapter 9: AC Power Analysis**
* Instantaneous vs. Average Power
* Apparent Power and Complex Power
* The Power Factor and Correction Techniques


* **Chapter 10: Magnetically Coupled Circuits**
* Mutual Inductance
* Ideal Transformers



#### **Part V: Advanced Frequency Domain Analysis**

* **Chapter 11: Frequency Response**
* Transfer Functions
* Bode Plots and Resonant Circuits
* Passive Filters (Low-pass, High-pass, Band-pass)


* **Chapter 12: The Laplace Transform in Circuit Analysis**
* Circuit Element Models in the -Domain
* Solving Complex Integrodifferential Equations



---

### ## Formatting Tip for Your Style Guide

In a book like this, math is the primary language. You will want to define a specific style for variables:

* **Italics** for variables: , , .
* **Bold** for Phasors or Vectors: **V**, **I**.
* **Subscripts** for specific components: , .

**Would you like me to help you write a "Technical Style Guide" specifically for the mathematical notation and LaTeX standards in this book?**

Yes  write a "Technical Style Guide" specifically for the mathematical notation and LaTeX standards in this book

This **Technical Style Guide** focuses on ensuring mathematical consistency throughout your book. In electrical engineering, notation can often become ambiguous (e.g., using  vs. ), so establishing these standards now will save you and your editors hundreds of hours during the copy-editing phase.

---

### ## Mathematical Notation Standards

#### **1. Core Variables (The IEEE Standard)**

* **Time-domain variables:** Use lowercase italics (, , ).
* **DC or RMS values:** Use uppercase italics (, , ).
* **Phasors & Complex quantities:** Use **Bold Uppercase** (, ) or uppercase italics with a bar (). *Recommendation: Use bold uppercase for modern technical books.*
* **Impedance and Admittance:** Use uppercase italics (, ).

#### **2. Units and Constants**

* **Units:** Always use Roman (upright) font, never italics. Provide a small space between the number and the unit (e.g., , not ).
* **The Imaginary Unit:** In electrical engineering, use **** to avoid confusion with current (). It should be italicized ().
* **Subscripts:**
* Use italics if the subscript is a variable ( for input voltage).
* Use Roman if the subscript is a label ( for Thévenin voltage or  for equivalent resistance).



---

### ## LaTeX Implementation Guide

To maintain uniformity, define a "Pre-amble" of commands. This ensures that if you decide to change a symbol later, you only have to change it in one place.

#### **1. Recommended Custom Commands**

Add these to your LaTeX header:

```latex
% Units
\newcommand{\ohm}{\Omega}
\newcommand{\mhz}{\text{ MHz}}

% Complex Numbers
\newcommand{\imag}{\textit{j}} 

% Vectors/Phasors
\newcommand{\phasor}[1]{\mathbf{#1}}

% Standard Labels
\newcommand{\vth}{V_{\text{th}}}
\newcommand{\req}{R_{\text{eq}}}

```

#### **2. Environment Standards**

* **Inline Math:** Use `$ ... $` for variables within a sentence (e.g., "where  is the voltage").
* **Displayed Equations:** Use `\begin{equation} ... \end{equation}` for numbered formulas that you will reference later.
* **Large Fractions:** Always use `\dfrac{a}{b}` rather than `\frac{a}{b}` for complex impedance equations to ensure the text remains legible.

---

### ## Visual Notation Style Guide

| Element | Notation | LaTeX Example |
| --- | --- | --- |
| **Resistance** |  | `$R$` |
| **Inductance** |  | `$L$` |
| **Capacitance** |  | `$C$` |
| **Angular Freq.** |  | `$\omega$` |
| **Phase Angle** |  or  | `$\phi$` |
| **Phasor Voltage** |  | `\mathbf{V}` |
| **Euler’s Form** |  | `$e^{j\omega t}$` |

---

### ## Reviewer Instruction

When you send chapters to your **Technical Editors**, include a "Notation Cheat Sheet" based on this guide. Tell them:

> *"Please flag any instance where  is used as an imaginary unit instead of , or where units are italicized."*

**Would you like me to draft the first section of Chapter 1 (Basic Concepts) using these LaTeX and notation standards?**

Here is a draft of the opening of **Chapter 1: Basic Concepts**. This draft follows the **Technical Style Guide** we established, using  for imaginary units, bold uppercase for phasors, and proper LaTeX formatting for units.

---

# Chapter 1: Basic Concepts

## 1.1 Introduction

The study of electric circuits is the foundation upon which all electrical engineering is built. Whether you are designing a smartphone, a power grid, or a neural interface, the fundamental laws of charge and energy remain the same. In this chapter, we define the basic variables that quantify circuit behavior.

## 1.2 Electric Charge and Current

**Charge** is an electrical property of the atomic particles of which matter consists, measured in coulombs (C). The most basic quantity in an electric circuit is the electric charge.

**Electric current** () is the time rate of change of charge, measured in amperes (A). We mathematically define current as:

Where:

*  is the current in amperes (A)
*  is the charge in coulombs (C)
*  is the time in seconds (s)

In this book, we distinguish between **Direct Current (DC)**, which remains constant with time (), and **Alternating Current (AC)**, which varies sinusoidally with time ().

## 1.3 Voltage, Power, and Energy

To move an electron through a circuit element, work must be performed. The **voltage** () across an element is the cost of moving a unit charge through it.

### 1.3.1 Passive Sign Convention

Crucial to circuit analysis is the **Passive Sign Convention (PSC)**.

* If current enters through the **positive** terminal of an element, the power  is positive (), meaning the element is **absorbing** power (e.g., a resistor).
* If current enters through the **negative** terminal, the power  is negative (), meaning the element is **supplying** power (e.g., a battery).

The relationship between power, voltage, and current is expressed as:

## 1.4 Circuit Elements

Circuit elements are divided into two categories: **Active** and **Passive**.

1. **Active Elements:** Capable of generating energy.
* *Independent Sources:* A source that maintains a specific voltage or current regardless of other elements (e.g., an ideal  battery).
* *Dependent (Controlled) Sources:* The source quantity is determined by a voltage or current elsewhere in the circuit.


2. **Passive Elements:** Cannot generate energy; they only absorb or store it.
* **Resistors ():** Dissipate energy as heat.
* **Capacitors ():** Store energy in an electric field.
* **Inductors ():** Store energy in a magnetic field.



---

### ## Author's Note on Notation

Notice that we have used  for Thévenin labels and  for units in Roman font, as per our **Style Guide**. This ensures that the reader never confuses a unit (V for Volts) with a variable ( for Voltage).

**Would you like me to continue with Section 1.5 on Ohm's Law, or would you like to generate some practice problems for the end of this chapter?**


-->

# Python MNA Module
