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

---------------------------

```
bundle exec jekyll build --config _config.yml,_config_production.yml,_config_whatever.yml
```

Support multi envs by providing multiple yaml files. I think the code above explains.

btw, I think you should deprecate `deploy` subcommand just like `create-item` & `watch`, they are too fancy and non-core.

~ @clc3123

Wordpress data source
---------------------

Probably hard to accomplish, but here we go anyway: write a data source that reads Wordpress items and layouts so that a Wordpress site can be compiled with nanoc. This would require some way of executing PHP code in Ruby, perhaps using [Phuby](https://github.com/tenderlove/phuby).

~ @ddfreyne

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

Overrideable helpers
--------------------

Helpers provide useful basic functionality, but they are intended to be a starting point for other, more sophisticated helpers. Allowing others to reuse the basic helpers and extend them would be useful. A standard way of extending existing functionality is subclassing, but this would require helpers to be classes.

Content kinds
-------------

nanoc currently has two kinds of content: text and binary. Having more kinds of content would be beneficial for correctness and for speed. For example:

* DOM - contains the parsed HTML as a document object model. Filters that modify HTML could act on the DOM directly, instead of doing a full parse-modify-serialize cycle.

* Kramdown internal representation - Similar to the DOM, but using Kramdown’s internal representation. Again, this would avoid a full parse-modify-serialize cycle.

* Markdown - Since this is a specific kind of text, it would not make sense to run filters on this that expect a different content kind, such as Haml.

Running filters on item parts
-----------------------------

The `colorize_syntax` filter is awkward. It should be possible to express the individual colorizers as filters, so that we end up with filters like `:pygments`, `:pygmentize`, … etc.

However, running these filters on an item as a whole is problematic: there would be no way to specify different colorisers for different languages.

It should be possible to split item content into multiple sections, that can each be processed in their own way. Something along these lines:

```ruby
compile '*' do
  filter :kramdown
  filter :detect_code_blocks do |lang, content|
    if lang == 'javascript'
      filter :pygmentize
    else
      filter :coderay
    end
  end
end
```

Asset generation
----------------

See the asset registry here: https://github.com/stbuehler/nanoc/commits/release-3.4.x

Generated items
---------------

nanoc and make have some similarities. They are both build systems (and it is possible to compile C code with nanoc, although it is ugly!).

Defining targets in make which can be compiled from a single file is easy. For instance:

```make
output/blog.html: source/blog.erb.html
  erb blahblah
```

This is also easily possible in nanoc. What is _not_ easily possible in nanoc, is generating files that do not have a source file, but rather consist of many different source files that are aggregated together. For instance:

```make
dist/tetrimentalist: src/foo.c src/bar.c src/qux.c
  gcc ...
```

To emulate this in nanoc, you'd need to generate a fake item in nanoc in the preprocess step.

It would be neat if you could define generated items in nanoc as well. Something like this:

```ruby
years = @items.collect { |i| i[:published_on].year }.uniq
years.each do |year|
  target "/blog/archive/#{year}/" do
    layout :archive
  end
end
```

The 'archive' layout would, in this case, not use <%= yield %> but rather serve as a partial which generates the default content for the archive page.

Sourcing data
-------------

```ruby
source :items,   :from => :filesystem, :path => '/content/**/*', :strip => /^content\//
source :layouts, :from => :filesystem, :path => '/layouts/**/*', :strip => /^layouts\//
```

This could entirely replace the data source configuration, and make the data source implementation more flexible since `layouts` and `content` are no longer hardcoded.

Rouge syntax colorizer
----------------------

[Rouge](https://github.com/jayferd/rouge) is a Ruby syntax coloriser. nanoc should support it.

Check whether output paths are unique
-------------------------------------

Output paths should be unique, but nanoc currently does not enforce it. It would be nice if nanoc did.

DRYly described configuration file
----------------------------------

The site configuration is described in both `Nanoc::Site` and the `create-site` command. There should be only one place where the site configuration is described.

There should be a way to describe the site configuration options, the default values and the documentation cleanly. Perhaps like this?

```ruby
{
  :text_extensions =>
  {
    :description => 'Blah blah blah…',
    :default => [ 'txt', 'md' ]
  }
}
```

Shell completions
-----------------

It would be great to have completions for zsh and bash. If such completions are written, they should query nanoc for the available commands, options and arguments. This should be fairly easy. Here’s an example of how commands can be queried:

### Example 1

```ruby
require 'nanoc'
require 'nanoc/cli'
Nanoc::CLI.setup
puts Nanoc::CLI.root_command.subcommands.map { |c| c.name }.sort.first(3).join(', ')
```

output:

```
autocompile, compile, create_item
```

### Example 2

```ruby
require 'nanoc'
require 'nanoc/cli'
Nanoc::CLI.setup
deploy_cmd = Nanoc::CLI.root_command.subcommands.find { |c| c.name == 'deploy' } deploy_cmd.option_definitions.each { |d| puts "    -%s –%s %s" % [ d[:short], d[:long], d[:desc] ] }
```

output:

```
    -t –target specify the location to deploy to
    -L –list list available locations to deploy to
    -n –dry-run show what would be deployed
```

Severity setting for `deploy_check`
-----------------------------------

I have some checks that fail on some files, but they're not a big enough deal to keep me from deploying. I would like to be able to mark some deploy checks as :warning to prevent them from killing the deploy.

    deploy_check :ilinks, :warning 

... or something like that?

Check to find files not references internally
---------------------------------------------

It would be great to have a check that reports files that are not references anywhere within the site.

More detailed discussion: https://github.com/nanoc/nanoc/issues/227

Sass filter that has access to context
--------------------------------------

Issue #254 describes a custom Sass filter that provides access to the assigns (items, site, layouts, config, …). It would be useful to have this in nanoc’s default Sass filter.

Cleaner `#render` method, `#concat` method
------------------------------------------

`#concat` (inspired by the [ActionView method with the same name](http://api.rubyonrails.org/classes/ActionView/Helpers/TextHelper.html#method-i-concat)) concats text to the output stream (i.e. something like `def concat(s) ; _erbout << s ; end`).

As for rendering, nanoc should have one method to return the rendered string, and another method to output it (or an argument to the method to choose between those). `#render`’s behavior is weird when a block is passed.

Configurable deployers
----------------------

Checks in nanoc don’t currently have the notion of being configurable. They have access to the site configuration, but I think ideally they’d accept options, e.g.

	deploy_check :html, validator_uri: 'http://localhost/check'

It should also be possible to pass options on the command line. I’m not entirely sure how that should work, given that you can run multiple checks from the CLI right now.