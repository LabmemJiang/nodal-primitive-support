# Nodal sections and geometric support in primitive cohomology

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/nodal-primitive-support)

Which primitive classes vanish off a given nodal divisor? The paper constructs a map to a quotient of the space of evaluation defects at the nodes. On complete intersections, the dimension of the supported subspace is the difference of the ranks of two explicit matrices.

For high powers of a fixed polarization, two tensors compute the required maps across degrees. The last section relates logarithmic de Rham vanishing to a necessary condition on coherent restriction.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
