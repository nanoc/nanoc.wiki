This page is meant to collect ideas for future versions of nanoc. Depending on whether it can be incorporated into the next minor or next major version, these will be moved to [[4.0 Development]] or [[3.4 Development]]. Resolved and/or obsolete items will be moved to the [[Wishlist Archive]].

Feel free to add your own ideas to this page! Also feel free to add your GitHub username (e.g. @ddfreyne) to the items you case about.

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

Merged compilation and routing rules
------------------------------------

+1.

I've only just started using nanoc, but a change like this seems much more
intuitive to me: Almost all of my `compile` and `route` rules are paired,
and this change would unify them. Similarly, it would remove an initial
cognitive hurdle in understanding whether or not paired rules interact.

For instance, I wanted to route files from `/content/scss/foo.scss` to
`/output/css/foo.css`, but also pass them through the `sass` filter.  I
wrote the routing rule first, but then paused writing the compilation
rule: Would it be matching against an identifier generated from the source
path of `/content/scss/foo.scss`, or would it be matching against the
newly routed destination of `/output/css/foo.css`? The correct answer
wasn't readily obvious to me at that point, but it would be under this
proposal.

Lastly, another sample of rules that this change would simplify:

```ruby
# Pass through other static resources unchanged
compile '/static/*/' do
end

route '/static/*/' do
  item.identifier.chop + '.' + item[:extension]
end
```

Would be reduced to:

```ruby
# Pass through other static resources unchanged
compile '/static/*/' do
  write item.identifier.chop + '.' + item[:extension]
end
```

Though perhaps relabeling the block to `process` might better convey the
unified approach? The only change would be semantic, not functional, but I
feel like it might better express what's happening: you're filtering,
laying out, and writing documents from a given source.

~ _callahad_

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
* **Incremental compilation** - Currently, when a compilation process is interrupted, it has to be restarted from scratch. Partial recompilation may save time. ~ @ddfreyne
* **Make adding new files not cause dependencies from all items** - Adding dependencies from all items onto the new items is a correct solution, but not optimal. Perhaps only items that access @items should be considered relevant for this. ~ @ddfreyne
* **Categories of commands** - A “core” category would include commands such as `create_site` and `compile`, while `validate_links` would be parts of an “extra” category. ~ @ddfreyne
* **Pluggable colorizers** - Adding a new colorizer should not require patching the colorizer filter. Perhaps an abstract `Colorizer` class that implements a `#run(content, params={})` method would be useful. ~ @ddfreyne

Static data source
------------------

Also see #58. Basically, there should be a way to let identifiers include the file extension.

Live reload
-----------

It could be nice to let nanoc auto-refresh the open browser windows when a relevant page has been recompiled. There are a few projects that do this. For example:

* http://thechangelog.com/post/17302017912/livereload-coffeescript-sass-less-and-others-just
* http://fireapp.handlino.com/
* http://compass.handlino.com/

Shell completions
-----------------

It would be great to have completions for zsh and bash. If such completions are written, they should query nanoc for the available commands, options and arguments. This should be fairly easy. Here’s an example of how commands can be queried:

```ruby
require 'nanoc'
require 'nanoc/cli'
puts Nanoc::CLI.root_command.subcommands.map { |c| c.name }.sort.first(3).join(', ')
# output:
# autocompile, compile, create_item
deploy_cmd = Nanoc::CLI.root_command.subcommands.find { |c| c.name == 'deploy' }
deploy_cmd.option_definitions.each { |d| puts " -%s --%s %s" % [ d[:short], d[:long], d[:desc] ] }
# output:
# -t --target specify the location to deploy to
# -L --list list available locations to deploy to
# -n --dry-run show what would be deployed
```

Other useful projects
---------------------

* Web-based editing interfaces (useful for a nanoc GUI)
  * [Create](http://createjs.org/)
  * [Copycopter](https://github.com/copycopter/copycopter-server)
  * [CodeMirror](http://codemirror.net/) - for code, not content