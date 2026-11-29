# Prior art and credit

On 2026-11-13 the live OEIS query `https://oeis.org/search?q=id:A332101&fmt=text` returned one entry. It records Hasler's almost-all conjecture and the possible exception; Touch Sungkawichai, 2026, identified the competing predictions but did not settle the value. The research task snapshot quotes the related universal chain attributed to Hasler in A030052. ChatGPT (2026-11-12) supplied the exact value and certificate; Claude Code checked it independently. Novelty is not established by an exhaustive literature search.

The reviewed answer cites R. Sprague, “Über Zerlegungen in n-te Potenzen mit lauter verschiedenen Grundzahlen”, Mathematische Zeitschrift 51 (1948), 466–468, for completeness under distinct summation; Doyon Kim, “On the Largest Integer that is not a Sum of Distinct Positive nth Powers”, Journal of Integer Sequences 20 (2017), Article 17.7.5, for an upper bound; and Brennan Benfield and Oliver Lippard, “Integers that are not the Sum of Positive Powers”, arXiv:2404.08193 (2024), for a related prescribed-number-of-powers problem. These literature descriptions are reported by the answer and were not independently checked here. None is asserted here to determine the value above.

## Read by the guide on 29 November 2026: superseded

- The live entries changed on 27 Nov 2026 (A332101 revision #50, A078607 revision #46): both now link
  Elham Mehdi-Nezhad and Amir M. Rahimi, *A two-sided continued-fraction criterion for the Erdős-Moser equation and
  Erdős's 1949 problem*, arXiv:2611.28637v1 (21 Nov 2026), "See p. 7".
- Read there (Remark 10, "A332101, A078607 and A332097"): with b(n) = A332101(n) and c(n) = A078607(n),
  c(n) + 1 <= b(n) <= c(n) + 2, and for n < 0.69 * 10^399 "b(n) = c(n) + 2 fails exactly at the 50 values of n from
  Theorem 9, the first being 777 451 915 729 368 ... the above shows that 777 451 915 729 368 is indeed an exception
  and determines all exceptions in this range." They credit the pair to Best and te Riele (1976) and the
  disagreement of the two formulas to T. Sungkawichai's note in the entry.
- This is the result of this repository (b(n) = c(n) + 1 = 1121626023352385 at that n), obtained there in greater
  generality, and the OEIS already points to it. Nothing of ours is left to add to either entry. The repository stays
  as an independent certified check of the first exception; no OEIS edit will be made from it. The preprint's proofs
  were not checked by the guide.
