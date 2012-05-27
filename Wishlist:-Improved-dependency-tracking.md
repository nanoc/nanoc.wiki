nanoc’s dependency tracking mechanism is quite useful in keeping the compilation speed down in most cases. However, it fails in a few distinct cases.

* Cases requiring total recompilation of the site
  * A new item is added
  * A new layout is added
  * The site configuration is updated
  * Code is added to lib/
* Cases requiring significant recompilation
  * An item depends on only a single, virtually never-changing attribute of an item or layout whose content or other attributes change regularly

This page tracks problems with the dependency generation in the current implementation as well as suggestions for improvements. **Woefully incomplete, but I’ll add stuff to this soon!**