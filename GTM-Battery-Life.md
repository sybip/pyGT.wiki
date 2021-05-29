The official GTM spec sheet states the battery life as follows:
|||
|---|---|
| Battery Capacity | 589mAh |
| Battery Life (Standby) | 27 hours |
| Battery Life (Nominal**) | 24 hours |

** Depends on number of units in the network, number of hops, and how often transmission occurs

When tested in isolated conditions (two units, a few test messages sent manually, no relaying), the observed run time is close to the advertised values. This may lead some naive users, including myself, to **incorrectly** estimate a power budget of "about 600mAh/day".

Unfortunately, this naive estimate breaks down rapidly under real-life use scenarios, with observed run times less than 15 hours on a fully charged battery, prompting a re-evaluation of the power budget under more realistic testing conditions.

### Why does it matter?

A realistic power budget is important for operators of unattended relays, who require reliable uninterrupted operation, but also for regular users who rely on goTenna as the primary method of communication under difficult conditions (disaster relief, search & rescue etc)

## Test results

| Battery | Chem | mAh | Size(mm) | Obj/min(Rx/Tx) | Run(h) | Notes |
|---|---|---|---|---|---|---|
| AEC642147 | LiPo | 589 | 6.4 x 20.8 x 46.5 | 60 / 6 | 14.5 | original built-in battery |
| 2 x 18650 (nn) | LiIon | 5200 | 2 x (18 x 18 x 65) | 60 / 6 | 158.5 <br />(>6.5 days) | generic 2600mAh 18650 batteries |
