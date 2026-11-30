# Rubik's Cube solver

An original two-phase solver in a single `main.ts` (Node 22, no dependencies).
Move tables are derived at startup from 3D rotations of the 54 facelets; the
search is a node-budgeted two-phase branch-and-bound with combined pruning
tables, also tried from the cube's inverse state. Run locally on the practice
set with:

```
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
