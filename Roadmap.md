Everything here is subject to discussion – please don't hesitate to [reach out](https://github.com/ocsigen/lwt#contact) if you have any question, or want to otherwise talk about Lwt plans.

### Current large projects

- Give Lwt a new manual ([New docs project](https://github.com/ocsigen/lwt/projects/2)).
- Write lots of test cases for the Unix binding.

### Upcoming large projects

- Improve stack traces (e.g., see [lwt-owee](https://github.com/let-def/lwt-owee)).
- Port to multicore and effects.
- Use libuv for the Unix binding ([#328](https://github.com/ocsigen/lwt/issues/328)).
- Create a Node.js binding, isomorphic to the libuv Unix binding ([#270](https://github.com/ocsigen/lwt/issues/270)).
- Merge in [tracing](http://roscidus.com/blog/blog/2014/10/27/visualising-an-asynchronous-monad/) ([#180](https://github.com/ocsigen/lwt/issues/180)).
- Reorganize the API, perhaps using module aliases.
- Tweak the semantics (including [#329](https://github.com/ocsigen/lwt/issues/329)).
- Prepare for modular implicits.

<br/>

### Planned releases

#### 4.0.0: March 2018

See https://github.com/ocsigen/lwt/issues/453#issue-243842061 and https://github.com/ocsigen/lwt/issues/453#issuecomment-352897664 for the list of planned changes.

A 3.x.y release will be made immediately before 4.0.0, containing any non-breaking changes that accumulate until then.