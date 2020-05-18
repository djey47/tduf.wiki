# JSON file format specification

This article explains how are structured JSON files which TDUF generates from TDU binary files, or uses to generate binary files back.

## Why JSON format?

As it's a common and secure way to view and edit contents of a file - even with a notepad; original game files are binaries, thus they need hexadecimal editors to be processed.

Moreover, JSON files are supported by a ton of programming languages. Binary parsing still works but requires large algorithms. So, TDUF's goal is to make it for you.

## How does this work?

File parsing/writing rely on 3 mandatory parts:

- original file (binary) you want to view or edit, ofc
- a structure file (again, another JSON file!)
- TDUF CLI and/or another compliant tool (TDUF File Editor in the future if life permits it...)

Here we're not dealing with details of JSON structure files. When needed, you shall head to [[HERE|Reverse-Engineering-Structure]].

### Parsing binary files
TDUF's FileTool provides **jsonify** operation.

### Writing binary files back
TDUF's FileTool provides **applyjson** operation.

## File contents

### Contents tree

### Special fields

#### Meta

#### Links
