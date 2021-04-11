## Installation

### Installing from Bioconda

First, to install Triti-Map you need a UNIX environment contains [Bioconda](http://bioconda.github.io/). See [how to install Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html)

```sh
# create new environment and install Triti-Map
conda create -c conda-forge -c bioconda -n tritimap tritimap
# activate Triti-Map environment
conda activate tritimap
# test Triti-Map
tritimap --help
```

### Installing from Docker

You can also use [Triti-Map](https://hub.docker.com/r/fei0810/tritimap) via Docker. See [how to install Docker](https://docs.docker.com/engine/install/), then download and run this image using the following commands:

```sh
# docker pull command
docker pull fei0810/tritimap:v0.9.3
# run docker
docker run -i -t fei0810/tritimap:v0.9.3 /bin/bash
```

### Installing from GitHub

```sh
# download Triti-Map
git clone https://github.com/fei0810/Triti-Map.git
cd Triti-Map
# install Triti-Map
python setup.py install
```

When using source code for installation, you need to install other dependencies of Triti-Map by yourself. You can view Triti-Map dependent software via `tritimap_env.yaml`

After correct installation you can see a help message similar to the following.

```sh
$ tritimap -h
Usage: tritimap [OPTIONS] COMMAND [ARGS]...

  Triti-Map: A Snakemake-based pipeline for gene mapping in Triticeae. For
  more information, see: https://github.com/fei0810/Triti-Map

Options:
  --version   Show the version and exit.
  -h, --help  Show this message and exit.

Commands:
  init  Generate snakemake configuration file and other needed file.
  run   Run Triti-Map pipeline
```

Note: running Triti-Map in an independent environment can avoid the influence of other software.