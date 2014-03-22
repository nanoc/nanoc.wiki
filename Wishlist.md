**This page is deprecated** -- contribute by adding a card on the [Trello board](https://trello.com/b/dlEWOOBW/nanoc-4-0) instead.

Also see the old [[Wishlist Archive]].

Some old stuff below:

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