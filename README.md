## FAT-12 Filesystem Reader
---------------------

Rylee Glover
Mar 31, 2025

# Description:
This project implements a FAT-12 filesystem reader in C. The program allows users to mount a FAT-12 disk image, navigate its structure, and read files from the root directory. The implementation supports commands to dump the FAT table, list root directory entries, search for files, and read data from files. The FAT-12 filesystem is commonly used in embedded systems and small storage devices, and this project focuses on reading and navigating the filesystem.

# How It Works:
Boot Block Parsing:
The program starts by reading the boot block of the FAT-12 filesystem. The boot block contains critical information such as the location of the FAT table, root directory, and data blocks. The fat12fsLoadBootBlock() function parses this information and initializes the filesystem structure.

FAT Table:
The FAT (File Allocation Table) is loaded into memory for quick access. The FAT table is used to track the allocation status of data blocks and to navigate the block chains of files. The fat12fsGetFatEntry() function retrieves FAT entries, which are used to determine the next block in a file's chain.

Root Directory:
The root directory is loaded into memory and can be searched for files. The fat12fsSearchRootdir() function performs a case-insensitive search for files in the root directory. Each directory entry contains metadata such as the file name, extension, attributes, and the starting block of the file.

File Reading:
Files are read by following the block chain in the FAT table. The fat12fsReadData() function reads data from a file and writes it to a buffer. The function ensures that only valid data is read and handles partial block reads.

Commands:
The processCommands() function handles user commands in an interactive shell. Supported commands include:

f: Dump the FAT table.

r: List the root directory entries.

d <filename> <start> <len>: Read data from a file.

v <direntry index>: Verify the integrity of a file.

b <base>: Switch the input number base (16 for hex, 10 for decimal).

q: Quit the program.

Data Structures:
fat12fs_BOOTBLOCK: Represents the boot block of the FAT-12 filesystem.

fat12fs_DIRENTRY: Represents a directory entry in the root directory.

fat12fs: Contains metadata about the mounted filesystem, including pointers to the FAT table and root directory.

# Compilation and Execution:

To compile:
    make

To run:
    ./fat12reader <diskimage>
    
<diskimage>: The FAT-12 disk image file (e.g., diskimage.fd0).
