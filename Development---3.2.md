This page is an overview of the development activity on nanoc 3.2. Also see the sub-pages:

* [[Development/3.2/ImprovedPerformance]]
* [[Development/3.2/ArchitecturalChanges]]
* [[Development/3.2/TheCompilationProcess]]

Compatibility
-------------

nanoc 3.2 will remain compatible with nanoc 3.1. Sites built with nanoc 3.1 and 3.0 should be compileable without issues on nanoc 3.2.

Requirements
------------

**must** (requirement must be fulfilled):

* **[done]** Improved file outdatedness checks
* **[done]** Autocompiler that recompiles on change

**should** (requirement should be fulfilled but is not a show stopper):

* **[done]** Improved layout dependency tracking
* **[done]** Storing already compiled content
* Improved dependency tracking
* **[done]** Recording actions necessary for compiling an item

**nice to have** (requirement is purely optional):

* Better UI for create_site command
* Allow src/ as well as content/
* **[done]** Storing compiled snapshots
* **[done]** Handling unmet dependencies more efficiently
* **[done]** Split base in three sub-modules
* **[done]** Don’t make mtime handling special
* **[done]** Auto-load data
* One-time extraction of metadata

**future** (this might be a good idea for a later release but should not influence the current version):

* Do not depend on current working directory
* Make nanoc look in parent directories
* Parallellize the compilation process
