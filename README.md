# Hidden information in a global energy record

**Adam Anthony Rogers** · *Quotiens*, Volume 1, Issue 1 · December 2026

[Read the complete issue (PDF, 48 pages)](./Quotiens-Issue-1-Complete.pdf) · [Download Online Resource 1 (ZIP)](./Quotiens-Issue-1-Source.zip?raw=true)

This final issue supersedes the earlier preprint.

## What can a perfect energy record reveal?

Imagine watching a ring of magnets forever. You know its starting energy and measure the total energy after every attempted update, even when it stays the same. You never see which magnet was selected. How much can you learn about the initial arrangement?

The article studies a uniform, zero-field Ising ring in thermal equilibrium with random-site heat-bath updates. At **2βJ = ln 2**, it reports two limits for the average information gained about the initial arrangement of domain walls beyond what the starting energy already reveals.

| Observation | Limiting information gain |
| --- | ---: |
| Energy after every attempted update, over an unlimited time | **0.0827734072 bits** |
| Energy snapshots, taking the large-ring limit first, refining the sampling grid next and extending the observation time last | **0.0215363566 bits** |

Counting the energy changes between snapshots recovers the complete-record limit on any fixed time interval as the ring grows and the grid becomes finer. Even with the complete energy record, the probability of recovering the initial arrangement up to rotation and reflection decreases exponentially with ring size.

See Theorems 1 and 2 on page 7 and Proposition 4 on page 8. The numerical results begin on page 29.

## Reproducing the calculations

Online Resource 1 contains the LaTeX source, numerical certificates, supplementary note, figure data and Python programs. Extract the ZIP into an empty folder. From the directory containing `run_checks.py`, use Python 3.10 or later to run the standard checks.

```sh
python3 -B run_checks.py --verify
```

The archive’s README gives instructions for additional checks and for rebuilding the issue. The programs check numerical bounds and finite examples. The article gives the mathematical arguments for the limiting results.

## Citation

Rogers, Adam Anthony. “Hidden information in a global energy record.” *Quotiens* 1, no. 1 (December 2026), 3–48.
