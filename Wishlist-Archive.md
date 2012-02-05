This page collects resolved wishlist items.

Easy way to render one item inside another
------------------------------------------

**Status**: Resolved

That is, items as partials. The following seems unwieldy (although of course it can be wrapped in a helper)

```ruby
someitem.reps.find { |rep| rep.name == :default }.content_at_snapshot(:last)
```

Maybe have Item should have `#to_s`: `def to_s(rep = :default)`. User still need a suitable compile rule to ensure no layout is applied, and need to set `is_hidden` property.

Finding a child by name is also awkward:

```ruby
child = @item.children.find { |c| c.identifier == @item.identifier + name + '/' }
```

Perhaps want Item#child method. If we have identifiers as paths, then we might also want to find sibling, e.g. /foo/about.html -> /foo/bar.css

~ _(unknown)_

This will be partially resolved in nanoc 3.1. Getting the content of an item rep will be easier. Compare the old and the new ways:

```ruby
# old
someitem.reps.find { |rep| rep.name == :default }.content_at_snapshot(:pre)
someitem.reps.find { |rep| rep.name == :default }.content_at_snapshot(:last)
someitem.reps.find { |rep| rep.name == :moo }.content_at_snapshot(:pre)

# new
someitem.compiled_content
someitem.compiled_content(:snapshot => :last)
someitem.compiled_content(:rep => :moo)
```

Finding a child by name could indeed be a bit cleaner. Perhaps a `Nanoc3::Identifier` class could be useful here. Such a class would make the code look more natural, e.g.:

```ruby
child = @item.children.find { |c| c.identifier.components[-1] == name }
```

~ _Denis Defreyne_

create_code_snippet DataSource method
---------------------------------------

**Status**: Resolved

This method could be implemented by DataSources, and it would create a new code snippet. The signature would be `create_code_snippet(content, filename)` - for example,

```ruby
data_source.create_code_snippet(
  "\# All files in the lib/ directory will automatically " +
  "\# be loaded by nanoc when compiling the site.",
  'default.rb'
)
```

~ _LeafStorm_

In 3.0.x, all data sources (at least the built-in ones) load code from `.rb` files in the `lib/` directory. In nanoc 3.1.x, code snippets will no longer be managed by the data source, but will be loaded directly from `lib/` by the `Nanoc3::Site` class. It is therefore probably easier to manually create code snippets:

```ruby
File.open('lib/default.rb', 'w') do |io|
  io.write '# All files in the lib/ directory will automatically'
  io.write '# be loaded by nanoc when compiling the site.'
end
```

~ _Denis Defreyne_

Miscellaneous ideas
-------------------

* **Make compile the default command** - Makes it slightly easier to compile. ~ _ddfreyne_, _VitamineD_
