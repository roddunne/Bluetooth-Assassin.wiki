Identification:

Three fields from the beacon's "broadcast" can be used to identify the beacon.

The UUID identifies the beacons as "ours".  These must match.  All other can be ignored.

The major can be used to identify the game instance.  These must match.  The client can ignore other games.

The minor can be used to identify the player.  These must differ.  The Estimote cloud should not permit the three fields to be same on different beacons.

Settings:

The UUID has been set to DEADDEAD-DEAD-DEAD-DEAD-D1ED1ED1ED1E
The Major is set to 1.
The Minors will be purple=1, blue=2 and green=3

Power etc
We can perform a pseudo-binary search to estimating usable beacon power for gameplay.  We are willing to p*ss away battery life for the hackathon if we get better detection and range estimate results.  The Estimotes come set to their lowest settings to max out the battery.  Alas, at this setting, they are barely detectable, on the few Android devices we tested, if placed in a bag.

First settings

Tx: Normal(-8 dBm) Range ~30m (medium)
Advertising Interval: 497ms (medium)
Estimated battery: 21 months
















