# 🏞️  Draft guidelines for Units and reference publications for the executable ebook, *Quantitative Approaches to Organismal Biology*

This is a draft statement of guidelines for contributors to the [QOB ebook](https://organismal-systems.github.io/quant-org-bio/). 
There are two sections of guidelines:
- A rubric for the standard structure of Units in the ebook, including expectations for Unit structure and content, and for deployment in GitHub repositories for inclusion in the ebook and execution on Binder.
- A rubric for publications advertising and explaining availability of an ebook Unit in a compelling and intriguing way, to be submitted for review and publication in a collaborating journal.

A contributor may submit an ebook Unit by itself, an ebook Unit with an additional submission for a publication based on that Unit, or a publication submission based on a recently accepted Unit.
The process for publications based on ebook Units, currently planned for Integrative and Comparative Biology (the flagship journal of the Society for Integrative and Comparative Biology), is still being worked out.

## Guidelines for ebook Units
Units in the QOB ebook are centered around one or more executable models implemented in Python via Jupyter notebooks.
These models are ideally research-level models, preferably having appeared in a cited scientific publication, with context and user interfaces that make accessible to a wide student audience the logic and applications that make those publications compelling.

The models should be implemented as open source Python scripts, using Jupyter Notebooks as a presentation format combining executable code, textual background and instructions, intuitive inputs, numerical and textual output, and easy execution in the cloud on Binder. 

Units are presented as “self-contained” packages, with scientific context and guides for experiential learning centered on the focal executable models. 
Self-contained means that:

Packages should include sufficient biological motivation and mathematical background that a prototypical “intelligent but naive” reader with an interest in Organismal Biology will be able to understand which key biological ideas are addressed, how the models inform biological understanding, and how the concepts and implications from the Unit shed light on related topics in Organismal Biology. 

Background and other context is often presented as non-executable pages that are implemented in [MyST](https://mystmd.org), a flavor of Markdown used in [JupyterBooks](https://jupyterbook.org/).
Note that the online ebook is implemented through [GitHub Pages](https://docs.github.com/en/pages), which implements its own version of Markdown that does not include some advanced features of MyST.

**Contributors should check to make sure their Markdown and Jupyter Notebooks pages render correctly on GitHub Pages.**

### GitHub repositories
Contributed packages are submitted in the form of links to public GitHub repositories, along with a cover letter describing the intent and content of the Unit.
These repositories represent the primary and definitive source material for the Unit.
The ebook implements two derivative versions of each source repository:
1. The first derivative version is a “fork” (i.e., an exact copy) of the source repository, in the [organismal-systems GitHub repository](https://github.com/orgs/organismal-systems/repositories).
This fork serves two purposes:
	- It is an "accepted" version, which is not changed by future modifications to the primary source repository. 
	This is important, because future additions or deletions may not be compatible with usage in the book.
	Edits to the primary source that should be incorporated into the book can be submitted by the contributor as "pull requests" to the forked repository from the source repository.
	- It is also the repository which is used by Binder for executing Jupyter Notebooks in the cloud.

2. The second derivative version is a “subrepository” (essentially, a fork of the fork of the source repository) that is included within the `subrepos` folder in [ebook’s main repository](https://github.com/organismal-systems/quant-org-bio).
The subrepository is cloned from the organismal-systems fork, using the Git utility [subrepo](https://github.com/ingydotnet/git-subrepo)[^1]. This subrepository is used to construct the ebook’s online static (GitHub Pages) version.

[^1]: See [Mastering Git Subrepo](https://gitscripts.com/git-subrepo) for a useful guide with examples for `subrepo` commands.

Additions, corrections and other revisions by authors need to be propagated through both derivative forks. 
This happens in three steps, parallel to the original deployment:
- Authors first "push" them to the source GitHub repository, and send a notification to the curators that changes have been made. 
- After validation, the ebook curators will "pull" these changes into the organismal-systems fork.
- Curators then pull changes from the organismal-systems fork into ebook’s subrepository.

At the next deployment (which typically takes place almost immediately), these updates will be reflected in the ebook’s online static (GitHub Pages) version as well as the Binder-executable version.

The slightly convoluted repository structure is necessary to balance several complicating constraints. 
Chief among these are that the original contributors must be free to revise their contributions (therefore they must have editorial permissions for the associated source repository).
However, it is not workable to give editorial permissions to numerous contributors for the main organismal-systems repositories, and some edits may be inconsistent with use in the ebook (therefore, organismal-systems admins must have exclusive editorial permissions for them).
Finally, Binder will execute Jupyter Notebooks from a regular GitHub repository but not from a subrepository, while GitHub Pages requires all the materials to be collected into one repository (meaning subrepositories are necessary).
Also, different Units may have incompatible package requirements.
Therefore, the Units must be represented in the ebook as both a standalone repository and a subrepository owned by the organismal-systems organization, along with the contributor-owned source repository.

Requirements and capabilities of the utilities mentioned above change relatively frequently, so this structure may at some point be revised.

### Placement within the ebook
Each submitted Unit should be accompanied by a suggested Part within the ebook, and a short blurb to be placed in the Part’s “orientation” page, highlighting and linking to the Unit.
Parts are big picture topic areas, such as Biomechanics, Demography, Spatial Dynamics, etc.
Units that relate Organismal Biology mechanisms across Parts (and across scales of biological organization in other respects) are encouraged.
In some cases more than one Part might be an appropriate candidate setting for a Unit.

### Unit structure
The elements below describe a “standard” structure for Units in the ebook. Elements of this structure represent components that are essential to the Unit’s usability and educational value.
For this reason, the curators will enforce the standard structure (with only rare and well justified exceptions) to maintain consistency across the diverse topics and methods in the ebook.
Consistency is also important because it enables students and teachers to formulate expectations for time commitments, study priorities, locating important background information, etc. 

A typical usage in a classroom setting might be selecting a Unit that is relevant to the focal topic in lectures and reading, with the Unit serving as experiential learning in homework or lab activities.

Units are typically constructed from a specific set of sections, indicated with icons corresponding to page types on the Table of Contents:
- 🧭️ "Orientation" pages, briefly explaining the Unit’s structure, highlighting with thumbnail descriptions and direct navigation links its key components
- 🏞️ "Introductory" pages, with context articulating the essential context, including the biological motivation, key questions and scientific rationale underlying models and activities
- 🧮 "Worksheet" pages, containing Jupyter notebooks with executable models, including intuitive interfaces, graphical and numerical output, and text explanations for how to manipulate the model and interpret results
- 📖 "Background" pages, that provide additional information, in the form of “extra reading” that is relevant to model derivation, output interpretation and activities but not essential to making informative use of the worksheet
- 👣 "Pathway" pages, illustrating one or more examples of the thought process and modeling strategy behind an application of the Worksheet, so that a reader is tutored in scientifically valid modeling practices and specific strategies for gaining insight from this Unit’s model (e.g., a summary of the model’s application in a publication)
- 🛼 "Activity" pages, outlining more open-ended "mini-studies" in which users can devise their own strategies for using the model to develop and test hypotheses about organism functions and interactions
- 💡 "Key Topic Ideas" pages with more detailed focus on specific technical concepts, mathematical derivations or biological principles on which diverse models, analysis and activities might be based 

The expectation for Units is that each of these sections is present and accomplishes the corresponding tasks, although the length and complexity of each section might vary considerably among Units.

### Python implementation requirements
A key objective for the ebook is that Units be executable in the cloud via Binder. 
Binder’s implementation of Python lags behind typical personal computer implementations.
Until recently, the latest version implemented on Binder was Python 3.12.
Currently, the latest version is Python 3.13.

This means that repositories must be implemented with Python 3.12 or Python 3.13 explicitly specified in an `environment.yml` file. 
This file specifies the version of each package to be loaded when Binder is invokes, as well as facilitating [implementation on users' own machines](../overview/localintro.md).

Otherwise, required packages will be specified in the contributor’s native (likely later) Python version. Those packages are often different from, and incompatible with, the packages from earlier Python versions that will be loaded on Binder. The Unit’s code may then fail, either immediately or when some future package update is implemented.

The easiest way to create and maintain the `environment.yml` file is using `conda` (e.g. via [Anaconda](https://www.anaconda.com/download) or [miniforge](https://github.com/conda-forge/miniforge))
  
### Intellectual property
Authors must ensure that contributions, including code, background and other information, are compatible with release in public GitHUb repositories and an open source book with a relatively permissive license (typically an MIT license (https://en.wikipedia.org/wiki/MIT_License) for code, and a Creative Commons 4.0 BY-NC-SA license (https://creativecommons.org/licenses/by-nc-sa/4.0/) for textual material. The licensing terms must be explicitly specified in the Unit’s GitHub repository.

## Guidelines for pedagogical publications
In addition to encouraging use of ebook Units, publications are intended to provide CV-worthy recognition for the time and effort invested in producing those Units, especially for early career scientists.

Our present expectations are that Unit-based publications will be short (1 journal page, with links to the ebook and, optionally, supplemental materials in the journal’s preferred formats). The key role of these publications is to highlight, in a brief and compelling way, the ways in which engaging with the Unit will provide insight and understanding to students about:
- the key biological mechanisms
- the ways those mechanisms affect and constrain organismal function at higher and lower organizational scales, and
- the general skills of applying quantitative critical thinking to important biological questions using numerical models

In addition to these qualities, contributed publications will be evaluated by reviewers to assess
- how well the associated Unit accomplishes its essential tasks
- how well the manuscript summarizes key elements of the Unit
- the clarity and conciseness of the writing
- the clarity, visual appeal and information content of graphics
 


