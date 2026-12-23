# If AI Proved P = NP: Promise and Danger

Dec 22, 2026 · Charles Fago

## Scope

Nobody has proved P = NP, and most researchers expect it is false. This paper asks a conditional question: if an AI system produced a correct proof that P = NP, what would we gain and what would we lose?

**The argument in one paragraph:** A fast algorithm for NP makes finding an answer about as easy as checking one. Medicine is full of search problems, so it could gain a great deal. Cybersecurity depends on some searches staying hard, so it could lose its foundation. The two sides do not arrive at the same speed. New treatments still need years of trials, while broken encryption can be exploited the day the algorithm runs. The danger is in that gap.

Sections 1 and 3 contain short proofs. Sections 2, 4 and 5 are argument and judgment, not theorems.

## 1. What a proof would and would not give us

A proof of P = NP is not automatically a usable tool. Three cases matter:

1. **Practical algorithm.** The proof gives a method with a small exponent, such as n² or n³, and modest constants. Everything below applies in full.
2. **Impractical algorithm.** The method is polynomial but runs in something like n^100 steps. The theory changes overnight, and daily life does not.
3. **Non-constructive proof.** The proof shows a fast algorithm exists without saying what it is.

Case 3 is less empty than it sounds.

**Fact (Levin's universal search).** If P = NP, we can already write down an algorithm that finds a satisfying assignment for any satisfiable formula in polynomial time.

**Proof sketch.** Run every possible program in parallel, giving program number i a 1/2^i share of the time. Whenever a program outputs an assignment, check it against the formula, and stop if it works. If P = NP, some program number k finds assignments in polynomial time. It receives a fixed 1/2^k share, so the whole search is slower than program k only by a constant factor plus the cost of checking. ∎

That constant, about 2^k, could be astronomically large. So the proof alone would not break anything or cure anyone. The practical question is always how large the exponent and constants are.

## 2. The positives: medicine

Medicine gains wherever a good answer is hard to find but easy to score. With a practical algorithm, the best answer under a given model could be computed instead of approximated.

| Area | What gets easier | What still limits it |
| --- | --- | --- |
| Drug design | Searching huge sets of molecules for the best fit to a target | The scoring model may not match a real body |
| Protein folding and design | Finding the lowest-energy shape, which is [NP-hard even in simplified models](https://arxiv.org/pdf/2212.12450) | AI tools such as AlphaFold already predict many shapes well |
| Organ matching | Choosing the best set of kidney swaps, an [NP-hard problem](https://web.stanford.edu/~iashlagi/papers/pnasChain.pdf) | Existing software already solved the real cases its authors tested; donors are the shortage |
| Finding causes of disease | Finding the simplest explanation that fits patient data | Biased or missing data still gives wrong answers |
| Treatment planning | Choosing doses, angles and schedules together | Doctors must still decide which goals matter |

The fourth row may matter most. Lance Fortnow, who has written widely on P vs NP, [argues that P = NP would let us automate building hypotheses from data](https://cacm.acm.org/?p=122811), and he names cancer research as a field held back by hard algorithmic problems.

**The limit.** P = NP speeds up computing, not biology. About [90% of drug candidates that enter clinical trials fail](https://pubmed.ncbi.nlm.nih.gov/35865092/), often because they do not work well enough in people or are too toxic. Better search should produce better candidates, but it cannot replace testing them. The medical benefits would be real, and they would take years to reach patients.

## 3. The negatives: cybersecurity

Modern encryption relies on one-way functions: easy to compute, hard to reverse. If P = NP, there are none.

**Theorem.** If P = NP, every polynomial-time function f can be inverted in polynomial time.

**Proof.** Given y and an input length n, consider the question: "Is there an x of length n that starts with the bits z and has f(x) = y?" This is in NP, because x itself is the certificate and checking f(x) = y is fast. If P = NP, the question can be answered in polynomial time. Start with z empty. If the answer is yes, extend z one bit at a time, keeping a bit whenever the answer stays yes and flipping it otherwise. After n steps, z is a full input with f(z) = y. ∎

A private key is a secret input, and the public key is computed from it. So the theorem applies directly. With a practical algorithm:

| What breaks | Consequence |
| --- | --- |
| Public-key encryption | Web traffic, messages and bank connections could be read |
| Digital signatures | Attackers could forge software updates, certificates and cryptocurrency transactions |
| Shared-key encryption | Keys could be recovered from a few known messages and their encrypted forms |
| Password hashes | A stolen hash could be reversed to a password that works |
| Software security | Inputs that trigger a known type of bug within a set number of steps could be found quickly |

**Post-quantum encryption would not save us.** The new standards are designed to resist quantum computers. They still rely on problems whose answers are easy to check, so the theorem covers them too. What survives is [information-theoretic security, such as the one-time pad](https://cacm.acm.org/?p=122811). That needs a secret key as long as the message, shared in advance, which is not workable for the whole internet.

**Old secrets are exposed too.** Anyone who has recorded encrypted traffic could decrypt it later. Medical records are an example: the same discovery that helps design a treatment could expose the patient's history.

**Defenders gain something.** They could use the same algorithm to find bugs first and to prove that a program has no bug of a given type within a set number of steps. But defenders must fix every system, and an attacker needs only one.

## 4. Why it matters that an AI finds it

The mathematics is the same whoever proves it. An AI discovery changes the speed, the control and the trust.

- **Speed.** Replacing encryption is slow. [NIST's current roadmap runs to 2035, and past transitions took 10 to 20 years](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/). That plan also assumes there is something safe to move to.
- **Control.** The first to know might be one company or one government. It could keep the result quiet and read everyone else's secrets.
- **Copying.** Once one AI system finds a proof, others may find it soon after. Keeping it secret may not work for long.
- **Trust.** An AI proof could be too long for people to check quickly. Acting on a false proof wastes effort, and ignoring a true one leaves systems open.

**A recent preview.** In October 2026, OpenAI and Anthropic each announced an AI-found disproof of the Exponential Time Hypothesis, a different and weaker claim than P = NP. [Both passed computer proof checks, but as of mid-November the expert review group had given no verdict](https://mean.ceo/tpost/exponential-time-hypothesis). It does not show that P = NP or break encryption. It does show that two labs can announce the same kind of result within hours of each other, before outside experts have finished checking it.

## 5. What to do, and what is still open

The goal is to get the medical benefits without a security collapse. My proposals:

1. **Agree on disclosure rules now.** AI labs should decide in advance who is told first, and how, if a system finds a practical algorithm for an NP-complete problem.
2. **Announce the result before the algorithm.** A lab could prove it has a fast solver by solving public challenge problems, giving defenders time to act.
3. **Protect the most important systems first.** Power grids, banks, hospitals and governments need backup plans that do not depend on one-way functions, such as pre-shared keys delivered by hand.
4. **Store less.** Data that was never kept cannot be decrypted later.
5. **Put the algorithm to work on medicine early.** Supervised access for researchers could start the slow medical work while security is being repaired.

**Still open:**

- Whether P = NP at all. Most researchers expect it does not.
- Whether an algorithm would be practical. If the exponent were small but not tiny, longer keys might buy some time.
- Whether secrecy or openness is safer. Secrecy protects systems for a while, but it also gives whoever holds the algorithm enormous power.

**Conclusion.** An AI proof that P = NP could be one of the best things to happen to medicine and one of the worst to happen to cybersecurity. The harm could come in days and the benefits over years, so the preparation has to come first.

## Sources

- Fortnow, ["Fifty Years of P vs. NP and the Possibility of the Impossible"](https://cacm.acm.org/?p=122811), Communications of the ACM
- Kabanets, [lecture notes on Impagliazzo's five worlds](https://www2.cs.sfu.ca/~kabanets/881/scribe_notes/lec8.pdf), Simon Fraser University (2011), for the argument that P = NP rules out one-way functions
- Anderson, Ashlagi, Gamarnik, Roth, ["Finding long chains in kidney exchange using the traveling salesman problem"](https://web.stanford.edu/~iashlagi/papers/pnasChain.pdf), PNAS
- ["Computational Complexity of Flattening Fixed-Angle Orthogonal Chains"](https://arxiv.org/pdf/2212.12450), arXiv (2022), for the hardness of simplified protein folding
- ["Why 90% of clinical drug development fails and how to improve it?"](https://pubmed.ncbi.nlm.nih.gov/35865092/), Acta Pharmaceutica Sinica B (2022)
- ["NIST starts the countdown to retire quantum-vulnerable encryption"](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/), Help Net Security, Oct 28, 2026
- ["Exponential Time Hypothesis: What the AI Proofs Mean"](https://mean.ceo/tpost/exponential-time-hypothesis), mean.ceo, updated Nov 15, 2026
