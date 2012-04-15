This page is meant to collect ideas for future versions of nanoc. Depending on whether it can be incorporated into the next minor or next major version, these will be moved to [[4.0 Development]] or [[3.4 Development]]. Feel free to add your own ideas to this page.

Item Templates
--------------

I looked at the old nanoc2 source, and thought of a better way to handle templates. Two main things I didn't like about the old method were:

* There was no way to generate the item attributes dynamically.
* It used yet another data type in addition to pages, assets, layouts, and code snippets.

So, the idea I came up with was having the templates in code snippets. This solves both of the problems, and it lets you define multiple templates in each code snippet. A `define_template` method would be available in the code snippet namespace, and would work like this:

```ruby
define_template :template_name do |path|
  return [ { :meta => :attributes }, content ]
end
```

When `nanoc3 create_item --template=template_name /item/path/` was run, the block would be called with the item's path as its first argument. It wouldn't be allowed to change the item's path, though. In addition, if any extra arguments were passed (like `nanoc3 ci -t template_name /item/path/ foo bar baz`), they would also be passed to the block (in this case, the block's arguments would be `[ '/item/path/', 'foo', 'bar', 'baz' ]`). The block should return an array, the first item of which is the item's metadata and the second item is the actual content. nanoc3 will then go ahead and create the item. On the other hand, if a `Nanoc3::TemplateError` is raised (as in, `raise Nanoc3::TemplateError.new("Must specify an argument for the title")`), its message will be displayed to the user and the item will not be created.

A blog site could use this template:

```ruby
define_template :article do |path, title|
  raise Nanoc3::TemplateError.new("Please specify a post title after the item path") if title.nil?
  return [ {
    :kind => 'article',
    :created_at => DateTime.now,
    :title => title
  }, "A new post." ]
end
```

~ _LeafStorm_

It is somewhat easy to do this with Rake, although not terribly so. Passing commandline arguments (such as the page title) is possible using environment variables. Something like …

	rake create_item title="Hello World" path="/blog/2010/hello-world/"

… is possible using a rake task like this:

```ruby
task :create_item do
  site = Nanoc3::Site.new('.')
  site.load_data

  site.data_sources[0].create_item(
    "default content goes here",
    { :title => ENV['title'] },
    ENV['path']
  )
end
```

This can be improved a bit: for example, templates could then be defined using a `define_template` method that generates tasks like the one above.

Something like [Thor](http://yehudakatz.com/2008/05/12/by-thors-hammer/) may also be quite useful here, or perhaps even nanoc3’s built-in command line interface (with commands that inherit from `Cri::Command`. In fact, I believe that nanoc shouldn’t necessarily need to provide support for templates, but it should provide an API and a CLI that allow such features to be added.

~ _Denis Defreyne_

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

Explain command
---------------

An “explain” command that explains what items exist, how they are filtered, laid out and where they are written to would be useful to debug problems. Sample output (from @justinclift):

```
$ nanoc explain
Item /foo/ (from content/foo.html):
  Representation default:
    1. filter :erb
    2. filter :colorize_syntax, arguments { :moo => 123 }
    3. layout /default/ (using filter :haml)
    4. filter :rubypants
    5. write to output/foo/index.html
Item /bar/ (from content/bar.html):
  Representation default:
    1. filter :erb
    2. filter :colorize_syntax, arguments { :moo => 123 }
    3. layout /default/ (using filter :haml)
    4. filter :rubypants
    5. write to output/bar/index.html
Item /baz/ (from content/baz.html):
  Representation default:
    1. filter :erb
    2. filter :colorize_syntax, arguments { :moo => 123 }
    3. layout /default/ (using filter :haml)
    4. filter :rubypants
    5. write to output/baz/index.html

$ nanoc explain foo.html
Item /foo/ (from content/foo.html):
  Representation default:
    1. filter :erb
    2. filter :colorize_syntax, arguments { :moo => 123 }
    3. layout /default/ (using filter :haml)
    4. filter :rubypants
    5. write to output/foo/index.html
```

The explain command could take zero arguments (to explain everything) or one (to explain a single item). This single argument could be a file relative to `content/`, relative to the current directory, or an identifier. So, the following should all work:

```
$ nanoc explain
$ nanoc explain content/foo.html
$ nanoc explain foo.html
$ nanoc explain output/foo/index.html
$ nanoc explain /foo/
```

~ @ddfreyne, @justinclift

Better error reporting
----------------------

nanoc’s error reporting is not ideal for a few reasons.

* The terminal output is too big, so users lose overview of what has happened and what went wrong.
* The error log does not include enough data to identify what the problem may be.

I propose that the terminal output should be reduced by only writing the first 10 line of the stack trace, and by removing extra information such as the ruby and nanoc versions. There should be crashlog file that contains all data, and more (including for example a list of all gems and their versions) so that people can attach this crashlog in e-mails to get a better idea of whether something outside of nanoc is wrong, and to be able to reproduce the issue by recreating the environment in which nanoc crashes.

~ @ddfreyne, @justinclift


Better `nanoc compile` output 
-----------------------------

On a large site, the output from `nanoc compile` is very noisy, and hard to grok at a glance. A few things would make this better:

* Outputting a summary line at the end of compiling: `3 created, 52 updated, 15 identical, 5000 skipped`.
* Making the default output less verbose. A good model for this could be unit test style: `..UCC...UI...`.
* At the end of each row, outputting a `15/1500 (1%)` summary.
* Adding multiple levels of verbosity; possibly `--verbose` doing the line-by-line as it compiles version that `nanoc compile` currently uses and add a `--debug` for even more verbose debugging info.

Miscellaneous ideas
-------------------

* **Visualising the dependency graph** - It would be useful to allow the dependecy graph to be visualised in order to find items that have a large amount of dependencies. ~ @ddfreyne
* **Incremental compilation** - Currently, when a compilation process is interrupted, it has to be restarted from scratch. Partial recompilation may save time. ~ @ddfreyne
* **Make adding new files not cause dependencies from all items** - Adding dependencies from all items onto the new items is a correct solution, but not optimal. Perhaps only items that access @items should be considered relevant for this. ~ @ddfreyne
* **pandoc integration** - See [this pandoc wrapper for Ruby](https://github.com/alphabetum/pandoc-ruby). ~ @ddfreyne
* **Categories of commands** - A “core” category would include commands such as `create_site` and `compile`, while `validate_links` would be parts of an “extra” category. ~ @ddfreyne
* **Pluggable colorizers** - Adding a new colorizer should not require patching the colorizer filter. Perhaps an abstract `Colorizer` class that implements a `#run(content, params={})` method would be useful. ~ @ddfreyne

Other useful projects
---------------------

* Web-based editing interfaces (useful for a nanoc GUI)
  * [Create](http://createjs.org/)
  * [Copycopter](https://github.com/copycopter/copycopter-server)