# Operating frequencies
(source: version 1.1.8 [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) commands `set_region` and `dumpfreqs`)

| region | min freq | max freq | power| chans | channel step | control chans | data chans |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 (US, CA) | 902500000 | 927500000 | 1W | 51 | 500000 | 1 25 49 | 7 42 41 46 48 45 11 18 6 2 26 13 19 39 37 43 10 15 20 50 16 21 32 22 23 0 40 9 35 33 28 34 24 31 17 30 27 44 14 4 3 29 38 36 5 12 8 47 |
| 2 (EU) | 869425000 | 869625000 | 0.5W | 5 | 50000 | 0 4 | 1 2 3 |
| 4, 5 (AU, NZ) | 915500000 | 927500000 | 1W | 25 | 500000 | 1 12 23 | 7 11 18 6 2 13 19 10 15 20 16 21 22 0 9 24 17 14 4 3 5 8 |
| 6 (??) | 920500000 | 924500000 | 0.5W | 9 | 500000 | 0 8 | 7 6 2 1 4 3 5 |

Regions 0, 3, 7, 8, 9 were rejected as `invalid region, defaulted to 1`.

# Modulation

The modulation is GFSK with a bitrate of 24000 bps.

# Packet types

| name | type | definition | size | format | on chan | notes |
| --- | --- | --- | --- | --- | --- | --- |
| SYNC | 1 | | 15 | fixed | CTRL | |
| ACK | 3 | [delivery acknowledgement](https://github.com/sybip/pyGT/wiki/Message-Acknowledgement-(ACK)) | 15 | fixed | CTRL | |
| DATA | 2 | | < 103 | data | DATA | |
