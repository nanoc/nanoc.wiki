This page is meant to collect ideas for future versions of nanoc. Depending on whether it can be incorporated into the next minor or next major version, these will be moved to [[4.0 Development]] or [[3.5 Development]]. Resolved and/or obsolete items will be moved to the [[Wishlist Archive]].

Feel free to add your own ideas to this page! Also feel free to add your GitHub username (e.g. @ddfreyne) to the items you care about.

Convenience helpers for default route idioms
--------------------------------------------

Often, routes just set the extension based on the kind of item :

```ruby
route '/stylesheets/*/' do
  item.identifier.chop + '.css'
end
```

I suppose there are a few other cases like that, but here a quick extension: 'css' rather than chopping and appending to the identifier explicitly would be quite nice.

~ _cDlm_

The routing rules could indeed use some cleanup. Do you mean something along the lines of

```ruby
route '/stylesheets/*/' do
  extension 'css'
  in_directory false
end

route '*' do
  extension 'html'
  in_directory true
end
```
The former would cause the file extension to be “css” and it would also prevent a directory from being generated (so no /style/index.css but just /style.css). The latter would set the extension to “html” and the compiled files would be put in a separate directory (so /about/index.html instead of /about.html). What do you think?

~ _Denis Defreyne_

By the way, you can also use item[:extension] to get the extension of the original item. The following rule would be more general:

```ruby
route '/stylesheets/*/' do
  item.identifier.chop + item[:extension]
end
```

~ _Denis Defreyne_

Yes indeed. In fact I have this in default.rb:

```ruby
# Route by setting the extension
def extension(ext=nil)
  e = ext || item[:extension] || ''
  e = ".#{e}" unless e.empty?
  id = item.identifier.chop
  id = "/index" if id.empty?
  id + e
end
```

My point is rather to provide a convenient method to do that out of the box and make routing rules more abstract and readable.

~ _cDlm_

With merged compilation and routing rules (which will arrive in a future version some time), this probably needs to look like this:

```ruby
compile '/foo/*/' do
  # Write /foo/abc/ to /foo/abc.ext
  write :in_directory => false
end

compile '/bar/*/' do
  # Same as above
  write item.identifier.chop + (item[:extension] ? '.' + item[:extension] : '')
end
```

~ _Denis Defreyne_

Multideployers
--------------

The deployers are useful, but sometimes one part of the site is deployed to one location (e.g. the site itself) while another part is deployed elsewhere (e.g. assets). Ideally, nanoc’s deployers should be able to cope with that.

~ @ddfreyne

Rule passing
------------

It would be nice to have a method in the compile/route rule DSL, nominally #pass, which aborts processing the current rule body and resumes matching at the next rule. An example of using this is routing binary items:

```ruby
route '*' do
  pass unless item.binary?
  item.identifier.chop
end

route '/...' do
end
```

~ _coderanger_

I know Sinatra has such a feature for their rules (also called `#pass`) but I have never found a good use case for it in Sinatra nor nanoc. Can you provide an example where this would be useful?

~ @ddfreyne

As discussed on IRC, I believe this approach has two disadvantages:

1. This would only be syntactic sugar and would therefore add unnecessary complexity; and
2. it will make routing rules harder to understand, because there could be more than one matching routing rule, meaning you’d have to read them all to know which one handles a given item.

An alternative would be to provide a conditional block to rules, like this:

```ruby
route '*', :if => ->{ item[:kind] == 'article' } do
  # ... code here ...
end
```

~ @ddfreyne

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

Amend site configuration via command line
----------------------------------------

It would be quite useful to be able to amend the site's configuration (`@config`) with a command line option. It should be global like `--debug` or `--warn` thus affecting every nanoc command. The option's value should probably use YAML too.

One use case for this would be compiling a site for different targets like development and production. JS and CSS minification (maybe even image optimization) would only be run when `@config[:target] == 'production'`. So instead of having to edit `config.yaml` every time you change targets you could just run your nanoc command with the appropriate option:

    # Compile the site using a production setup
    nanoc compile --config="target: production"

~ _raphinesse_

Having separate environments would indeed be useful. I don't think that passing commandline configuration options is useful in general; I'd stick to environments.

Supporting multiple environments would require separate `tmp/` directories for each environment, because the `tmp/` directory contains caches that may no longer be valid.

Environments could also be useful for the `deploy` command: when deploying with target `production`, it could recompile the site for production and then upload, so that you don’t accidentally upload a staging version (with different URLs to the assets server for example).

~ @ddfreyne

Wordpress data source
---------------------

Probably hard to accomplish, but here we go anyway: write a data source that reads Wordpress items and layouts so that a Wordpress site can be compiled with nanoc. This would require some way of executing PHP code in Ruby, perhaps using [Phuby](https://github.com/tenderlove/phuby).

~ @ddfreyne

Support for updating data sources
---------------------------------

I have a data source which pulls down my current GitHub project list and stashes it in a YAML file. These projects are then exposed as items in my site. In the past, I used a rake task to update the YAML file. I have since hijacked `Nanoc::DataSource::update`, which was obviously not what it was intended for :)

I would like a first-class mechanism for updating data source content. I could add a command to do it myself, but this makes my data source harder to distribute (user must add a `/commands/` file as well as `/lib/`) and it must be reimplemented for each additional "updatable" data source.

~ @bobthecow

Importers
---------

Importers from WordPress, Jekyll, … would be quite useful.

~ @ddfreyne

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

Data objects
------------

All content data in nanoc need to be items. Data that is not part of items cannot be used by the dependency tracker.

This can be quite annoying if you want to incorporate structured data from elsewhere, because that structured data will have to be converted into an item, which can be a lot of work and can cause confusion. For example, documenting the commandline interface for nanoc would require converting commands to items.

It may be worth introducing the concept of “data objects”, which would allow arbitrary objects to be used, while still doing dependency tracking. For example:

    <!-- does not generate a dependency -->
    <%= Nanoc::CLI.root_command.name %>

    <!-- generates a dependency -->
    <%= do(Nanoc::CLI.root_command).name %>

Ideas for reducing memory footprint
-----------------------------------

Originally, nanoc was designed to handle small sites (100ish items). There are people with thousands, sometimes tens of thousands of items. Huge sites fail to compile because of memory usage, and even if they do fail, garbage collection takes up a lot of time.

The main problem is that nanoc loads all items into memory. This needs to be changed.

One way of solving this is allowing data sources to return a stream of items. This way, only one item needs to be in memory at a time. When a dependency arises, e.g. one item includes attributes from another item, the data source can be requested to give the item for the given identifier.

Since this approach would potentially use significantly more I/O, there would need to be an item cache. Additional optimisations could be done, such as letting the datasources asynchronously pre-fetch the next 10 items in the item stream.

Intelligent item queries
------------------------

When a new item is added to a site, nanoc recompiles the entire site, because it cannot accurately estimate the impact of the addition of an item. Archive pages will need to be recompiled when a new article is added, for instance. Thus, all items have a dependency on the new item.

A similar problem appears when one page filters all items based on attributes. For instance, an archive page may find items to include using `@items.select { |i| i[:kind] == 'article' }`. This, however, creates a dependency from the archive item onto all items.

Intelligent queries can solve this problem. Intelligent queries replace the usage of `#select`, as mentioned in the paragraph above, and look more like this:

```ruby
@items.query(:kind, eq: 'article').and(:author, in: %w( Denis Steve Bill ))
```

Queries such as these can be stored and reasoned about. When a new item is added, nanoc can look at every item and determine which queries it uses. If and only if any of the queries match an item, a dependency is created.

Selective helpers
-----------------

Being able to define what helpers you exactly need could be useful for optimising. This way, a changed helper would only impact items that use this helper.

The helpers would need to follow a more strict naming pattern. Each helper needs its own name, defined by the filename. For instance:

```
helpers/
  blogging.rb
  link_to.rb
lib/
  somecode.rb
```

To use a filter, enable it in `Rules`, like this:

```ruby
compile '*' do
  filter :erb
  filter :kramdown
  using_helper :link_to do
    layout 'default'
  end
end
```

### Alternative

Explicitly calling helpers by name before using them may also solve the issue, and additionally solve namespace collision issues. For example:

```ruby
helper(:link_to).link_to('Homepage!', @item['/'])
```

Overrideable helpers
--------------------

Helpers provide useful basic functionality, but they are intended to be a starting point for other, more sophisticated helpers. Allowing others to reuse the basic helpers and extend them would be useful. A standard way of extending existing functionality is subclassing, but this would require helpers to be classes.

Content kinds
-------------

nanoc currently has two kinds of content: text and binary. Having more kinds of content would be beneficial for correctness and for speed. For example:

* DOM - contains the parsed HTML as a document object model. Filters that modify HTML could act on the DOM directly, instead of doing a full parse-modify-serialize cycle.

* Kramdown internal representation - Similar to the DOM, but using Kramdown’s internal representation. Again, this would avoid a full parse-modify-serialize cycle.

* Markdown - Since this is a specific kind of text, it would not make sense to run filters on this that expect a different content kind, such as Haml.