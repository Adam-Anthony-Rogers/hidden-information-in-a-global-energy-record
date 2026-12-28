# Hidden information in a global energy record

**Adam Anthony Rogers** · Swanson Reed, Fort Worth, Texas  
*Quotiens* **1**(1), 1–106 · 27 December 2026

[Read the paper (PDF)](./Quotiens-Issue-1-Complete.pdf) · [View the LaTeX source](./Quotiens-01-Hidden-Information-PRA3.tex) · [Download the source and checks (ZIP)](./Quotiens-Issue-1-Source.zip?raw=true)

## What can a meter forget?

A meter watches a ring of magnets. It reports the total energy after each attempted update, but it never reveals which magnet was selected. If the energy rises and then falls, a meter reading only at the end of the pair could mistake those two changes for two holds. A counter can distinguish the cases by recording how many changes occurred, even when it loses their order.

For an equilibrium Ising ring with known starting energy and hidden, uniformly chosen heat-bath updates, the paper shows that keeping the net change and the number of changes in each pair preserves the limiting information about the initial wall pattern. Over a fixed positive number of sweeps, the probability of recovering the exact order falls exponentially as the ring grows. See Proposition 26 on page 60.

At **2βJ = ln 2**, the paper reports the following average information gains about the starting wall pattern beyond what the initial energy reveals.

| Observation | Limiting gain |
| --- | ---: |
| Energy after every attempted update, over an unlimited time | **0.0827734072 bits** |
| Energy snapshots, taking the large-ring limit first, then refining the grid and finally extending the observation time | **0.0215363566 bits** |

The PDF has 108 pages. The cover and reading guide precede the 106 numbered pages. Start on page 2 for an overview, page 8 for the model, page 37 for the numerical results and page 73 for the cost of copying the order.

## Reproduce the selected checks

Extract the ZIP into an empty directory. From that directory, verify the supplied files before rebuilding, then run the checks with Python 3.11 or later, NumPy and SciPy.

```sh
sha256sum -c SHA256SUMS
python3 -B checks/replay.py
```

Compare the output with `checks/verification.txt`. The checks cover finite examples, numerical bounds and a sampling schedule. The paper gives the proofs of the limiting results.

For the full cover, use the ZIP’s `assets/masthead.png`. With a complete TeX Live installation, run the following command three times from the extracted directory to resolve the contents and cross-references.

```sh
pdflatex -no-shell-escape -halt-on-error Quotiens-01-Hidden-Information-PRA3.tex
```

The standalone PDF includes embedded Content Credentials. The PDF inside the ZIP has the same pages and links but a different file checksum. The archive’s checksum list applies to the files inside it.

## Citation

Rogers, Adam Anthony. “Hidden information in a global energy record.” *Quotiens* 1, no. 1 (2026), 1–106.

Use `citation.bib` in the ZIP for this article. The separate `PRA3.bib` entry and DOI [10.5281/zenodo.25706431](https://doi.org/10.5281/zenodo.25706431) identify the cited book, *Principles of Recorded Analysis*, third edition.

[Previous 48-page issue and its source archive](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/tree/b7e95d8d3c44c3b8cdf39b3db0d670c6a5eca470)

## Quotiens · Volume 1

| Issue | Article |
| --- | --- |
| 1 | **Hidden information in a global energy record** |
| 2 | [A candidate fourth law for physical records](https://github.com/Adam-Anthony-Rogers/a-candidate-fourth-law-for-physical-records) |
| 3 | [The first tetrahedral supports for three- and five-torsion](https://github.com/Adam-Anthony-Rogers/the-first-tetrahedral-supports-for-three-and-five-torsion) |
| 4 | [Sharp receiver predictions for two-qubit channels with quantum memory](https://github.com/Adam-Anthony-Rogers/sharp-receiver-predictions-for-two-qubit-channels-with-quantum-memory) |
| 5 | [Reliable identification from incomplete Fourier power measurements](https://github.com/Adam-Anthony-Rogers/reliable-identification-from-incomplete-fourier-power-measurements) |
| 6 | [Identical electromagnetic records with different maximum signal speeds](https://github.com/Adam-Anthony-Rogers/identical-electromagnetic-records-with-different-maximum-signal-speeds) |
