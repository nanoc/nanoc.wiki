This page is meant to collect ideas for future versions of nanoc. Depending on whether it can be incorporated into the next minor or next major version, these will be moved to [[4.0 Development]] or [[3.5 Development]]. Resolved and/or obsolete items will be moved to the [[Wishlist Archive]].

Feel free to add your own ideas to this page! Also feel free to add your GitHub username (e.g. @ddfreyne) to the items you care about.

Catch-all for representations
-----------------------------

`route "...", :rep => "*"` would be really nice to clean things up. Or, in the full syntax discussed here it would be:

```ruby
route "*", :rep => "*", :if => lambda { DATA_TYPES.include?(item[:kind]) } do
  nil
end
```

… just to have one rule that nukes all of my internal date types.

~ @coderanger

Miscellaneous ideas
-------------------

* **Visualising the dependency graph** - It would be useful to allow the dependecy graph to be visualised in order to find items that have a large amount of dependencies. ~ @ddfreyne
* **Make adding new files not cause dependencies from all items** - Adding dependencies from all items onto the new items is a correct solution, but not optimal. Perhaps only items that access @items should be considered relevant for this. ~ @ddfreyne
* **Categories of commands** - A “core” category would include commands such as `create_site` and `compile`, while `validate_links` would be parts of an “extra” category. ~ @ddfreyne

Static data source
------------------

Also see #58. Basically, there should be a way to let identifiers include the file extension.

Live reload
-----------

It could be nice to let nanoc auto-refresh the open browser windows when a relevant page has been recompiled. There are a few projects that do this. For example:

* http://thechangelog.com/post/17302017912/livereload-coffeescript-sass-less-and-others-just
* http://fireapp.handlino.com/
* http://compass.handlino.com/
