# JSON file format specification

This article explains how are structured JSON files which TDUF generates from TDU binary file, or TDUF uses to generate a binary file back.

## Why JSON format?

As it's a common and secure way to view and edit contents of a file; original game files are binaries, thus they need hexadecimal editors to be edited.

Moreover, JSON files can be easily read/written from a ton of programming languages. Binary parsing still works but requires large algorithms. TDUF goal is to make it for you.

## How does this work?

File parsing/writing rely on 3 points:

- original file (binary) you want to view or edit, ofc
- a structure file (again, another JSON file!)
- TDUF CLI or another compliant tool (TDUF File Editor in the future if life permits it...)

Here we're not dealing with details of JSON structure files. When needed, you shall head to [[HERE|Reverse-Engineering-Structure]].
