# Security Analysis of a Lattice-Based Blind Ring Signature Scheme for E-Voting

An analysis of the Lattice-Based Blind Ring Signature (LBRS) scheme by Chen et al. (IEEE TDSC, 2026), with proposed directions for repairing it.

> **Status:** Research in progress. Not peer reviewed. The proposed constructions have no formal security proof and must not be used in a real election.

## Background

LBRS is a post-quantum construction for anonymous e-voting. It adapts SnowBlind to the lattice setting and adds ring anonymity, so that a ballot can be signed without the signer seeing its content and without revealing which ring member it came from.

## Findings

### 1. The published verification equation omits the modulus

The verification equation in Algorithm 5 is stated without a modulus. Under the natural mod-`q` interpretation, the key-dependent term vanishes. As a result, a short forged signature verifies for multiple distinct ballots.

This was demonstrated on a toy model with `q = 11`. The finding depends on that reading of the equation; it has not been tested against an implementation by the original authors.

### 2. Gaps in the unforgeability proof

The analysis also found gaps in the paper's unforgeability argument.

<!-- TODO: list each gap, with the lemma or step it affects. -->

### 3. Fully trusted Key Generation Centre

The Key Generation Centre (KGC) holds every secret key. A compromised or dishonest KGC is therefore a single point of failure for the whole election.

## Proposed Improvements

| Part | Proposal | Aim | Status |
|---|---|---|---|
| 1. Repaired verification | Per-member public keys `t_i`, an explicit modulus, norm bounds and an OR-style ring proof | Close the forgery path | Design only |
| 2a. KGC, Level 1 | Users generate their keys locally | Stop the KGC creating user secrets | Checked on a toy model |
| 2b. KGC, Level 2 | Certificateless key split | Ensure no single party knows a full secret key | Checked on a toy model |
| 2c. KGC, Level 3 | Dealerless threshold distributed key generation (DKG) | Remove the trusted dealer | Design only |
| 3. Certification | Post-quantum threshold certification of keys and the voter registry using ML-DSA | Authenticate who is eligible | Design only |

## Novelty

The contribution of this work is:

- identifying the missing modulus in the published verification equation and showing its consequence on a toy model;
- a three-level path for reducing trust in the KGC;
- combining that path with post-quantum threshold certification of keys and the registry.

## Limitations of This Work

- The attack and the Level 1 and Level 2 constructions were validated on toy models only, not at secure parameter sizes.
- The repaired verification equation, Level 3 DKG and ML-DSA certification have not been validated.
- There is no formal proof of unforgeability, blindness or anonymity for the repaired scheme.
- There is no production implementation or performance benchmark.

## Future Work

- Specify parameters and prove the security of the repaired scheme.
- Implement it at realistic parameter sizes and measure signature size and running time.
- Build and test the threshold DKG and ML-DSA certification layers.


## Reference

Chen et al., Lattice-Based Blind Ring Signature scheme, *IEEE Transactions on Dependable and Secure Computing*, 2026.

## Author

Jelloji Ashwath, Research Intern, Department of Computational and Data Science, NIT Warangal Supervised by Dr. Devidas S

**Jelloji Ashwath**, Research Intern, Department of Computational and Data Science, NIT Warangal
Supervised by Dr. Devidas S
