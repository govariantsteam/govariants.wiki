Warning: THIS PAGE IS A WORK IN PROGRESS

***


This guide is for creating a new variant from scratch.  Often it can be quicker to inherit from or copy an existing variant, but this is a good exercise to understand the interface between a variant and the framework.  If you'd prefer to look at code, please check out example PR (TODO: add PR), which implements [Tic-Tac-Toe](https://en.wikipedia.org/wiki/Tic-tac-toe).

# Step 0: Set up your development environment

Check out the README for instructions on how to set up the development environment.  At a high level, this involves:

- Downloading the source with git
- Pulling in dependencies with yarn
- Installing MongoDB

# Step 1: Generate boilerplate for the new variant

We will use the script [packages/shared/scripts/create-new-variant.mjs](https://github.com/govariantsteam/govariants/blob/main/packages/shared/scripts/create-new-variant.mjs).  To run it, cd into the shared directory, then run `yarn new-variant your_variant`

This will generate two files: 

- `shared/src/variants/your_variant.ts`
    - This is the code file where you will implement all the logic for your game.
- `shared/src/variants/__tests__/your_variant.test.ts`
    - This is where you can add tests for the variant.  Adding tests can be a good way to verify that your code works as expected, and it can help prevent breakages in the future.



