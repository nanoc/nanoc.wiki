My intention is to build a graphical user interface for nanoc sooner or later. Time is too sparse for me to actively work on it, but that doesn’t prevent me from collecting ideas and brainstorming about the concept.

Goal
----

The GUI would be aimed at people who are responsible for managing content (creating and updating pages) of an existing nanoc web site. It is not aimed at web developers or even designers.

Features
--------

* Interface for creating, updating, deleting, renaming pages
* Item “blueprints” to define how an item should behave (blog article, blog archive, homepage, review, …)
* Version history of everything (likely using git)

### Blueprints example

A site administrator could define a “review” item blueprint, which adds the following constraint to review items:

* The identifier is /reviews/<something>/
* The item needs the name of the product to review
* The item needs a rating (an integer from 1 to 5)
* The item needs an author (default = logged in user)
* The item needs a review date
* The item needs a one-line summary (could be used as a title as well)

Links
-----

Some useful web-based editors:

* [Create](http://createjs.org/)
* [Copycopter](https://github.com/copycopter/copycopter-server)
* [CodeMirror](http://codemirror.net/) - mostly for code, rather than content.  Supports HTML and Markdown.
* [Prose](http://prose.io/) - A hosted editor for github.com content based on *CodeMirror*.  Has support for Jekyll's YAML front matter so it should be possible to patch to support nanoc attributes equally well.