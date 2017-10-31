# File specification:
x, y, z are defined in [m]
px, py, pz are in Momentum defined as: gamma*beta


## File
 - Attribute
   - Header Describing the file structure
  - Groups with individual names

For each writing of a group the parser checks if the attribute *Header* exists if not it creates a header file containg info about the individual values and columns.

## Group
The parser creates the following attributes for the group. It first tries to get them from the structure. If this fails it calculates them according to the definition below.
### Attributes
Names | dtype | shape | How to calc when not given | Description  
:---:|:---:|:---:|:---|:---
Reference | double | (6) | Mean for each dimension | Reference position in [*x, px, y, py, z, pz*]
Min | double | (6) | Minimum for each dimension | Minumum for each dimension in [*x, px, y, py, z, pz*]
Max | double | (6) | Maximum for each dimension | Minumum for each dimension in [*x, px, y, py, z, pz*]
First order moments | double | (6, 6) | See description | <p_i> for all dimensions
Second order moments | double | (6, 6) | See description | <(p_i - <p_i>)(p_ii - <p_ii>)> 
Third order moments | double | (6, 6, 6) | See description | <(p_i - <p_i>)(p_ii - <p_ii>)(p_iii - <p_iii>)> 
s | double | (1) | NaN | Distance from beginning
q | double | (1) | NaN | Total charge
n particles | uint 64 | (1) | number of particles| Number of particles
Description | string | max 255 | '' | Descriptive string, will be converted to ASCII
Element index | int 64 | (1) | -1 | Element index

### Datasets
Names | dtype | description | required 
:---:|:---:|:---|:---
x  | double  | *x* [m] with respect to reference | required
px  | double | *px* [beta_x*gamma] with respect to reference | required
y  | double  | *y* [m] with respect to reference | required
py  | double | *py* [beta_y*gamma] with respect to reference | required
z | double | *z* [m] with respect to reference | required
pz | double | *pz* [beta_z*gamma] with respect to reference | required
ID | uint 64 | Unique particle ID | required
Species | string max 255 | Particle type | optional
Status | bool | Particle status (0 = alive, 1 = dead) | optional
Weight | double | Amount of particles | optional
Spin(3) | double | (x, y, z) components | optional

The dumper is assured to raise an exception when writing if:
- Data is not 1D (ValueError)
- Data is not castable to the defind datatype (TypeError)
- All vectors have the same length (ValueError)
 

Particle Types:
Names for particles are taken from the Particle Data Booklet. For molecules we follow the chemical structure which is followed by the molecular charge given in +/-
* H2O+
* @M37.5+       Unknown molecule with given mass
* #12C+         Atom: Carbon-12
* #235UF6-      Molecule where U is defined isotope
* CH2@M37.5-    Known molecule with specified mass

## Proposed implementation in Python:
Sublcass *H5py.File*
### create_group(name='Bunch', **data)
##### Input
Name | Description
:---:| ---
Name | Name of the group, if group already exist dumper is assured to raise an exception (ValueError). 
Data | Is required to have at least all the values defined in *Datasets*. If attributes are decleared they are taken otherwhise they are calculated according their definition in *Attributes*
##### Output
Like for the baseclass it returns the group.

# SDDS binding:
- Does not write Species or Status
- Forces reference particle to [0, 0, 0, 0, 0, mean momentum] by default
- Following values can be specifically defined: Reference particle, q, s, description
- When read discard Species
- Dump each particle with Status != Alive when Status is defined