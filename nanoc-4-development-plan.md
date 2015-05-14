# Roadmap

This gives a rough overview of the nanoc pre-releases leading up to nanoc 4.0.

## 4.0.0a1

Done:

- Remove deprecated code
- Mark non-essential parts of the API as private
- Create view classes
- Move internals into `Nanoc::Int`, and mangle monkeypatched method names
- Create `Nanoc::Identifier` class
- Allow data sources to create items without instantiating `Nanoc::Int::*`.
- Allow preprocessor to modify data
- Have public `Nanoc::Error` class from which internal errors inherit
- Mangle `Nanoc::Extra::TimeExtensions` names

## 4.0.0a2

Done:

- Support glob patterns
- Use glob patterns and new-style identifiers by default
- Support new-style identifiers
- Add convenience methods (#570, #571)
- Fix any issues encountered on the nanoc web site

## 4.0.0b1

Done:

- Add more identifier convenience methods (`#without_ext`)
- Allow `item.identifier =~ "/stuff.*"`
- Allow finding layouts by glob
- Remove private methods on views
- Document new classes/methods
- Go through the API and make sure no return values expose internal objects. For instance, `items.create` unintentionally exposes `Nanoc::Int::Item`.

## Before 4.0.0 final

Pending:

- Limit API during preprocessing (#571)

Ideas:

- `ItemRepCollection#[]` to access item reps by name
- `Nanoc.compile` convenience method (because Site is private now)

Questions:

* Does `ItemCollectionView#[]` make sense? Should it instead expose `#find` and `#find_all`? `#select`? `#all`? …

* Should the nanoc binary set the default encoding to UTF-8? Would it be a good citizen if it did? (I’m assuming this is not OK for libraries, but for applications it is.)

* What should the naming of the identifier and pattern syntax be like? Currently, it is `identifier_style` (`full` or `stripped`) and `pattern_syntax` (`glob` or nil). Syntax vs. style is confusing.

* Does it make sense to wrap Array and Hash obtained from attributes with functionality for supporting indifferent (symbol/string) access? This can probably wait for later.

* Does it make to make representation names strings instead of symbols? Symbols don’t make that much sense to me. Changing them in a way that doesn’t strangely break existing code might be difficult though.

# Announcement e-mail

On May 6th, 2015, I sent [this](https://groups.google.com/forum/#!topic/nanoc/H0qS6mis6kw):

> Hello all,
> 
> As you might have noticed, nanoc 4 has not been significantly worked on for over a year now. I’ve received questions about what the future of nanoc 4 is, and whether or not it has been abandoned. This update is here to answer those questions.
> 
> tl;dr nanoc 4 is not dead, but suffering a writer’s block.
> 
> The reason why nanoc 4 has not progressed in the past year is because of two reasons:
> 
> The nanoc 4 codebase has diverged so much from the nanoc 3 one that automatic merges are virtually impossible, and even manual merges are incredibly difficult. For a while, nanoc 4 has progressed independently of nanoc 3, but that made them grow even further apart.
> 
> The nanoc 4 prototype does not solve the main issues I wanted to tackle in nanoc 4. Two major goals were to have a highly accurate dependency tracking mechanism that prevents recompilation in far more cases than currently possible, and to be scalable to tens of thousands of pages and assets.
> 
> Because of this, I do not think that the current nanoc 4 codebase is directly usable for further development. While this is sad, the work on nanoc 4 has given me new insights, and I believe that certain new components written for nanoc 4 are almost entirely reusable.
> 
> One could argue that the focus should be on improving nanoc 3, rather than spending time on nanoc 4. Unfortunately, solving some of the problems that nanoc 3 has is hard, because of two reasons:
> 
> Backwards compatibility: nanoc 3 has remained backwards compatible for five and a half years. While this is impressive, it does prevent us from making breaking changes in order to tackle some of the underlying issues.
> 
> Large public API: Most components in nanoc 3 are part of the public API. Public components need to be retained and maintained, and because they are so prevalent, refactoring certain parts becomes hard, if not impossible.
> 
> Clearly, the current development approach for nanoc 4 is not working. I propose starting over with nanoc 4, taking the current nanoc 3 codebase as a starting point.
> 
> This new nanoc 4 would be far less ambitious than the original one, and in fact, feel quite similar to nanoc 3. It would have the following breaking changes:
> 
> Deprecated code removed: Backwards compatibility prevented us from removing deprecated code from nanoc 3, but this is possible for nanoc 4.
> 
> Public API tightened: Only essential parts of the API would be public, and from that point on, new parts of the API would be private by default.
> 
> With these changes, refactoring, redesigning and re-architecting will become possible.
> 
> The advantage of this low-impact approach is that migrating to nanoc 4.x will be fairly quick and painless. Further down the road, new minor versions (such as nanoc 4.1) could provide new features and enhancements, which would then be far easier to write.
> 
> This approach is still quite ambitious, and unfortunately not one I have experience with. Still, I am optimistic, and I believe this low-impact approach has a high chance of success.
> 
> I would love to have your feedback! Bring up questions, concerns, ideas. Words of encouragement are also welcome. :) If you prefer real-time chat, find me on #nanoc on Freenode.
> 
> Denis