The openPMD Standard Version: 2.0.0
====================

Date: MMM? DD?, YYYY?

Conventions Throughout these Documents
--------------------------------------

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

All `keywords` in this standard are case-sensitive.

The name *(float)*, without a closer specification, is used if the implementor
can choose which kind of floating point precision shall be used.
The naming *(uint)* and *(int)* without a closer specification is used if the
implementor can choose which kind of (un)signed integer type shall be used.
The naming for the type *(string)* refers to plain ASCII encoded
character arrays since they are the only ones that are likely to propagate
through all file-format APIs and third-party programs that use them.

Sometimes brackets `<Name>` are used for keywords while the `<>` only indicate
the keyword is required (but the `<>` itself shall not be written).
Accordingly, optional keywords and options are indicated via square brackets
`[Name]`.


The Versions of this Standard
-----------------------------

Versions of the standard allow codes and implementors to easily differentiate
between new updates that are incorporated.

The full version number is always used in format `<MAJOR>.<MINOR>.<REVISION>` .

Improvements will be sought to be backwards compatible, if that is not
possible then changes in the major version of this standard indicate
incompatibility.
Minor version updates instead need to be backwards compatible and should for
example only add new (ideally optional or recommended) keywords.
Revisions are reserved for typos and clarification in the standard (but not
for changes in keywords).

Definitions
-----------

  - `Snapshot`: A snapshot can be the particles and fields at a specific time or specific iteration
  (simulation cycle), or can be the particles and fields for a specific bunch, etc. Essentially, the
  data is divided into a number of snapshots. Each snapshot is assigned an index number.

  - `directory` or `group`: A `directory` or `group` (the names mean the same thing) is a *grouping* structure containing
  a set of zero or more `attributes`, a set of zero or more `directories` (which can be called
  `sub-directories` or `sub-groups`), and a set of zero or more `records`. Note: In HDF5, these are
  called `groups`.

  - `attribute`: An `attribute` is a variable associated with a `directory` along with a
  value. Example: `snapshotPath` is a string variable associated with the root `/` directory.

  - `record` and `data set`: A `record` or `data set` is a structure containing a set of zero or
  more `attributes` and zero or one arrays of data. The arrays can be multidimensional. `Records`
  with no data array can be called `scalar records` and `records` with a data array can be called an
  `array record`. Note: In HDF5 these are called `data sets`.
    - Examples:
      - `/data/123/meshes/field/temperature`
      - `/data/123/particles/electrons/charge`

  - `snapshot level`: In the directory hierarchy defined by this standard, the `snapshot level` is
  the level where the root directory for a given snapshot
  is. For example, consider snapshot number 123 whose data is stored in `/data/123/`. Attributes and sub-directories
  stored in the directory `/data/123/` are considered to be at `snapshot level`.

  - ` particle/mesh record level`: In the directory hierarchy defined by this standard, the
  `particle/mesh record level` is the
  level where particle and mesh data **records** are kept. For example, consider snapshot number 123 whose data is 
  stored in `/data/123/`. `Particle/mesh record level` is then considered to be anything sored in 
  `/data/123/particles/`, `/data/123/meshes/`, or any sub-directories thereof.


Naming Conventions
------------------

  - All names of **directories**, **records** and ** attributes** are only allowed to
                   contain the characters `a-Z`, the numbers `0-9` and the
                   underscore `_`.
    - Rationale: this avoids incompatibilities between file formats and
                 allows efficient parsing via regular expressions

  - Standard coordinate suffixes:
    - For *Cartesian* coordinates:  `x`, `y`, `z`.
    - For *Cylindrical* coordinates: `r`, `theta`, `z`
    - For *Spherical* coordinates: `r`,`theta`, `phi`.
  - Examples:
    - `/data/123/meshes/F/`
      - `r`
      - `theta`
      - `z`
    - `/data/666/particles/electrons/position/`
      - `x`
      - `y`
      - `z`



Data File Hierarchy
-------------------

  - The set of `directories` defined by this standard form a tree structure. The specification of
  where a directory is in this tree structure follows standard Unix syntax with `/` denoting the
  Root directory and with `/` also being used as the separator between directories. The only
  differnece between a Unix directory and a directory in this standard is that here directories have
  associated attributes.

**Paths** to **groups** end on `/`, e.g., `/mySubGroup/` and **data sets** end
without a `/`, e.g., `dataSet` or `/path/to/dataSet`.


Comment Attribute
-----------------

Any group or data set may contain the attribute **comment** for general
human-readable documentation, e.g., for features not yet covered by the
standard:

  - `comment`
    - Type: Optional *(string)*
    - Description: An arbitrary comment
    - Example: `After each time step we randomly removed 5 particles.`


Extra Content
-------------

A data file may contain content that is not part of this standard. For example, a given program may want
            to store program specific information in an openPMD file. Thus the presence of content
            that is not part of this standard is not illegal under this standard.


Root Directory Attributes
-------------------------

Each file's *root* directory (path `/`) has the following:

  - `openPMD`
    - Type: Required *(string)*
    - Description: Version of the Standard. Format is: "MAJOR.MINOR.REVISION",
                   See section "The versions of this standard".
                   Minor and revision must not be neglected
    - Example: `2.0.0`

  - `openPMDextension`
    - Type: Optional *(string)*
    - Description: Colon `:` delimited list of extensions to the openPMD standard
                   (see: *Domain-Specific Extensions*);
    - Examples:
      - `ED-PIC`: Use the ED-PIC extension (see below).
      - ` `: If not present or blank means no extension are used.

 - `snapshotPath`
    - Type: Required *(string)*
    - Description: The common prefix for all data sets and sub-groups of a specific snapshot.
                   The string must contain zero or one instances of the string `%T` in it.
                   The actual paths to the snapshot base directories are constructed by replacing any occurrence
                   of `%T` with the integer value of the snapshot. E.g.,
                   `/data/Bunch%T/` for snapshot 10 becomes `/data/Bunch10/` (or perhaps `/data/Bunch0010/`, etc.).
    - Example: `/data/%T/`


 - `coordinateSystem`
    - Type Required *(string)*
    - Description: Are particle coordinates in the "global" coordinate system are in the curvilinear
    coordinates of the lattice?
    - Allowed values:
      - `global` (Global coordinate system)
      - `lattice` (curvilinear coordinates of the lattice)

  - `author`
    - Type: Recommended *(string)*
    - Description: Author and contact for the information in the file.
    - Example: `Axel Huebl <a.huebl@hzdr.de>`

  - `software`
    - Type: Recommended *(string)*
    - Description: The software/code/simulation that created the file.
    - Example: `PIConGPU`, `Warp`

  - `softwareVersion`
    - Type: Recommended *(string)*
    - Description: The version of the software/code/simulation that created the file.
    - Example: `1.2.1`, `80c7551`, `rev42`

  - `date`
    - Type: Recommended *(string)*
    - Description: Date of creation in format "YYYY-MM-DD HH:mm:ss tz"
    - Example: `2015-12-02 17:48:42 +0100`



Snapshot Storage
-----------------

Snapshot index numbers can be encoded in either the file name of each master-file or in groups of the same file. 

The chosen style shall not vary within a related set of snapshots.

Each file's *root* directory (path `/`) can define the attributes:

  - `dataFileNames`
    - Type: Optional *(string)*
    - Description: Tells if there are multiple files with one file per snapshot or if all the
    data is contained in one file.
    - Allowed values:
      - `` (default) A blank string indicates all the data is in one file
      - `<non-blank-name>` (a non-blank string indicates multiple files and defines the format used to construct file names.)
    - The `dataFileNames` string, if not, blank, must contain the sub-string `%T`. Like
    `snapshortPath`, file names are constructed by replacing `%T` with the snapshot number. The
    string should not specify any paths. That is, there should be no `/` in the string and all data
    files will be in the same directory.
    - Examples:
        - `Run34_%T.h5`: From this, data files can have names like: `Run34_0002.h5`

  - The particle data is stored in the path `<snapshotPath>/particles` and the
meshes data is stored in the path `<snapshotPath>/meshes`. For example,
if the `snapshotPath` is `/data/%T`, then
the full meshes path for snapshot number 123 is `/data/123/meshes/` and
the full particles path is `/data/123/particles/`. These directories
are optional and if the `particles/` directory is not present there is no particle data and
if the `meshes` one or the other is not present, this indicates that there is no
particle data or no mesh data.

  - The `particles/` and `meshes/` directories (if they exist) will
    contain one or more subdirectories that represent groups of
    particles or groups of meshes. The naming of the subdirectories is
    arbitrary. For example, if there are multiple
    bunches, particle and mesh data may be  grouped bunch-by-bunch so
    that the the full subdirectory paths could look like
    `/data/123/particles/bunch1/`, etc. The grouping using
    subdirectories is manditory even if there is only one group. In
    this case, the names may look like:
    `/data/123/particles/electrons/' or `/data/123/meshes/field/`.

Attributes for the `snapshotPath`
--------------------------------------

Each `snapshotPath` directory can have the following attributes:

 - `time`
   - Type: Optional *(float)*
   - Description: The time corresponding to this snapshot. Because at
                  one given snapshot, different quantities may be defined
                  at different times (e.g. in a staggered code), this time is
                  defined as a global reference time for this snapshot. This
                  ambiguity is then resolved at the *particle/mesh record* level
                  where each quantity has an attribute `timeOffset` which
                  corresponds to its offset with respect the reference `time`.
                  `time` can also be stored at the *particle/mesh record* level in which case it may
   not be specified at the `baseP
   - Example: In a staggered PIC code, the `time` attribute can be the time at
              which the electric field is defined, and the magnetic field would
              then have a non-zero `timeOffset`.

 - `dt`
   - Type: Optional *(float)*
   - Description: The latest time step (that was used to reach this snapshot).
                  This is needed at the snapshot level, since the time step
                  may vary from snapshot to snapshot in certain codes. `dt` may not be present if
   `time` is not present.

 - `timeUnitSI`
    - Type: Must be present if and only if `time` is present *(float)*
    - Description: a conversation factor to convert `time` and `dt` to `seconds`
    - Example: `1.0e-16`


 - `s`
   - Type: Optional *(float)*
   - Description: For specifying the longitudinal **s** position when using  `coordinateSystem` set
   to `lattice`. Variations from this position can be specified on a particle-by-particle basis
   using the `z` attribute at the *record* level (see below). `s` is a **hierarchy** attribute.

 - `sUnitSI`
    - Type: Must be present if and only if `s` is present *(float)*
    - Description: a conversation factor to convert `s` to `meters`
    - Example: `1.0e3`


Mesh Based Records
------------------

Mesh based records such as discretized fields shall be represented as
homogenous records, usually in a N-dimensional matrix.

### Required Attributes for each **mesh record**

The following attributes must be stored additionally with the `meshName` record
(which is a data set attribute for `scalar` or a group attribute for `vector`
meshes):

  - `geometry`
    - Type: Required *(string)*
    - Description: geometry of the mesh of the mesh record, right-handed
                   coordinate systems are imposed.
    - Allowed values:
      - `cartesian`: Standard Cartesian mesh.
      - `cylindrical`: Cylindrical mesh.
      - `thetaMode`: Regularly-spaced mesh in the r-z plane, with
                     Fourier decomposition in the azimuthal direction (See
                     [doi:10.1016/j.jcp.2008.11.017](http://dx.doi.org/10.1016/j.jcp.2008.11.017))
                     In this case, the mesh arrays are stored as a
                     three-dimensional record where the last axis corresponds
                     to the `z` direction, the second axis correspond to the
                     `r` direction and where the first axis corresponds to
                     the azimuthal mode. (This last axis has length `2m+1`,
                     where `m` is the number of modes used. By convention,
                     this first stores the real part of the mode `0`, then
                     the real part of the mode `1`, then the imaginary part
                     of the mode `1`, then the real part of the mode `2`,
                     etc.)
      - reserved: `spherical`
      - `other`

  - `geometryParameters`
    - Type: Required *(string)*
    - Description: additional parameters for the geometry, separated by a `;`,
                   this attribute is required when `geometry` is
                   `thetaMode`,  but can be omitted if geometry is `cartesian`
    - Examples:
      - for `thetaMode` geometry:
        - `m=3;imag=+` (3 *modes* and using a `+` sign for the definition of
                        the *imaginary* part)
                       ![definition of imaginary part](img/cylindrical.png)

  - `axisLabels`
    - Type: 1-dimensional array containing N *(string)*
            elements, where N is the number of dimensions in the simulation
    - Description: ordering of the labels for the `geometry` of the mesh
    - Advice to implementors: in the ordering of variation for the indexes for
                              matrices as defined by the index-operator
                              (`[...][...]`) of the writing code
    - Advice to implementors: query the record's `dataOrder` to get the
                              information if you need to invert the access to
                              `axisLabels` (and other attributes that use the
                              same definition)
    - Examples:
      - 3D `cartesian`: `("x", "y", "z")` or `("z", "y", "x")`
      - 2D `cartesian`: `("x", "y")` or `("y", "x")`
      - `thetaMode`: `("r", "z")` or `("z", "r")`

  - `gridSpacing`
    - Type: 1-dimensional array containing N *(float)*
            elements, where N is the number of dimensions in the simulation
    - Description: spacing of the grid points along each dimension (in the
                   units of the simulation); this refers to the spacing of the
                   actual record that is written to the file, not that of the
                   simulation grid. (The record written may be down-sampled, as
                   compared to the simulation grid).
    - Advice to implementors: the order of the N values must be identical to
                              the axes in `axisLabels`

  - `gridGlobalOffset`
    - Type: 1-dimensional array containing N *(double / REAL8)*
            elements, where N is the number of dimensions in the simulation
    - Description: start of the current domain of the simulation (position of
                   the beginning of the first cell) in simulation units
    - Advice to implementors: the order of the N values must be identical to
                              the axes in `axisLabels`

    - Example: `(0.0, 100.0, 0.0)` or `(0.5, 0.5, 0.5)`

  - `gridUnitSI`
    - Type: *(double / REAL8)*
    - Description: unit-conversion factor to multiply each value in
                   `gridSpacing` and `gridGlobalOffset`, in order to convert
                   from simulation units to SI units
    - Example: `1.0e-9`

The following attributes must be stored with each `scalar record` and each
*component* of a `vector record`:

  - `position`
    - Type: 1-dimensional array of N *(float)* where N is the number of
            dimensions in the simulation.
    - range of each value: `[ 0.0 : 1.0 )`
    - Description: relative position of the component on the current element of
                   the mesh/grid/node/cell/voxel;
                   `0.0` means at the beginning of the mesh element and `1.0` is
                   the beginning of the next mesh element;
                   the same dimensionality N as in `gridSpacing` and
                   `gridGlobalOffset`


Particle Records
----------------

### Records for each `Particles/<subdirectory>`

  - `position/` + components such as `x`, `y`, `z`
    - Type: Required. Each component is a *(float)*
    - Description: component-wise position of a particle, relative to
                   `positionOffset`
    - Example: use only `x` and `y` in 2D, use `x` in 1D

  - `positionOffset/` + components such as `x`, `y`, `z`
    - Type: Required. Each component in *(float)*
    - Description: an offset to be added to each element of `position`
    - Rationale: for precision reasons and visualization purposes, it is
                 often more useful to define all positions of an snapshot
                 relative to an offset; extensions might use this record to
                 define relations to mesh records
    - Advice to implementors: to reduce read/write accesses and memory
                              consumption, it is often useful to implement this
                              with `constant record components`
    - Example: reading example (with h5py) in Python:
```python
def is_const_record(record_name, component_name) :
    return ("value" in record_name["component_name"].attrs.keys())

def get_component(record_name, component_name) :
    if is_const_record(record_name, component_name) :
        return record_name["component_name"].attrs["value"]
    else :
        record_name["component_name"][:]

f = h5py.File('example.h5')
species = f["<path_to_species_group>"]

position_x_relative = get_component(species["position"], "x") \
                    * species["position"].attrs["unitSI"]
position_x_offset = get_component(species["positionOffset"], "x") \
                  * species["positionOffset"].attrs["unitSI"]

x = position_x_relative + position_x_offset
```

  - `id`
    - Type: Optional *(uint64 / UNSIGNED8)*
    - Description: a globally-unique identifying integer for each particle,
                   that can be used to, e.g., track particles. This
                   identifying integer should be truly unique within the
                   simulation; in particular, even among different particle
                   species, two particles should not have the same id.
                   Also, when a particle exits the simulation box, its
                   identifying integer should not be reassigned to a new
                   particle.


Unit Systems and Dimensionality
-------------------------------

While this standard does not impose any unit system on the data that is stored
itself, it still requires a common interface to convert one unit system to
another.

To allow scaling data without reformatting it during the write process we
provide a unit conversation factor, often called `unitSI` in the document,
to transform it to a corresponding quantity in the International System of
Units (SI).

For each `mesh` or `particle` `record` and their `components` the following
attributes must be added:

### Required for each `Record Component`

Reminder: for scalar records the `record` itself is also the `component`.

  - `unitSI`
    - Type: *(double / REAL8*)
    - Description: a conversation factor to multiply data with to be
                   represented in SI
    -Rationale: can also be used to scale a dimension-less `component`
    -Rationale: if the `component` is dimension-less and in the right scaling
                 or already in SI, e.g., an index counter, set this to `1.0`
    - Example: `2.99792e8`

### Required for each `Record`

  - `unitDimension`
    - Type: array of 7 *(double / REAL8)*
    - Description: powers of the 7 base measures characterizing the record's
                   unit in SI (length L, mass M, time T, electric current I,
                   thermodynamic temperature theta, amount of substance N,
                   luminous intensity J)
    -Rationale: this allows to implement automated record detection,
                 identification and compatibility checks, independent of
                 specific names or string representations.
    -Rationale: if the `record` is dimension-less, such as an index, set this
                 to `(0., 0., 0., 0., 0., 0., 0.)`
    - Advice to implementors: implement a lookup table for the most common
                              quantities/units in your simulation, e.g.,
                              electric field strengths, mass, energy, etc.
                              in the respect of the power of the base units
                              given here
    - Examples:
      - "m / s" is of dimension `L=1` and `T=-1`,
        store array `(1., 0., -1., 0., 0., 0., 0.)`
      - "N = kg * m / s^2", store array `(1., 1., -2., 0., 0., 0., 0.)`
      - magnetic field: "T = kg / (A * s^2)", store array
                        `(0., 1., -2., -1., 0., 0., 0.)`
      - electric field: "V/m = kg * m / (A * s^3)", store array
                        `(1., 1., -3., -1., 0., 0., 0.)`

  - `timeOffset`
    - Type: *(float)*
    - Description: the offset between the time at which this record is
                   defined and the `time` attribute of the `snapshotPath` level.
                   This should be written in the same unit system as `time`
                   (see `snapshotPath`; i.e., it should be multiplied by
                   `timeUnitSI` to get the actual time in seconds.)
    - Example: In a staggered PIC code, if `time` is chosen to correspond to
               the time at which the electric field is defined, and if `dt`
               is e.g. 1.e-5, `timeOffset` would be 0.5e-5 for the magnetic
               field and 0. for the electric field.

### Advice to Implementors

For the special case of simulations, there can be the situation that a certain
process scales independently of a given fixed reference quantity that
can be expressed in SI, e.g., the growth rate of a plasma instability can
scale over various orders of magnitudes solely with the plasma frequency
and the basic constants such as mass/charge of the simulated particles.

In such a case, picking a *reference density* to determine the `unitSI`
factors is required to provide a fallback for compatibility.

For human readable output, it is *recommended* to add the actual string
of the unit in the corresponding `comment` attribute.


Constant Record Components
--------------------------

For records components that are constant (for a certain snapshot), replacing
the record component with a group attribute of the same name is possible, as
described in the following paragraphs. For scalar records, the component is as
usual the record itself.

Replacing a record component with a constant value for all values on the mesh
or for all particles respectively works as follows:
The record's *data set* `<componentName>` must be replaced with an empty
*sub-group* `<componentName>/` that hosts the group-attributes `value` and
`shape`.

`shape` is a 1-dimensional array of `N` *(uint64)* elements, where `N` is the
number of dimensions of the record. It contains the number of elements of each
dimension that are replaced with a constant value. For `mesh` based records,
the order of the `N` values must be identical to the axes in `axisLabels`.

Other required attributes that where previously stored on the *data set* need
to be added to the new sub-group as well.

Examples:
  - The `mesh` record for a magnetic field `B` is constant for `B.x` and `B.y`:
    - `<snapshotPath>/<meshesPath>/B/`: record group with standard attributes, e.g.,
                                  `unitDimension`
      - `x/`: sub-group with attributes `value=<C0>`, `shape=array(..., ...)`
              and standard attributes, e.g., `unitSI`
      - `y/`: sub-group with attributes `value=<C1>`, `shape=array(..., ...)`
              and standard attributes, e.g., `unitSI`
      - `z`: data set with standard attributes, e.g., `unitSI`
  - The `mesh` record for a temperature field `T` is constant
    - `<snapshotPath>/<meshesPath>/T/`: record group with attribute `value=<C0>`,
                                  `shape=array(...)` and standard attributes,
                                  e.g., `unitDimension` and `unitSI`
  - The `particle` record `charge` for the particle species `electrons` is
    constant
    - `<snapshotPath>/<particlesPath>/electrons/charge/`: record group with attribute
                                                    `value=-1.0`,
                                                    `shape=array(...)` and
                                                    standard attributes, e.g.,
                                                    `unitSI=1.60217657e-19` and
                                                    `unitDimension=array(...)`


Species Specification
---------------------

 - Subatomic particle names:
  - deuteron
  - pion
  - antimuon
  - proton
  - positron
  - photon
  - electron
  - antiproton
  - muon
  - up
  - down
  - charm
  - strange
  - top
  - bottom
  - electron-neutrino
  - muon-neutrino
  - tao
  - tao-neutrino
  - w-boson
  - z-boson
  - gluon
  - higgs-boson
  - graviton
  - [Someone needs to go through an add names...]

 - Atoms and molecules: Use standard chemical notation. Eg: "H20". Isotopes are denoted by a pound symbol "#" followed by the isotopic number followed by the chemical symbol. Eg: "#3He" for Helium-3.




Domain-Specific Extensions
--------------------------

The base standard defined in this document is sufficient for describing
*general* mesh and particle based records.

For specific programs additional meta information may be useful or necessary.
For this the openPMD standard is organized in the *base standard* and
*domain-specific extensions* (with a unique ID). In the current version of
the standard, using multiple extensions at the same time is discouraged.

Up to now, the following domain-specific naming conventions for have been
defined:

- **ED-PIC**: electro-dynamic/static particle-in-cell codes,
  see [EXT_ED-PIC.md](EXT_ED-PIC.md).

Extensions can proposed for [future versions](CONTRIBUTING.md) of this document.
