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
