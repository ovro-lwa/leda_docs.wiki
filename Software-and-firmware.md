## Github repositories

#### cuWARP
http://www.github.com/ledatelescope/cuwarp

#### LWA software library (LSL)
http://fornax.phys.unm.edu/lwa/trac/

## Notes
* [[Casa / Meqtrees / LSL install]]

#### DADA format notes

Here is the new .dada format for reference (dimensions listed slowest- to fastest-changing):
```
4096 byte header
For each 9 sec integration (8 per file):
  1 * 109 chans *         256*(256+1)/2 baselines * 2 pols * 2 pols * 2 complex * float32
  9 * 109 chans * (252+253+254+255+256) baselines * 2 pols * 2 pols * 2 complex * float32
The baselines in the full integrations can be indexed (zero-based) via: bid(i,j) = i*(i+1)/2 + j
and for the 1s outrigger-only integrations via: bid(i,j) - bid(251,0)
```
All outrigger baselines in the full integrations are set to zero, so the first step of post-processing will be to identify and sum the sky states in the 9 sub-integrations and then copy the results into the full integration.