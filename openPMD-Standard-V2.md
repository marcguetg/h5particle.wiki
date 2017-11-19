The openPMD Standard Version: 2.0.0
===================================

Date: MMM? DD?, YYYY?

Conventions Throughout these Documents
--------------------------------------

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

All `keywords` in this standard are case-sensitive.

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

  - `float`: Floating point number.

  - `int`: Integer number.

  - `string`: ASCII string.

  - `Snapshot`: A snapshot can be the particles and fields at a specific time or specific iteration
  (simulation cycle), or can be the particles and fields for a specific bunch, etc. Essentially, the
  data is divided into a number of snapshots. Each snapshot is assigned an index number.

  - `group`: A `group` is a container structure containing
  a set of zero or more `attributes`, a set of zero or more `groups` (which can be called
  `sub-groups`), and a set of zero or more `datasets`. Note: In HDF5, these are also
  called `groups`.

  - `dataset`: A `dataset` is a structure that contains a set of zero or more `attributes` and a
  data aray (which may be multidimensional).  Note: In HDF5, these are also
  called `datasets`.

  - `record`: A `record` is a `group` (without any sub-groups) or a `dataset` that contains data on a physical quantity like particle
  charge or electric field. There are two types of `records`: 
    - `scalar records` hold scalar quantity
  values (like particle charge). If all the particles have the same charge, the value of the charge
  is stored as an attribute of the `record` and there is no associated data array. That is, the
  `record` is a `group`. If the particles have differing charges, the values are stored in an array
  of the `scalar record`. In this case the `scalar record` is a `dataset`.
    - `array records` hold a set of `datasets`. In this case the `record` is a `group`. 
      - Example: A `record` named `E` for holding electric field values may have three datasets holding
  the components of the field named `E/x`, `E/y`, and `E/z`.

  - `attribute`: An `attribute` is a variable associated with a `group` along with a
  value. Example: `snapshotPath` is a string variable associated with the root `/` group.

  - `snapshot level`: In the group hierarchy defined by this standard, the `snapshot level` is
  the level where the root group for a given snapshot
  is. For example, consider snapshot number 123 whose data is stored in `/data/123/`. Attributes and sub-groups
  stored in the group `/data/123/` are considered to be at `snapshot level`.

  - `particle/mesh record level`: In the group hierarchy defined by this standard, the
  `particle/mesh record level` is the
  level where particle and mesh data **records** are kept. For example, consider snapshot number 123 whose data is 
  stored in `/data/123/`. `Particle/mesh record level` is then considered to be anything sored in 
  `/data/123/particles/`, `/data/123/meshes/`, or any sub-groups thereof.

  - **Lattice**: A **lattice** is the arrangement of elements in a particle accelerator machine. The
  word **lattice** can also be applied to other machines as well.

  - **Global** coordinate system: The **global** coordinate system is a coordinate system that is
  independent of the the **lattice**.

  - **Lattice** coordinate coordinate system: The curvilinear coordinate system whose "longitudinal"
  coordinate (typically called **s**) typically runs through the nominal centers of the elements in the machine. 

Conventions
-----------

  - Left-handed coordinate systems are forbiden.


Naming Conventions
------------------

  - All names of **groups**, **records** and ** attributes** are only allowed to
                   contain the characters `a-Z`, the numbers `0-9` and the
                   underscore `_`.
    - Rationale: this avoids incompatibilities between file formats and
                 allows efficient parsing via regular expressions

  - Standard coordinate suffixes:
    - For *Cartesian* coordinates:  `x`, `y`, `z`.
    - Use `x` and `y` for Cartesian 2D, and use `x` for Cartesian 1D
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

  - The set of `groups` defined by this standard form a tree structure. The specification of
  where a group is in this tree structure follows standard Unix syntax with `/` denoting the
  Root group and with `/` also being used as the separator between groups. The only
  differnece between a Unix directory and a group in this standard is that here groups have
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


Root Group (path `/`) Attributes
-------------------------

Each file's *root* group (path `/`) has the following:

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
      - ` `: If not present or blank means no extensions are used.

 - `snapshotPath`
    - Type: Required *(string)*
    - Description: The common prefix for all data sets and sub-groups of a specific snapshot.
                   The string must contain zero or one instances of the string `%T` in it.
                   The actual paths to the snapshot base groups are constructed by replacing any occurrence
                   of `%T` with the integer value of the snapshot. E.g.,
                   `/data/Bunch%T/` for snapshot 10 becomes `/data/Bunch10/` (or perhaps `/data/Bunch0010/`, etc.).
    - Example: `/data/%T/`


 - `coordinateSystem`
    - Type Optional *(string)*
    - Description: Are particle coordinates in the "global" coordinate system are in the curvilinear
    coordinates of the lattice?
    - Allowed values:
      - `global` Global coordinate system. (Default.)
      - `lattice` Curvilinear coordinates of the lattice.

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
    files will be in the same group.
    - Examples:
        - `Run34_%T.h5`: From this, data files can have names like: `Run34_0002.h5`

  - The particle data is stored in the path `<snapshotPath>/particles` and the
meshes data is stored in the path `<snapshotPath>/meshes`. For example,
if the `snapshotPath` is `/data/%T`, then
the full meshes path for snapshot number 123 is `/data/123/meshes/` and
the full particles path is `/data/123/particles/`. These groups
are optional and if the `particles/` group is not present there is no particle data and
if the `meshes` one or the other is not present, this indicates that there is no
particle data or no mesh data.

  - The `particles/` and `meshes/` groups (if they exist) will
    contain one or more subgroups that represent groups of
    particles or groups of meshes. The naming of the subgroups is
    arbitrary. For example, if there are multiple
    bunches, particle and mesh data may be  grouped bunch-by-bunch so
    that the the full subgroup paths could look like
    `/data/123/particles/bunch1/`, etc. The grouping using
    subgroups is manditory even if there is only one group. In
    this case, the names may look like:
    `/data/123/particles/electrons/' or `/data/123/meshes/field/`.

Attributes for the `snapshotPath`
--------------------------------------

Each `snapshotPath` group can have the following attributes:

 - `timeOrigin`
   - Type: Optional *(float)*
   - Description: The time corresponding to this snapshot. Because at
                  one given snapshot, different quantities may be defined
                  at different times (e.g. in a staggered code), this time is
                  defined as a global reference time for this snapshot. This
                  ambiguity is then resolved at the *particle/mesh record* level
                  where each quantity has an attribute `time` which
                  corresponds to its offset with respect the reference `timeOrigin`.
                  `timeOrigin` can also be stored at the *particle/mesh record* level in which case it may
   not be specified at the `snapshotPath` level.
   - Example: In a staggered PIC code, the `timeOrigin` attribute can be the time at
              which the electric field is defined, and the magnetic field would
              then have a non-zero `time`.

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


Mesh Root Records
------------------

A **mesh root** record is a sub-group of `meshes/<sub-group>/`. Possible **mesh root** records are:

  - `E`: Electric field record.
  - `B`: Magnetic field record.
  - `J`: Electric current record.
  - `rho`: Charge density record.
  - `A_mag`: Magnetic vector potential record.
  - `phi_E`: Electric scalar potential record.

  - Example: `meshes/bunch1/B`


### Required Attributes for each **mesh root** group

  - `geometry`
    - Type: Required *(string)*
    - Description: geometry of the mesh of the mesh.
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
    - Type: 1-dimensional array containing N *(float)*
            elements, where N is the number of dimensions in the simulation
    - Description: start of the current domain of the simulation (position of
                   the beginning of the first cell) in simulation units
    - Advice to implementors: the order of the N values must be identical to
                              the axes in `axisLabels`

    - Example: `(0.0, 100.0, 0.0)` or `(0.5, 0.5, 0.5)`

  - `gridUnitSI`
    - Type: *(float)*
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

Particle Root Records
---------------------

A **particle root** records is a sub-group of `particles/<sub-group>/`. Possible **mesh root** records are:

  - `position/` + components such as `x`, `y`, `z`
    - Type: Required. Each component is a *(float)*
    - Description: The position of the particles relative to the
                   `positionOrigin` attribute.
    - `positionOrigin` attribute: The optional `positionOrigin attribute specifies the Cartesian (x, y, z) origin from which the
    position is measured with respect to. Notice that `positionOrigin` is always in Cartesian
    coordinates independent of the the coordinants used for `position`.
  

  - `charge`
    - Type: Required *(float)*
    - Description: The charge of the particles.

  - `mass`
    - Type: Required *(float)*
    - Description: The mass of the particles.

  - `momentum/` + components such as `x`, `y`, `z`
    - Type: Required. Each component is a *(float)*
    - Description: The mass of the particles relative to the `momentumOrigin`.
    - `momentumOrigin` attribute: The optional `momentumOrigin attribute specifies the Cartesian (x, y, z) origin from which the
    momentum is measured with respect to. Notice that `momentumOrigin` is always in Cartesian
    coordinates independent of the the coordinants used for `position`.

  - `weighting`
    - Type: Optional *(float)*
    - Description: The "macro" weight assigned to the particles.

  - `time`
    - Type: Optional *(float)*
    - Description: The time of the particles relative to the `timeOrigin` attribute.
    - `timeOrigin` attribute: The optional `timeOrigin` attribute specifies the origin from with the
    time is measured with respect to.

  - `id`
    - Type: Optional *(int)*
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

To allow data to be written in the "natural" units that a program uses for computation, the standard 
provides a conversation factor called `SI_ConversionFactor`
to transform the value into the corresponding quantity in the International System of
Units (SI).

For each `mesh` or `particle` `record` and their `components` the following
attributes must be added:

### Possible Attributes for each `Record Component`

Reminder: For scalar records the `record` itself is also the `component`.

  - `SI_ConversionFactor`
    - Type: Optional *(float*)
    - Description: a conversation factor to multiply data with to be
                   represented in SI. The default value is 1.
    - Rationale: can also be used to scale a dimension-less `component`.
    - Example: `2.99792e8`

### Attributes for each `Record`

  - `unitDimension`
    - Type: Required array of 7 *(float)*
    - Description: powers of the 7 base measures characterizing the record's
                   unit in SI (length L, mass M, time T, electric current I,
                   thermodynamic temperature theta, amount of substance N,
                   luminous intensity J)
    -Rationale: this allows to implement automated record detection,
                 identification and compatibility checks, independent of
                 specific names or string representations.
    -Rationale: if the `record` is dimension-less, such as an index, set this
                 to `(0, 0, 0, 0, 0, 0, 0)`
    - Advice to implementors: implement a lookup table for the most common
                              quantities/units in your simulation, e.g.,
                              electric field strengths, mass, energy, etc.
                              in the respect of the power of the base units
                              given here
    - Examples:
      - "m / s" is of dimension `L=1` and `T=-1`,
        store array `(1, 0, -1, 0, 0, 0, 0)`
      - "N = kg * m / s^2", store array `(1, 1, -2, 0, 0, 0, 0)`
      - magnetic field: "T = kg / (A * s^2)", store array
                        `(0, 1, -2, -1, 0, 0, 0)`
      - electric field: "V/m = kg * m / (A * s^3)", store array
                        `(1, 1, -3, -1, 0, 0, 0)`

  - `unitsOfMeasurement`
    - Type: Optional *(string)*
    - Description: String representing the units of measurement that can be used when displaying the
    data. This is not used for any computations but is useful for humans
    looking at a data file and can be used by a program displaying the contents of a data file.
    - Examples: 'eV/m', 'mm/hour'

  - `time`
    - Type: Optional *(float)*
    - Description: the offset between the time at which this record is
                   defined and the `timeOrigin` attribute of the `snapshotPath` level.
                   This should be written in the same unit system as `timeOrigin`
                   (see `snapshotPath`; i.e., it should be multiplied by
                   `timeUnitSI` to get the actual time in seconds.)
    - Example: In a staggered PIC code, if `timeOrigin` is chosen to correspond to
               the time at which the electric field is defined, and if `dt`
               is e.g. 1.e-5, `time` would be 0.5e-5 for the magnetic
               field and 0. for the electric field.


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

`shape` is a 1-dimensional array of `N` *(int)* elements, where `N` is the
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
              and standard attributes, e.g., `SI_ConversionFactor`
      - `y/`: sub-group with attributes `value=<C1>`, `shape=array(..., ...)`
              and standard attributes, e.g., `SI_ConversionFactor`
      - `z`: data set with standard attributes, e.g., `SI_ConversionFactor`
  - The `mesh` record for a temperature field `T` is constant
    - `<snapshotPath>/<meshesPath>/T/`: record group with attribute `value=<C0>`,
                                  `shape=array(...)` and standard attributes,
                                  e.g., `unitDimension` and `SI_ConversionFactor`
  - The `particle` record `charge` for the particle species `electrons` is
    constant
    - `<snapshotPath>/<particlesPath>/electrons/charge/`: record group with attribute
                                                    `value=-1.0`,
                                                    `shape=array(...)` and
                                                    standard attributes, e.g.,
                                                    `SI_ConversionFactor=1.60217657e-19` and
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
  - [This list is obviously not complete. Please feel free to add names...]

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
