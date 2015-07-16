## Reading and writing CIF/PDB files (**CifReaderWriter**)
This app allows to read and wirte both file formats (CIF and PDB) using few options. The main function is to convert a PDB file in a CIF file or vice versa.

Write in the console:

    CifReaderWriter -i input.pdb -o output.cif

to convert a PDB in CIF.

Write in the console:

    CifReaderWriter -i input.cif -o output.pdb

to convert a CIF in PDB.

It is also possible to use the same file format for input and output file, but in this case the result is a filter of the input file with the information stored by Biopool library.

## Editing CIF file (**CifEditor**)
This app allows sequential manipulation of protein structure backbone torsion angles.
It has only two parameters which are the input and output files:

    CifEditor input.cif output.cif

When started, it loads the protein present in the input file and first asks to the user to choose an aminoacid to modify and then asks to change the angles values:

    Aminoacid# or -1: 1
         1  ILE
    Phi=   -77.5058  new phi or 999:   999
    Psi=   110.298   new psi or 999:   999
    Omega= -178.945  new omega or 999: 999

The _999_ value doesn't modify the angle and the _-1_ value forces the termination of the apps.

## Shifting the protein residues (CifShifter)
This app allows to shift all residues in file by fixed offset:
* positive residue
* negative residue
* positive atom
* negative atom

Each value is specified passing an option in the command line; an example to run the app is the next:

    CifShifter -i input.cif -o output.cif -p 5

The output is the protein with all the residues sequence number shifted by the given offset.

## Adding missing oxygen atoms (CifCorrector)
This app adds missing oxygen atoms to protein structure backbones if is necessary.
It is sufficient to run the app with the input file:

    CifCorrector input.cif

The protein is loaded, modified and writed in the same input file.

## Get the secondary structure (CifSecondary, Cif2Secondary)
This apps is build to get the protein secondary structure in three different ways:
1. the first (inaccurate) is just parsing the HELIX and SHEET fields in the PDB file,
2. the second is to infer the secondary structure from torsional angles,
3. the third is to use an implementation of the DSSP algorithm.

The app has many option, this is an example:

    CifSecondary -i input.cif -o output.cif -s 3

In this case the option _s_ specify to use the DSSP algorithm to find the secondary structure.
