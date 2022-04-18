# Basic Usage

The main function of this package is to speedup package imports
by loading code objects directly from a memory map (aka. heap archive, or just archive),
instead of compiling source code
(or deserializing from pyc file)
on-demand every time.

The size of archive is significantly larger than
the .py files themselves,
so we need to limit the size of archive by
saving the (frequently) used packages only,
rather than saving all installed and spent even more time
on IO.

We seperate the workflow into three roles:
1. **tracer**, which records imported packages to a text file (package list);
2. **dumper**, which creates the archive based on given package list;
3. **replayer**, which will try to load packages from the archive.

The tracer and replayer are normal python instances
with environment variable specificed,
and are expected to run python workloads as usual,
without modifying users' code.
One thing that should be paying attention to is
they should run same workload,
to get more hit on package importing and have better performance.

The dumper is a python script
(or one-line statement passed to `python -c`)
that will exit after creating the archive.
The reason why we split tracer and dumper is mainly
about devops:
imagine we have a long-running, distributed python script as workload,
we can start one (or more) tracer instance(s) to get the package list,
then after a period of time, generate one single archive based on the package list(s) and run new instances as replayer.

## Command line
### Tracer
Start a tracer which will write name of imported packages
to \<package list\>, who will be opened with mode `'a+'` (append to the end, create if not exists):
```
PYCDSMODE=TRACE PYCDSLIST=<package list> python <python args>
```

e.g.
* `PYCDSMODE=TRACE PYCDSLIST=pkg.lst python -c "import json"`
* `PYCDSMODE=TRACE PYCDSLIST=pkg.lst python -m http.server`
* `PYCDSMODE=TRACE PYCDSLIST=pkg.lst python script.py`

### Dumper
Create an archive named \<heap archive\>,
containing code object of packages in \<package list\>:

```
python -c 'import cds.dump; import cds.dump; cds.dump.run_dump(<package list>, <heap archive>)
```

e.g.
* `python -c 'import cds.dump; import cds.dump; cds.dump.run_dump('pkg.lst', 'pkg.img')`

### Replayer

Start a replayer which will try to import packages
from the archive:
```
PYCDSMODE=SHARE PYCDSARCHIVE=<heap archive> python <python args>
```

e.g.
* `PYCDSMODE=SHARE PYCDSARCHIVE=pkg.img python -c "import json"`
* `PYCDSMODE=SHARE PYCDSARCHIVE=pkg.img python -m http.server`
* `PYCDSMODE=SHARE PYCDSARCHIVE=pkg.img python script.py`

<!-- # Advenced Usage -->

<!-- manually move_in etc. -->
