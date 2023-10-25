## The organisation of documentation

The [cogent3.org](https://cogent3.org) website is built from [this GitHub pages project](https://github.com/cogent3/cogent3.github.io). The actual `cogent3` documentation is, however, part of the [Cogent3 repo](https://github.com/cogent3/cogent3/).

The [cogent3 docs](https://cogent3.org/doc/index.html) are produced using [Sphinx](http://www.sphinx-doc.org) and a custom template.

## Building Cogent3 docs

The documentation lives under `Cogent3/doc`. It is written in [restructured text format](http://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html). Those documents can be built using sphinx without needing to install `cogent3.github.io`.

The command to build is

```bash
$ cd <path to >/Cogent3/doc
$ make html
```

## Test code in Cogent3 docs

Before you make any changes, just check the docs are valid. You can do this by

```bash
$ cd <path to >/Cogent3/
$ nox -s testdocs-31.0
```
This will exercises all the code in docs in parallel for Python 3.10.


## Contributing to the documentation

- Find a GitHub [documentation issue](https://github.com/cogent3/cogent3/labels/documentation). Post a comment you will be tackling it.
- Check the objects / methods / functions have docstrings. If they don't, and you don't feel confident raising those yourself, raise an issue.
- Fork [Cogent3](https://github.com/cogent3/cogent3/).
- Write your contribution
    - Please check your spelling and that your heading levels are consistent with the file you're contributing to
- Check the documentation builds (as described above) without error
- Make a pull request
- Receive the communities never-ending gratitude!

## The Documentation Format

We use the [Sphinx](https://www.sphinx-doc.org) documentation generator and write our documentation in [restructured text format](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html).

## The major documentation sections

We try and follow the [diataxis approach](https://diataxis.fr) in organising our documentation. In the diataxis scheme, there are 4 broad categories of documentation. We have 3 of these directly in the `cogent3` docs.

Not all functions need all pieces. For example, data wrangling is the core-business of assembling pieces to do analysis. This warrants both cookbook and example entries. The likelihood modelling does not fit the cookbook well, as it integrates different components and thus requires longer form to build up to each task of interest.

### How-to guides

These are our [cookbook](https://cogent3.org/doc/cookbook/index.html) entries. These are very short procedural tasks with little exposition. These are for the user in “at work” mode, trying to solve a specific problem.

Documentation in this section is in `Cogent3/doc/cookbook`. The documentation in this section are small code snippets showing how to do something. They show application to a common case (possibly 2), remarking on relevant parameters and pointing out any gotchas. Here's an [example](https://cogent3.org/doc/cookbook/loading_sequences.html#making-an-alignment-from-standard-python-objects).

All code to be executed is placed under a `jupyter-execute` directive. For instance:

```
.. jupyter-execute::

    from cogent3 import load_aligned_seqs

    aln = load_aligned_seqs("data/brca1-bats.fasta", moltype="dna")
    aln
```

Snippets that require data should try and use existing sample files under `Cogent3/doc/data`. If needed, additional files can be added. But if you do add such a file, you also need to add it to `Cogent3/doc/data/data_files_links.rst` so it is available as a download for readers.

All other code is placed under a `code-block` directive.

```
.. code-block:: python

    from cogent3 import load_aligned_seqs

    aln = load_aligned_seqs("data/brca1-bats.fasta", moltype="dna")
    aln
```


### Tutorials

These are our [examples](https://cogent3.org/doc/examples/index.html). These are for the user in “learning” mode, trying to understand how to stitch things together. When appropriate, these entires should cite original publications. The latter correspond to the “Explanation” diataxis (the missing 4th) type. Note that the citations should be added to the `cogent3.bib` file.

Documentation in this section is in `Cogent3/doc/examples`. These are longer descriptions with step-by-step instructions. Here's an [example](https://cogent3.org/doc/examples/relative_rate.html).

### Reference guides

These are our [API docs](“Explanation” part of diataxis). These are for the user in “at work” mode, trying to solve a specific problem.

Documentation in this section is in `Cogent3/doc/api`. To add docs for a data type not currently represented, add a new directory under `Cogent3/doc/api`. A top-level `.rst` file matching that data type name should be included and referenced in `Cogent3/doc/api/index.rst`. Look at `Cogent3/doc/api/moltype` for an example.

## A note about the apps section

Documentation in this section is in `Cogent3/doc/app`. This is an experimental interface and is written in the same style as for the Cookbook entries. Here's an [example](https://cogent3.org/doc/app/align-codon.html).

Because it's experimental, it's been made a standalone section.
