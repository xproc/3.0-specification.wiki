## Administrivia

* Scribe: Norm
* Roll call
  * Present: Norm, Achim, Gerrit
  * Regrets: Erik
* Proposed agenda
  * Discussion of static vs dynamic evaluation
  * Related: Strategy for raising dynamic errors
  * Evaluation of default inputs issue #454
  * Norm proposal to make proxy documents more useful #467
* Next meeting: Thu 9 August, 2018
  * Erik gives continuing regrets through Leipzig

## Discussion of static vs dynamic evaluation

Lots of discussion. General consensus that recent proposals are not controversial
and should be addded to the specification (Action: Norm).

A few specific decisions were reached during the conversation:

### `@content-type` attribute

One out come of the discussion is that the current assertion that the `content-type`
attribute must be statically known is wrong, except on `p:inline`.

On `p:inline`, the pipeline author has just typed in the content, there’s no reason
to believe that the content type has to be dynamic!

Proposal: on `p:inline`, `@content-type` must be static. It overrides any value
provided in the (dynamically computed) `@document-properties`. If it isn’t specified,
the content type is assumed to be `application/xml`.

Accepted.

### `p:run` is magic

Generally speaking, the signature of an atomic step must be known at compile time.
The `p:run` step as proposed is magic, any inputs and outputs may be connected.
The language specification must be updated to note that it is possible for steps
to require slightly different rules, e.g., `p:run`.
Issue [#471](https://github.com/xproc/3.0-specification/issues/471).

## Raising dynamic errors

Achim: Can we agree, that dynamic errors are only raised, if the
associated step is guaranteed to run?

After some discussion, consensus that the following prose needs
clarification:

> If an XProc processor can determine statically that a dynamic error will always occur, it may report that error statically provided that the error does not occur among the descendants of a p:try. Dynamic errors inside a p:try must not be reported statically. They must be raised dynamically so that p:catch processing can be performed on them.

Issue [#472](https://github.com/xproc/3.0-specification/issues/472)

Some discussion of whether or not references to variables in initializing expressions
must be dynamic or static. Given lazy evaluation of variables, no consensus reached.

## Evaluation of default inputs

Issue [#454](https://github.com/xproc/3.0-specification/issues/454)

After discussion, consensus that option 1 is what we want.

## Norm proposal to make proxy documents more useful

Issue [#467](https://github.com/xproc/3.0-specification/issues/467)

Achim proposes that proxy documents can be removed entirely; the
binary case can be handled by extending the `XdmItem` type. Norm request
time to consider this.

## Any other business

None heard.

## Adjourned

