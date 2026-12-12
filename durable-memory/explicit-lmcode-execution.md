# Explicit lmcode execution

Commit `8f53059` migrated the public examples and the README quickstart to execute lmcode programs explicitly with `run_lmcode(program)`.

Follow [animation_wave.lms](../examples/animation_wave.lms) for the wrapper pattern. Assign the `_lmcode_` block to a program value, pass it to `run_lmcode`, and assert that the result is successful. Keep the image assertions inside the block so the example continues to check its gallery claims.
