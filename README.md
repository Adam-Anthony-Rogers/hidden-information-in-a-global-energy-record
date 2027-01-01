# Hidden information in a global energy record

**Quotiens · Volume 1, Issue 1 · Zenodo v4 · manuscript revision 9**  
Adam Anthony Rogers · Quotiens Press · Edition dated **31 December 2026**

[Latest GitHub release](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/releases/tag/v4) · [Zenodo DOI 10.5281/zenodo.25858602](https://doi.org/10.5281/zenodo.25858602)

[Read the PDF](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/releases/download/v4/Quotiens-01-Global-Energy-N9-v9.pdf) · [LaTeX source](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/releases/download/v4/Quotiens-01-Global-Energy-N9-v9.tex) · [Source ZIP](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/releases/download/v4/Quotiens-01-Global-Energy-N9-v9.zip)

A record of total energy after hidden heat-bath updates can preserve limiting information about the initial wall orbit without recovering the exact update order. The revised 125-page article sets out the model assumptions, inference bounds and scope of computational verification.

AI tools assisted with editing and computation. Independent human peer review remains outstanding.

Original issue: 27 December 2026. Prior files, releases, commits and priority dates are retained.

<details>
<summary>Previous edition information (archived; retained for provenance)</summary>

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

Rogers, Adam Anthony. “Hidden information in a global energy record.” *Quotiens* 1, no. 1 (2026), 1–106. [10.5281/zenodo.25707887](https://doi.org/10.5281/zenodo.25707887)

The ZIP includes `citation.bib` for this article and `PRA3.bib` for the cited book, [*Principles of Recorded Analysis*, Third Edition](https://github.com/Adam-Anthony-Rogers/Principles-of-Recorded-Analysis) (DOI [10.5281/zenodo.25706431](https://doi.org/10.5281/zenodo.25706431)).

[Previous 48-page issue and its source archive](https://github.com/Adam-Anthony-Rogers/hidden-information-in-a-global-energy-record/tree/b7e95d8d3c44c3b8cdf39b3db0d670c6a5eca470)

## Quotiens · Volume 1

| Issue | Article |
| --- | --- |
| 1 | **Hidden information in a global energy record** |
| 2 | [A candidate fourth law for physical records](https://github.com/Adam-Anthony-Rogers/a-candidate-fourth-law-for-physical-records) |
| 3 | [The first tetrahedral supports for three- and five-torsion](https://github.com/Adam-Anthony-Rogers/the-first-tetrahedral-supports-for-three-and-five-torsion) |


</details>
