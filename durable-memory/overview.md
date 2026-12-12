# Overview

This is the public documentation and example repository for the lmimg image host. The [README](../README.md) identifies the private implementation repository as `lmctlhq/lmimg`.

- [README.md](../README.md) contains the gallery, quickstart, and API notes.
- [examples/](../examples/) contains runnable `.lms` programs that generate images and assert their results. [docs/images/](../docs/images/) holds the committed gallery PNGs and GIFs.
- The examples run through lmctl. [Histogram equalization](../examples/histogram_equalize_plot.lms) also uses lmplot, and the [pipeline diagram](../examples/pipeline_diagram.lms) also uses lmdraw.
- [scripts/install-hosts.sh](../scripts/install-hosts.sh) reads the examples' GitHub install declarations and installs released hosts for the public workflow.
