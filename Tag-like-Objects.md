We mean objects that are pretty much value objects, but compose a growing set, where we want to have access to all members until we manually remove them.

Options to implement:

1. Put them in their own repository and deal with that
2. Calculate the set via an algorithm e.g. `userObjects collectAsSet: [ :e | e tag ]`
3. Value objects - create each time e.g. `Tag named: 'urgent'`

If you want them to stick around indefinitely, #1 is the only viable option. If either of the others is used, what happens if e.g. all users are deleted? Oops! There goes our tag :/