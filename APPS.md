## Reading and writing CIF/PDB files (**CifReaderWriter**)
This apps allows to read and wirte both file formats (CIF and PDB) using few options. The main function is to convert a PDB file in a CIF file or vice versa.

Write in the console:

    CifReaderWriter -i input.pdb -o output.cif

to convert a PDB in CIF.

Write in the console:

    CifReaderWriter -i input.cif -o output.pdb

to convert a CIF in PDB.

It is also possible to use the same file format for input and output file, but in this case the result is a filter of the input file with the information stored by Biopool library.

## Editing CIF file (**CifEditor**)
This apps allows sequential manipulation of protein structure backbone torsion angles.
It has only two parameters which are the input and output files:

    CifEditor input.cif output.cif

When started, it loads the protein present in the input file and first asks to the user to choose an aminoacid to modify and then asks to change the angles values:

    Aminoacid# or -1: 1
         1  ILE
    Phi=   -77.5058  new phi or 999:   999
    Psi=   110.298   new psi or 999:   999
    Omega= -178.945  new omega or 999: 999

The _999_ value doesn't modify the angle and the _-1_ value forces the termination of the apps.

## Moving the protein residues (CifMover)



## Shifting the protein residues (CifShifter)

This apps allows to shift all residues in file by fixed offset:
* positive residue
* negative residue
* positive atom
* negative atom

The output is the protein with all the residues sequence number shifted by the given offset.

## Adding missing oxygen atoms (CifCorrector)

## Convert CIF file into SEQ file (Cif2Seq)

## Get the secondary structure (CifSecondary, Cif2Secondary)