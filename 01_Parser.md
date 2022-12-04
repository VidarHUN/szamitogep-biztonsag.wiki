# CAFF Parser documentation

This components is responsible for the parsing of CAFF files. The input is parsed byte-by-byte, and stores the metadata and pixel data in structures compatible to the description of CAFF files. Only files that satisfy the provided requirements are processed, the program exits on invalid inputs. The extracted metadata are then stored in a JSON file, the animation is saved to a GIF file. 

## The structure of the [code](https://github.com/VidarHUN/szamitogep-biztonsag/tree/master/parser)

- main.cpp
- ciff.h
- caff.h
- parser.hpp
- parser.cpp

### External header files (not detailed)

- [json.hpp](https://json.nlohmann.me/home/releases/)
- [extern/gif-h](https://github.com/charlietangora/gif-h)

## Descriptive structures (ciff.h, caff.h)
These header files contain the structures based on the provided descriptions for CIFF/CAFF files. The structures help in processing data in a user friendly fashion, and include structures for the different headers (CiffHeader, CaffHeader) and the different block found in CAFF files (CaffCredits, CaffAnimation).

## The parser (parser.hpp, parser.cpp)

### ParsedInfo structure
The description of the processed file, contains the structures explained above (or pointers in case of a need for dinamically allocated memory). It follows a tree structure, this object is the root.

### CAFFParser class
The class implements the processing of the CAFF file.

#### Some important methods
##### _parse_file_
The only public method, it reads and processes the file given as a parameter. It reads each block individually, after a successful Header and Credits block the specified amount of Animation block are processed. If successful, a ParsedInfo object containing all parsed informatino is returned.

##### _next_block_info_ és _next_block_
These methods read the type and the length of the next block, and the next block itself with the specified length, respectively.

##### _parse_header_ és _parser_ciff_header_
Verification of Magic bytes, the processing of header data with verification (e.g. block length). In case of the CIFF header, the trailing character of the tags block is also inspected.

##### _parse_credits_
Processing of the Credits block. In addition to the verification of the block length, the time and date information also undergo validation.

##### _parse_animation_
The processing of an animation block consists of two steps:
- interpret the CIFF header
- read and store the raw pixel data

##### Additional helper functions
For the parts containing texts in the CIFF header, and the correct conversion of the bytes scanned some helper methods/functions can also be found.

## Testing

### AFL
Fuzzing with AFL included files that were modified in different parts of the metadata blocks to be invalid. The program successfully stops throwing the correct exception.
![AFL testing with different exceptions](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/parser/doc/afl.png)



### Valgrind
Successful dynamic tests on valid and invalid inputs. In cases where there was a problem with memory allocation (e.g. invalid size written in the file) even Valgring showed an error, but these cases are covered too with exceptions, so the program itself exits with an error code.

![Valgrind with valid input](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/parser/doc/valgrind.png)
![Valgrind with invalid input](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/parser/doc/valgrind2.png)




