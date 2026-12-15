# Check this record yourself

## 1. When a forecast existed

Git commit times are self-settable, so they prove nothing alone. The proof is
the OpenTimestamps file for the commit.

1. Find the commit that added a forecast file:
   `git log --diff-filter=A --format="%H %cI" -- reports/forecast/<date>/<HH>_h3.parquet`
2. Install the open-source client: `pip install opentimestamps-client`
3. Run `ots info proofs/mirror/<commit>.sha.ots`. It names a Bitcoin block.
4. Look that block up on any public explorer, such as mempool.space. The
   commit, and every file in it, existed no later than that block.

`proofs/mirror/<commit>.sha` is a text file holding the commit ID, and it is
what was stamped. If the output names no block yet, the proof is still pending;
this normally takes a few hours. `ots upgrade` fetches the confirmation.

With your own Bitcoin node, `ots verify` does the whole check.

**What this does not prove:** a block can be mined hours after the commit, so
for short horizons it can fall after the forecast hour. For those files the
block shows the file was not changed later, and the claim that it was early
rests on the commit time. Check each file you rely on.

## 2. Whether a forecast was right

Compare the rows with `probability >= 0.7` with a source we do not control:

- [GPSJam](https://gpsjam.org) publishes daily interference maps built from
  aircraft reports.
- Aviation authorities publish GPS-interference NOTAMs. EUROCONTROL's EAD and
  the FAA's NOTAM Search are public. A NOTAM is a declaration for an area and
  a period, not an hourly measurement.
