# Physical
- 4.2" x .9" x 1.3" (106.5 x 18 x 33 mm)
- Weight: 1.7 oz (48 g)

# Visual
The [FCC application](https://fccid.io/2ABVK80085/) has [external](https://fccid.io/2ABVK80085/External-Photos/External-photos-3233944) and [internal](https://fccid.io/2ABVK80085/Internal-Photos/Internal-photos-3233945) photos. 

# Operating frequencies
(source: version 1.1.8 [serial console](https://github.com/sybip/pyGT/wiki/GTM-Serial-Console) commands `set_region` and `dumpfreqs`)

| region | min. freq | max. freq | chans | chan frequency | ctl chans | data chans |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (US, CA) | 902500000 | 927500000 | 51 | 902500000+500000*c | 1 25 49 | 7 42 41 46 48 45 11 18 6 2 26 13 19 39 37 43 10 15 20 50 16 21 32 22 23 0 40 9 35 33 28 34 24 31 17 30 27 44 14 4 3 29 38 36 5 12 8 47 |
| 2 (EU) | 869425000 | 869625000 | 5 | 869425000+50000*c | 0 4 | 1 2 3 |
| 4, 5 (AU, NZ) | 915500000 | 927500000 | 25 | 915500000+500000*c | 1 12 23 | 7 11 18 6 2 13 19 10 15 20 16 21 22 0 9 24 17 14 4 3 5 8 |
| 6 (??) | 920500000 | 924500000 | 9 | 920500000+500000*c | 0 8 | 7 6 2 1 4 3 5 |

Regions 0, 3, 7, 8, 9 were rejected as `invalid region, defaulted to 1`. 
