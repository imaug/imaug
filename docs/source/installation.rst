============
Installation
============

The library uses python, which must be installed.
Python 3.10, 3.11, 3.12, 3.13, and 3.14 are supported.

The below sections explain how to install the library in pip.

..
    ------------------------
    Installation in Anaconda
    ------------------------

    To install in anaconda simply perform the following commands ::

        conda config --add channels conda-forge
        conda install imgaug

    Note that you may also use the pip-based installation commands described below.
    They work with and without anaconda.

    To also be able to use the augmenters in ``imgaug.augmenters.imgcorruptlike``,
    you have to manually install the ``imagecorruptions`` package::

        pip install imagecorruptions

-------------------
Installation in pip
-------------------

.. note::

    OpenCV is required but is not installed automatically, allowing you to choose
    the OpenCV distribution that best fits your environment.

With an already installed OpenCV distribution you can install the library via
``pip`` by executing::

    pip install imaug

This installs the latest stable version from PyPi.

If you don't have OpenCV installed, or set up a new Python environment, you can specify
the OpenCV distribution as `extra`_ i.e. if you want to use ``opencv-python-headless``.::

    pip install imaug[opencv-python-headless]

If you encounter any problems with ``Shapely``, try the following::

    pip install six numpy scipy Pillow matplotlib "scikit-image>=0.18" "opencv-python-headless<4.13" imageio "imagecorruptions-imaug>=1.1.6"
    pip install --no-dependencies imaug

The first command installs manually all dependencies except ``Shapely``, the
second only the library. Note that Shapely is required for some operations,
mainly when operating with line strings or polygons.

The version installed above is the latest official release from pypi. That
release often lags behind the latest version from github by a few months.
To instead install the very latest version of imgaug use ::

    pip install git+https://github.com/imaug/imaug.git

You can also directly install it with an attached OpenCV distribution ::

    pip install "imaug[opencv-python-headless] @ git+https://github.com/imaug/imaug.git"

.. _extra: https://packaging.python.org/en/latest/specifications/dependency-specifiers/#extras


---------
Uninstall
---------

To deinstall the library use ::

    pip uninstall imgaug

.