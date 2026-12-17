<!--
SPDX-FileCopyrightText: 2017-2018 CERN.
SPDX-License-Identifier: MIT
-->

# Installation

invenio-cache is on PyPI so all you need is:

```console
$ pip install invenio-cache
```

Note, depending on which cache backend you plan to use, you need to install
extra modules. For instance for Redis you need:

```console
$ pip install redis
```

For memcached you need either pylibmc or python-memcached installed:

```console
$ pip install pylibmc
$ pip install python-memcached
```
