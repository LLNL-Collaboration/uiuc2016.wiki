# Project Code Review #

## C++ Blueprint Server ##

### General Comments ###

- Instead of definitions for all functions at the top of the file, just organize
  the functions so that dependency functions are defined before dependent functions.
- Adopt the bracing style used by the remainder of the Conduit source code for
  the sake of consistency.
- Instead of accessing nested Conduit data using `n[x][y][z]`, try using `n[x/y/z]`.
- Try to reformat some of the lines so that they contain 80 or fewer characters.
- Revise the code so that it isn't dependent on the existence of the `radial` and 
  `braid` fields.
  - The `simulate` function can be changed to perturb one arbitrary field.
  - The `verify` function should be altered so that it doesn't require the
    existence of these fields.
- Replace magic numbers with constant variables or passed in values.

### Simulate Function ###

- Instead of returning a new node with the updated data set, just update the data
  of the given node in-place.

### Generate Update Node Function ###

- It would be good to use the names of the original Blueprint subtrees in the
  update node (e.g. `coords` and `fields`).
- Remove the code that adds connectivity values to the update node as its
  no longer needed.

### Verify Node Function ###

- Change negated string equality to string inequality in the shape comparison
  verification line.

### Generate JSON Node Function ###

- Introduce some spacing to break this function into logical chunks.

### Test (Main) Function ###

- Instead of always using `wsock_path` as the prefix, it would be nice if
  the prefix could be specified with a command-line argument.
- Change `initial_data` to be a boolean value instead of an integer.

## Front-End Mesh Viewer ##

TODO