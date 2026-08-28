CSE321 Lab Term Project - Summer 2026
SimpleFS: Implementation of a Simple File System in C

Group Number:  [FILL IN]
Student IDs / Names:
  - Suriya Jannat Mim       - 22201178
  - Siam Rahman Saajin      - 23101312
  - Sraboni Akter           - 22101432

-----------------------------------------------------------
COMPILATION
-----------------------------------------------------------
gcc -Wall -Wextra -std=c11 simplefs_builder.c -o simplefs_builder
gcc -Wall -Wextra -std=c11 simplefs_adder.c -o simplefs_adder

Both compile cleanly with no warnings under -Wall -Wextra -std=c11.

-----------------------------------------------------------
EXECUTION EXAMPLES
-----------------------------------------------------------
./simplefs_builder --image disk.img
./simplefs_adder --input disk.img --file test1.txt
./simplefs_adder --input disk.img --file test2.txt
./simplefs_adder --input disk.img --file test3.txt

Inspecting the image:
xxd disk.img
xxd -s 4096  -l 16 disk.img   (inode bitmap)
xxd -s 8192  -l 16 disk.img   (data bitmap)
xxd -s 16384 -l 128 disk.img  (root directory: . and ..)

-----------------------------------------------------------
IMPLEMENTATION DESCRIPTION
-----------------------------------------------------------
simplefs_builder.c
- Creates a 262144-byte (64 x 4096) image, zero-filled.
- Fills the superblock (magic 0x53465331, block size 4096, 64 total
  blocks, 32 inodes, and the fixed block numbers for the inode
  bitmap, data bitmap, inode table, and data region) and writes it
  to Block 0.
- Sets bit 0 of the inode bitmap (inode 1 = root) and bit 0 of the
  data bitmap (Block 4 = root's data block).
- Initializes the root inode (type = directory, links = 2,
  size = 128, direct[0] = 4) and writes it to inode-table slot 0
  in Block 3.
- Writes the "." and ".." directory entries (both pointing to
  inode 1, type = directory) into Block 4.

simplefs_adder.c
- Reads and validates the superblock (magic number check).
- Validates the source file: must exist, must be <= 12288 bytes,
  and its name must be <= 58 characters.
- find_free_inode() scans inode-bitmap bits 0..31 for the first
  free bit and returns the corresponding inode number (index + 1).
- find_free_data_block() scans data-bitmap bits 0..59 for the first
  free bit and returns the corresponding absolute block number
  (DATA_REGION_BLOCK + index), implementing first-fit allocation.
- filename_exists() and find_free_directory_entry() walk the 64
  possible root-directory slots (skipping "." and ".." for the
  latter) to reject duplicate names and find an empty slot.
- required_blocks is computed with ceiling division
  ((size + BLOCK_SIZE - 1) / BLOCK_SIZE); a 0-byte file needs 0
  blocks.
- The required number of data blocks is allocated first-fit and
  marked in an in-memory copy of the data bitmap, then the source
  file is copied into those blocks 4096 bytes at a time using a
  zero-initialized buffer so the final partial block is zero-padded.
- A new inode is built (type = file, links = 1, actual size, and
  up to 3 direct pointers to the allocated blocks) and written to
  its inode-table slot.
- The inode bitmap bit for the new inode and the data bitmap bits
  for the newly allocated blocks are persisted to disk.
- A new 64-byte directory entry (inode number, type = file,
  null-terminated name) is written into the free root-directory
  slot found earlier.
- The root inode's size field is incremented by sizeof(dirent_t)
  (64 bytes) to reflect the new entry and rewritten to disk.

-----------------------------------------------------------
CONTRIBUTION OF EACH GROUP MEMBER
-----------------------------------------------------------
- Suriya Jannat Mim (22201178): simplefs_builder.c implementation
  (superblock initialization, inode/data bitmap setup, root inode and
  directory entries), testing and verification with hexdump/xxd,
  README documentation.
- Siam Rahman Saajin (23101312): simplefs_adder.c core allocation
  logic (first-fit inode and data-block allocation, block-count
  calculation, file-data copying).
- Sraboni Akter (22101432): simplefs_adder.c directory logic
  (duplicate-name detection, free directory-entry search, directory
  entry creation, root inode size update) and error-handling
  verification across all required test cases.

-----------------------------------------------------------
TESTING PERFORMED
-----------------------------------------------------------
All test cases from the project specification (Section 19) were run
and produced the expected results:
- Empty-image creation: disk.img is exactly 262144 bytes.
- Superblock bytes match the required field values (magic bytes
  31 53 46 53 at offset 0, etc.).
- Inode bitmap byte 0 = 0x01 after build, 0x03 after adding one file.
- Data bitmap byte 0 = 0x01 after build, 0x03 after one file,
  0x07 after a 5000-byte (2-block) file.
- Root directory contains "." and ".." entries pointing to inode 1.
- File contents verified byte-for-byte in the correct data block.
- A 12288-byte file is accepted; a 12289-byte file is rejected.
- Adding test1.txt, test2.txt, test3.txt in sequence assigns
  inodes 2, 3, 4 respectively (first-fit).
- Re-adding a file that already exists is rejected with
  "Error: file already exists in SimpleFS."
- Adding a non-existent source file is rejected with
  "Error: source file not found."
- Running the adder against a non-existent image is rejected with
  "Error: file-system image not found." with no crash.
- Exhausting all 32 inodes correctly reports
  "Error: no free inode available." instead of crashing.

-----------------------------------------------------------
KNOWN LIMITATIONS / PROBLEMS
-----------------------------------------------------------
- As specified, SimpleFS supports only the root directory (no
  subdirectories), no file deletion/renaming, no indirect blocks,
  and a maximum of 31 user files (32 inodes minus the root).
- No known bugs within the scope of the specification; all
  required error-handling cases in Section 20 are implemented.
