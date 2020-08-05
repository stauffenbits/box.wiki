# Installation Instructions

```
+---------------------------------------------------------------------------------+
| +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ |
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ +-+ |
+---------------------------------------------------------------------------------+
```

## Setup

I am no build engineer...

### Box Runtime

The standalone Box runtime can be installed like so:
```
$ git clone https://github.com/stauffenbits/box
$ cd box
$ npm install
# npm link
```

### Box Kernel

If you're feeling adventurous, you can install the jupyter kernel that goes along
with it.

```
$ python -m venv jupyter
$ source jupyter/bin/activate
$ python -m pip install jupyter jupyterlab box_kernel-stauffenbits
$ python -m box_kernel.install
$ jupyter lab
```