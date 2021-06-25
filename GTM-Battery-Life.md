The official GTM spec sheet states the battery life as follows:
|||
|---|---|
| Battery Capacity | 589mAh |
| Battery Life (Standby) | 27 hours |
| Battery Life (Nominal**) | 24 hours |

** Depends on number of units in the network, number of hops, and how often transmission occurs

---

## The problem

When tested in isolated conditions (two units, a few test messages sent manually, no relaying), the observed run time is close to the advertised values. This may lead some naive users, including myself, to **incorrectly** estimate a power budget of "about 600mAh/day".

Unfortunately, this naive estimate breaks down rapidly under real-life use scenarios, with observed run times less than 15 hours from a fully charged battery, prompting a re-evaluation of the power budget under more realistic testing conditions.

### Why does it matter?

A realistic power budget is important for operators of unattended relays, who require reliable uninterrupted operation, but also for regular users who rely on goTenna as the primary method of communication under difficult conditions (disaster relief, search & rescue etc)

## Modeling

In modeling the power consumption, there are a few non-obvious factors to consider:

**Effective battery capacity** - by design (no DC-DC booster), the GTM board can not operate at battery voltages below 3.3V, which limits the battery operating range to approx. 4.2 - 3.3V ; this results in an *effective* battery capacity lower than the *rated* mAh capacity (which is for the full discharge cycle, typically 4.2 - 2.8V).

**GTM device’s power consumption** is a function of several elements:
1) idle consumption of the board (mainly CPU, Bluetooth and assorted circuitry)
2) LED indicator, particularly the white LED cluster
3) UHF radio subsystem, particularly high-power TX

The first element is relatively constant. The other two depend strongly on network activity (the user’s own activity, but also everybody else’s).

Based on the above, I propose a more realistic current consumption model as a linear function of Tx volume:

`I = m * TxRate + b`

where:
- `b` is the current consumption in the complete absence of network activity,
- `TxRate` is the average number of (average size) messages transmitted (initiated or relayed) per unit of time, and 
- `m` is an empirical constant, to be determined experimentally. 

The linear model has performed well in preliminary tests with the built-in battery, for message rates between 0-15 messages/minute, however more testing with higher capacity batteries is necessary.