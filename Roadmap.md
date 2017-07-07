Everything here is subject to discussion – please don't hesitate to [reach out](https://github.com/ocsigen/lwt#contact) if you have any question, or want to otherwise talk about Lwt plans.

### Current large projects

Lwt currently has a lot of technical debt – code that is difficult to read and otherwise maintain. This paralyzes the project to a degree. We want to reduce this considerably.

- Give Lwt a new manual ([New docs project](https://github.com/ocsigen/lwt/projects/2)).
- Improve internal docs (including [#354](https://github.com/ocsigen/lwt/pull/354)).
- Improve packaging and the build system ([#41](https://github.com/ocsigen/lwt/pull/41)).
- Write lots of test cases (including [#385](https://github.com/ocsigen/lwt/issues/385)).
- Lwt [stability](https://github.com/ocsigen/lwt/projects/1) and stress tests ([#372](https://github.com/ocsigen/lwt/issues/372)).

### Upcoming large projects

- Port to multicore effects.
- Port to work better with JavaScript promises.
- Publish in NPM.
- Use libuv for the Unix binding ([#328](https://github.com/ocsigen/lwt/issues/328)).
- Create a Node.js binding, isomorphic to the libuv Unix binding ([#270](https://github.com/ocsigen/lwt/issues/270)).
- Merge in [tracing](http://roscidus.com/blog/blog/2014/10/27/visualising-an-asynchronous-monad/) ([#180](https://github.com/ocsigen/lwt/issues/180)).
- Improve stack traces (e.g., see [lwt-owee](https://github.com/let-def/lwt-owee)).
- Reorganize the API, perhaps using module aliases.
- Tweak the semantics (including [#329](https://github.com/ocsigen/lwt/issues/329)).
- Prepare for modular implicits.

<br/>

### Planned releases

#### 3.1.0: around 19 July 2017

See the [3.1.0 milestone](https://github.com/ocsigen/lwt/milestone/8). Some of it will probably get pushed to a 3.2.0 release.

- Add [`Lwt_io.establish_server_with_client_address`](https://ocsigen.org/lwt/dev/api/Lwt_io#VALestablish_server_with_client_address) ([#346](https://github.com/ocsigen/lwt/pull/346)).
- Warn about upcoming deletion of `lwt.simple-top` in 4.0.0 ([#371](https://github.com/ocsigen/lwt/issues/371)).
- Deprecate [`Lwt.ignore_result`](https://ocsigen.org/lwt/dev/api/Lwt#VALignore_result) ([#359](https://github.com/ocsigen/lwt/issues/359)).
- Bug: when using [`Lwt_unix.of_unix_file_descr`](https://ocsigen.org/lwt/dev/api/Lwt_unix#VALof_unix_file_descr) don't call `Unix.set_nonblock` or `Unix.clear_nonblock` on fds used only for metadata ([#358](https://github.com/ocsigen/lwt/pull/358)).
- Deprecate [`Lwt.wakeup`](https://ocsigen.org/lwt/dev/api/Lwt#VALwakeup) and related functions in favor of [`Lwt.wakeup_later`](https://ocsigen.org/lwt/dev/api/Lwt#VALwakeup_later) (part of [#329](https://github.com/ocsigen/lwt/issues/329)).
- Prepare to factor out the PPX into its own package ([#338](https://github.com/ocsigen/lwt/issues/338)).
- Prepare to factor out the Camlp4 extension into its own package ([#370](https://github.com/ocsigen/lwt/issues/370)).
- Make more of the `Lwt_list` functions tail-recursive ([#347](https://github.com/ocsigen/lwt/pull/347)).
- Add scoped temporary file functions ([#336](https://github.com/ocsigen/lwt/issues/336)).
- Fix some locations in the PPX ([#337](https://github.com/ocsigen/lwt/issues/337)).
- Fix [`Lwt.npick`](http://ocsigen.org/lwt/dev/api/Lwt#VALnpick) ([#340](https://github.com/ocsigen/lwt/issues/340)).
- Add `Lwt_unix.getcwd` ([#342](https://github.com/ocsigen/lwt/issues/342)).

#### 4.0.0: October 2017 or later

- Move the PPX into its own package ([#338](https://github.com/ocsigen/lwt/issues/338)).
- Move the Camlp4 extension into its own package ([#370](https://github.com/ocsigen/lwt/issues/370)).
- Remove `lwt.simple-top` ([#371](https://github.com/ocsigen/lwt/issues/371)).

<br><br><br><br>

## Projects

**Note**: this project list is pretty much deprecated, because it was never visible enough to Lwt users and potential contributors.

This is a list of self-contained project-sized tasks that would improve Lwt.
They are listed roughly in order of increasing estimated difficulty.

#### Factor out `Lwt_pqueue` and `Lwt_sequence` (easy)

[`Lwt_pqueue`][Lwt_pqueue] is a priority queue (implemented as a min-heap), and
[`Lwt_sequence`][Lwt_sequence] is a (mutable) doubly-linked list. These modules
should be provided by other libraries that Lwt should depend on. They should not
be exposed by or maintained in Lwt.

It would be nice to either get them added to the standard library, or to select
or create a lightweight library (or two) providing them, for Lwt to depend on.

`Lwt_sequence` is currently [mentioned in the API][sequence_api], so that will
have to be changed/removed. `Lwt_pqueue` is an implementation detail, with
respect to Lwt.

See [#360][issue_360].

[Lwt_pqueue]: http://ocsigen.org/lwt/2.5.2/api/Lwt_pqueue
[Lwt_sequence]: http://ocsigen.org/lwt/2.5.2/api/Lwt_sequence
[sequence_api]: http://ocsigen.org/lwt/2.5.2/api/Lwt#VALadd_task_r
[issue_360]: https://github.com/ocsigen/lwt/issues/135

#### Factor out some leaf modules (easy)

[`Lwt_glib`][Lwt_glib] and [`Lwt_ssl`][Lwt_ssl] are leaf modules that nothing
else in Lwt depends on, and also seem like they could be their own libraries.
Perhaps they should be maintained separately. Ideally, this would be done by
people with a particular interest in them.

This may also be true of [`Lwt_process`][Lwt_process] and
[`Lwt_react`][Lwt_react], and other modules, but it is not as obvious.

`Lwt_glib`, `Lwt_ssl`, `Lwt_react` are now in
[separate OPAM packages](https://github.com/ocsigen/lwt/pull/301) as of Lwt
2.7.0, but still maintained together with the main Lwt.

See [#41][issue_41], [#9][issue_9].

[Lwt_process]: http://ocsigen.org/lwt/2.5.2/api/Lwt_process
[Lwt_react]: http://ocsigen.org/lwt/2.5.2/api/Lwt_react
[Lwt_glib]: http://ocsigen.org/lwt/2.5.2/api/Lwt_glib
[Lwt_ssl]: http://ocsigen.org/lwt/2.5.2/api/Lwt_ssl
[issue_41]: https://github.com/ocsigen/lwt/issues/41
[issue_9]: https://github.com/ocsigen/lwt/issues/9

#### Develop/Improve/Maintain a good Lwt_parallel module

"How to run a parallel task with lwt" is a common question. Async has a library for this purpose. There currently exists the [lwt-parallel](https://github.com/ivg/parallel) but this could deserve to be in Lwt itself (and would be an occasion to improve/document it better).

Mfp expressed ideas on how to improve this, see this logs: https://irclog.whitequark.org/ocaml/2016-12-15#1481828463-1481829909;

#### Flambda and `Lwt.return_xyz` (easy)

[`Lwt.return_unit`][pre_allocated], `Lwt.return_none`, etc., might have been
made obsolete by [Flambda][flambda]. If so, it is best to deprecate them.

- Actually, modular implicits may be the feature that is needed to do this.

[pre_allocated]: http://ocsigen.org/lwt/2.5.2/api/Lwt#3_Preallocatedthreads
[flambda]: http://caml.inria.fr/pub/docs/manual-ocaml/flambda.html

#### Set up coverage analysis (easy)

Get coverage reports using a combination of [Bisect_ppx][bisect], [gcov][gcov],
and/or other tools. This should help with ordering the writing of test cases, of
which Lwt does not have nearly enough at the moment.

OCaml part being worked on in branch
[`coverage`](https://github.com/ocsigen/lwt/tree/coverage).

[bisect]: https://github.com/aantron/bisect_ppx
[gcov]: https://gcc.gnu.org/onlinedocs/gcc/Gcov.html

#### Run a FUSE filesystem during testing to simulate delays (easy)

This would help test that Lwt I/O functions actually don't block the whole
process. It is possible to write a [FUSE][fuse] filesystem that can be asked to
delay completion of certain filesystem calls, and run it in Travis during
automated testing.

[fuse]: https://github.com/libfuse/libfuse

#### Run valgrind during automated testing (easy)

nt

#### Improve Windows support (medium)

Many system calls have cooperative implementations on Unix, but are blocking, or
not implemented at all, on Windows.

#### Unify `Lwt_unix` and `Lwt_bytes` (medium, may be blocked)

The functions in [`Lwt_bytes`][Lwt_bytes] can be divided into four groups:

1. Wrappers of functions in `Bigarray` (e.g. [`get`][bytes-get]).
2. Unix system call wrappers whose signatures inherently involve Bigarrays (e.g.
   [`map_file`][bytes-map-file]).
3. Unix system call wrappers which duplicate those in [`Lwt_unix`][Lwt_unix],
   but whose signatures allow Bigarrays instead of strings (e.g.
   [`read`][bytes-read]; compare [`Lwt_unix.read`][unix-read]).
4. Apparently-unique functions such as [`proxy`][bytes-proxy].

Perhaps with modular implicits, all this can be moved into `Lwt_unix`. (1) and
(4) might remain in `Lwt_bytes`, or go into some helper sub-module of
`Lwt_unix`, or elsewhere. (2) would be merged directly into `Lwt_unix`, and (3)
would be reconciled with the corresponding `Lwt_unix` functions using modular
implicits.

[Lwt_bytes]: http://ocsigen.org/lwt/2.5.2/api/Lwt_bytes
[Lwt_unix]: http://ocsigen.org/lwt/2.5.2/api/Lwt_unix
[bytes-get]: http://ocsigen.org/lwt/2.5.2/api/Lwt_bytes#VALget
[bytes-map-file]: http://ocsigen.org/lwt/2.5.2/api/Lwt_bytes#VALmap_file
[bytes-read]: http://ocsigen.org/lwt/2.5.2/api/Lwt_bytes#VALread
[unix-read]: http://ocsigen.org/lwt/2.5.2/api/Lwt_unix#VALread
[bytes-proxy]: http://ocsigen.org/lwt/2.5.2/api/Lwt_bytes#VALproxy

#### Correct, replace, or factor out `Lwt_stream` (hard)

See [#250][issue_250].

[issue_250]: https://github.com/ocsigen/lwt/issues/250

#### Re-work cancelation (hard)

In current Lwt, it is not clear what happens when one calls
[`Lwt_cancel`][lwt-cancel].

- Some threads, including all threads created with the primitive
  [`Lwt.wait`][lwt-wait], are not cancelable, and nothing happens. This may not
  be intuitive.
- If a thread waiting for another thread, the cancelation is propagated to that
  thread. In the current implementation, this can have
  [surprising results][issue_283] when multiple cancelable leaf threads are
  waiting on a shared cancelable thread.

At least, it should be clearly documented which threads are not cancelable, and
the linked issue should be fixed as a bug. However, it may be better to
eventually do some combination of the following:

- Make threads cancelable by default, i.e. `Lwt.wait` behaves like the current
  [`Lwt.task`][lwt-task], and [`Lwt.no_cancel`][lwt-no_cancel] is required to
  opt into non-cancelability.
- Redesign how cancelation is propagated.
- Raise an exception by default if a non-cancelable thread is canceled.
- Overkill: try to capture cancelability using the type system.
- Something else.

It's not clear which of these is really even necessary, but the interface does
seem a bit incorrect right now. This project is very complicated by the need to
maintain as much backwards compatibility as possible.

[lwt-cancel]: http://ocsigen.org/lwt/2.5.2/api/Lwt#VALcancel
[lwt-wait]: http://ocsigen.org/lwt/2.5.2/api/Lwt#VALwait
[lwt-task]: http://ocsigen.org/lwt/2.5.2/api/Lwt#VALtask
[lwt-no_cancel]: http://ocsigen.org/lwt/2.5.2/api/Lwt#VALno_cancel
[issue_283]: https://github.com/ocsigen/lwt/issues/283

#### Document everything (hard)

There is a lot of missing documentation, e.g. it is largely absent from
[`Lwt_process`][Lwt_process]. This requires a lot of code reading and comment
writing to fix.

Being worked on in [#304](https://github.com/ocsigen/lwt/issues/304).

[Lwt_process]: http://ocsigen.org/lwt/2.5.2/api/Lwt_process

#### Test much more thoroughly (hard)

This is tedious, and the amount of work is large.

#### Add bindings for NodeJS and publish in npm (hard, but not that hard)

See [#270](https://github.com/ocsigen/lwt/issues/270).

#### Reconcile Lwt and Async (hard)

nt

#### Port Lwt to multicore effects (hard)

nt
