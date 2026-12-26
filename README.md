# Covering parallel sections in four dimensions by three sets of smaller diameter

Siyuan Li

Let $K$ be a compact set of diameter $D>0$ in four-dimensional Euclidean
space. The [paper](main.pdf) proves that one can choose a direction so
that **every hyperplane perpendicular to it** cuts out a set coverable
by at most three sets of diameter less than $D$ if and only if the convex
hull of $K$ is not a closed four-dimensional ball.

The same direction works for all parallel slabs of some fixed positive
width, with a common diameter bound $D-\eta$ for some $\eta>0$.
The width and margin can depend on the set and direction. For a bounded
set that need not be closed, the slab statement holds exactly when its
closed convex hull is not a closed four-dimensional ball.

The comparison is with the diameter of the original set. Covers can
vary from slab to slab. This does not resolve the four-dimensional
Borsuk problem.

## Results and proof

- **Section 2** gives a sharp bound for a prescribed diameter chord.
  Let $H$ be the maximum distance between two lines carrying diameter
  chords. A parallel section at a height difference greater than
  $(\sqrt{2}-1)H/2$ from the chord admits a three-cover. At equality
  the section can contain a regular tetrahedron of edge length $D$.
- **Section 3** uses the projection criterion to recover a known
  classification of shadow boundaries of bodies of constant width
  in three dimensions. [Pullagurla](https://doi.org/10.5281/zenodo.24853617)
  gives three closed arcs in the nonexceptional case.
  [Chen](https://doi.org/10.5281/zenodo.25617473) gives a classification
  by horizontal illumination.
- **Sections 4–7** prove the projection criterion for compact sets in
  three dimensions. If some plane projection separates the convex hulls
  of the two parts of every complete bipartite subgraph of the diameter
  graph, three sets of strictly smaller diameter suffice. Section 1
  explains the finite case using earlier results. For compact sets the
  proof must control pairs with distance arbitrarily close to the
  diameter. A test on three consecutive spherical arcs allows us to
  pass from long walks of such pairs to a finite configuration.

## Reproduction

The [LaTeX source](main.tex) contains the proofs. No external data or
numerical verification is required. To build the paper with Tectonic,
run the following command in this directory.

~~~sh
tectonic main.tex
~~~

## Disclosure

Siyuan Li organized the research and set the goals and acceptance
criteria. OpenAI Codex with GPT models developed the proofs, wrote the
manuscript and conducted the internal reviews.
There has been no independent human verification. No priority claim is made.
