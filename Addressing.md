The complete internal representation of a goTenna address is 12 bytes long and contains 5 elements: an 8-bit Class ID, a 16-bit App ID, a 6-byte GID, an 8-bit tag and a 16-bit hash. 

Example: `00 3fff 55:55:55:55:55:55 aa 58e4`

Most functions and data structures, however, use shortened versions of this format, with one or more fields excluded for redundancy reasons. 

## Class ID

## App ID

## GID (goTenna ID)

## Extra Tag

## Hash
