A `nanoc check` command could be used to performs issue checks on your site. An issue check is comparable to a unit test for your site. Possible checks could be:

* valid html
* valid css
* valid javascript (try parsing it)
* valid internal links
* valid external links
* valid encodings (parse output as utf-8, or the encoding specified in the <meta charset>

Usage
-----

* `nanoc check`: Performs all checks on the site
* `nanoc check html`: Performs the given check (html)
* `nanoc check html css javascript`: Performs the given checks (html, css and javascript)

Feedback
--------

General status: OK or not OK. For each page, a list of errors. Each
error has a severity: warning or error.

Example:

```
% nanoc check
Running check: html... ok
Running check: css... ok
Running check: javascript... ok
Running check: links_internal... error
  /blah.html:
    links to non-existant file /foo.html
	links to non-existant file /bar.html
  /meh.html:
    links to non-existant file /whatever.html
Running check: links_external... error
  /blah.html:
    links to http://example.com/ but connection times out
Running check: encodings... ok
Check completed with 4 issues found.
%
```

Implementation
--------------

### Sample

```ruby
class Nanoc::IssueChecks::HTML < Nanoc::IssueCheck
	
  def run(site)
    site.output_files.each do |file|
      self.validation_errors_for(file).each do |e|
	    add_error e, :file => file
	  end
	end
  end
	
private
	
  def validation_errors_for(file)
    # ...
  end
	
end
```

### Internals

```ruby
class Nanoc::IssueCheck

  attr_reader :delegate
	
  def initialize(delegate)
    @delegate = delegate
  end
	
  def run(site)
    # ... abstract ...
  end
	
  def add_error(error, params={})
    file = params.fetch(:file, nil)
		
	@delegate.add_error(error, file)
  end
	
end

class Nanoc::IssueCollection

  attr_reader :general_errors
  attr_reader :file_errors
	
  def initialize
    @general_errors = []
    @file_errors    = {}
  end
	
  def add_error(error, file)
    if file
	  @file_errors[file] ||= {}
	  @file_errors[file] << error
	else
	  @general_errors << error
	end
  end
	
end

class Nanoc::IssueCollectionPrinter
	
  def initialize(collection)
    @collection = collection)
  end
	
  def print(out=$stdout)
    unless @general_errors.empty?
	  out.print format("  general errors:\n")
	  @general_errors.each do |e|
	    out.print format("    %s\n", e)
      end
	end
	@file_errors.each_pair do |file, errors|
	  unless errors.empty?
	    out.print format("  %s:\n", file)
		errors.each do |e|
		  out.print format("    %s\n", e)
		end
	  end
	end
  end
	
end
	
issue_check_classes = ...
collection = Nanoc::IssueCollection.new
issue_check_classes.each do |c|
  c.new(collection).run(site)
end
IssueCollectionPrinter.new(collection).print
```
