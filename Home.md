Welcome to the LabPype wiki!
***

What is LabPype?
---
LabPype is both a software and a framework.

As a software, LabPype helps you efficiently create highly interactive workflows. It is based on the idea that a workflow consists of a series of widgets, each representing a type of data or task that can be executed. LabPype lets you reuse the tasks or data in a previous workflow to construct new workflows with minimal repetition. When designing your lab tasks, whether dry or wet, you can benefit from using LabPype with a suitable set of widgets. [Here you can find some examples](https://ncbi-hackathons.github.io/LabPype/). 

As a framework, LabPype tries to minimize the efforts needed to make new widgets. It handles things such as GUI, resource management, workflow logic, etc., that are universal in pipeline software. It exposes two main base classes, "widget" and "dialog", to developers. The base widget class knows how to act in a workflow. Developers just need to subclass it, specify a few attributes, and implement the task it does, or wrap a function that's already implemented. Each widget may have an associated dialog for interaction. The base dialog class has many APIs for easy creation of various UI elements.

To get started, see [[How to install|internal-ref]] and [[How to use|internal-ref]]. To make your own widgets, see [[How to make widget|internal-ref]].

The concept of LabPype
---
![Concept](https://github.com/NCBI-Hackathons/LabPype/blob/master/assets/img/concept.png)

Features
---
**For users**
* Centralized. There is less need to switch between multiple programs. Data management and processing are integrated.
* Visualized. It allows users to focus on the experiment logic, and saves users from having to use command lines.
* Interactive. Users can try different workflows, inputs, and parameters, and can get feedback in real time.
* Extensible. Functions can be extended by user-developed widgets.
* Reusable. Workflows (or part of the workflow) can be reused to reduce repetitive tasks.
* Sharable. Workflows can be shared.

**For developers**
* Subclassing of `Widget.py` and `Dialog.py` is simple and flexible. (see `demo.py` and `builtin.py`)
* Widget tasks can run in parallel using either multithreading or multiprocess. (see `demo.py`)
* Dialogs can be generated automatically, meaning no coding needed for the look and interaction of dialogs.
* Builtin widgets are growing!
* Builtin data fields are growing!
* GUI is fully implemented and is ready to use. Color/font/image are customizable. (see `resource.py`)
* Software localization is as simple as editing a txt file. (see `locale.py`).

