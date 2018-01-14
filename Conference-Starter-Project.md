A lot has changed in the years since [Eldarion](http://eldarion.com) first built [Symposion](https://github.com/pinax/symposion) for [PyCon](http://www.pycon.org/).

Since those early days, there have been forks of the original [site built for PyCon](https://github.com/PyCon/pycon) as well as the Symposion app itself (repo linked above).

Furthermore, there are parts of the Symposion app that have been broken out, like [pinax-submissions](https://github.com/pinax/pinax-submissions) that are used in outside a conference context.

## Moving Forward

We should move Symposion forward by further breaking the monolith app out into useful components (even if they depend on each other) so they can benefit from units that are easier to maintain and recompose in new and interesting ways.

Furthermore, we should add a starter project to this repo, likely a branch off of `account`, so that it's easy to start a new conference site with the [pinax-cli](https://github.com/pinax/pinax-cli).

### Phase 1: Break Apart Symposion

Apps that seem to have a natural partitioning within Symposion:

[x] - Submissions - [pinax-submissions](https://github.com/pinax/pinax-submissions)
[ ] - 
[ ] - 
[ ] - 
[ ] -  