# Parsing a CIF file (CifLoader)

Biopool uses the **CifLoader class** to load CIF files. By default it loads all **standard residues** and hetero atoms excluding nucleotides and water molecules. When possible it also tries to place **hydrogen atoms** to every amino acid included in the spacer and determine the secondary structure with the DSSP algorithm.
The simplest way to load a CIF into a **Protein object** is:
  
    #include <CifLoader.h>
    #include <Protein.h>
    #include <iostream>

    using namespace Victor; 
    using namespace Victor::Biopool;

    int main(int argc, char* argv[]) {

       string inputFile = "MyCifFile.cif";
       ifstream inFile(inputFile.c_str());
       CifLoader cl(inFile);    // creates the CifLoader object

       Protein prot;            
       prot.load(cl);         // creates the Protein object
    }

A complete explanation about generating new projects is available in the corresponding [Creating a new project](https://github.com/MPez/Victor/wiki/Tutorial) section.

# Writing a CIF file (CifSaver)

Biopool uses the **CifSaver class** to save CIF files. It saves all the information loaded with the **CifLoader class** in the standard CIF format. The **Protein object** must exist and has to be loaded before saving it.
The simplest way to save a CIF into an output file is:

    #include <CifSaver.h>
    #include <Protein.h>
    #include <iostream>

    using namespace Victor; 
    using namespace Victor::Biopool;

    int main( int argc, char* argv[] ) {

       Protein prot;            // must exist and be loaded
     
       ...
  
       string outputFile = "MyCifFile.cif";
       ofstream outFile( outputFile.c_str() );
       CifSaver cs(inFile);    // creates the CifLoader object
     
       prot.save( cs );         // saves the Protein object
    }