# Available operations

## TDU Banks (.bnk)
- **bankinfo**: gives information about a BNK file
- **unpack**: extracts all contents from BNK file, respecting embedded hierarchy
- **repack**: puts extracted contents back to BNK file.

## Generic
- **jsonify**: converts a supported TDU file to JSON file, allowing it to be edited.
- **applyjson**: writes a json back to TDU file.

## Special ops
- **encrypt**: transform file contents with XTEA algorithm - used by some (db, btrq, playersave...)
- **decrypt**: make XTEA encrypted TDU file readable again.

# Dedicated tutorials
* [[Working with TDU Banks (BNK)|Banks-CLI]]
* [[Reverse Engineering|Reverse-Engineering]]
