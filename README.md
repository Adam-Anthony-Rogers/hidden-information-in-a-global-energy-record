# Hidden information in a global energy record

**Adam Anthony Rogers** · *Quotiens*, Volume 1, Issue 1 · Version 6 · 23 December 2026

[Read the paper (PDF)](./Hidden-Information-in-a-Global-Energy-Record%20-Adam%20Anthony%20Rogers%281%29.pdf) · [Download the source and reproducibility checks (ZIP)](./Ising-Reproducibility%20-%20Adam%20Anthony%20Rogers%281%29.zip)

## What can a perfect energy record reveal?

Imagine watching a ring of magnets forever. You know its starting energy and measure the energy after every attempted update, including attempts that leave it unchanged. You never see which magnet was selected. Can you recover the original arrangement?

The paper presents a proposed proof of two results for a uniform, zero-field Ising ring in thermal equilibrium with random-site heat-bath updates.

- **Exact recovery becomes vanishingly unlikely.** As the ring grows, even the best estimator’s probability of recovering the initial pattern of domain walls tends to zero. Rotations and reflections count as correct.
- **The information gain has a finite limit.** At 2βJ = ln 2, the entire subsequent energy record reveals an average of **0.0827734072 bits** about that pattern beyond the initial energy in the large-ring limit, rounded to ten decimal places. About **96.15%** of that gain comes in the first sweep, one attempted update per spin on average.

The bit value is an equilibrium average in the limit of large rings. Individual records can reveal more or less. The proposed analytic proof awaits independent mathematical review.

## Checking the result

Theorem 1 and Corollary 3 state the results on page 6. Table 1 on page 19 gives the numerical bounds, and Section 9 on page 20 summarizes the conclusions.

Extract the ZIP and run the following from the extracted directory with Python 3.10 or later.

```sh
cd Quotiens-Issue-1-v6
python3 -B run_checks.py --verify
```

The archive includes the LaTeX source, numerical certificates, plotting data and instructions for the optional NumPy check. The computational checks verify the numerical bounds and supporting identities. The proof connecting the limiting formula to the full discrete energy record requires mathematical review.
