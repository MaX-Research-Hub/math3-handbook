---
title: Riepilogo
source: content/A8-representations-of-finite-groups/08-symmetric-group/summary.md
source_hash: "878c8901"
translator: agent
reviewed_by: ""
---

- Le classi di $S_n$ corrispondono alle partizioni di $n$, quindi $S_n$ ha $p(n)$ caratteri irriducibili. Una permutazione di tipo di ciclo $\lambda$ ha centralizzatore di ordine $z_\lambda = \prod_k k^{m_k} m_k!$ (@prop:symr-class-count, @prop:symr-centralizer-order).
- Il modulo di permutazione di Young $M^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1$ agisce sui tabloidi, e il suo carattere $\xi^\lambda$ conta i modi di disporre i cicli nelle righe (@def:symr-young-subgroup, @def:symr-tabloid, @def:symr-permutation-module).
- $\mu \trianglerighteq \lambda$ esattamente quando $\lambda' \trianglerighteq \mu'$. Se le righe di un riempimento di $\lambda$ incontrano le colonne di un riempimento di $\mu$ in al più un numero, allora $\mu \trianglerighteq \lambda$ (@prop:symr-dominance-transpose, @lem:symr-row-column).
- Le classi laterali doppie $S_\nu \backslash S_n / S_\lambda$ corrispondono alle matrici con somme di riga $\lambda$ e somme di colonna $\nu$ (@lem:symr-double-cosets).
- $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$ hanno in comune esattamente un carattere irriducibile $\chi^\lambda$, e questi sono tutti i caratteri irriducibili di $S_n$. $\chi^{\lambda'} = \varepsilon\chi^\lambda$ (@thm:symr-unique-common, @thm:symr-irreducibles, @prop:symr-conjugate).
- $\xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu$, quindi il processo di Gram-Schmidt in ordine lessicografico decrescente fornisce la tabella, e tutti i caratteri di $S_n$ sono interi (@prop:symr-triangular, @prop:symr-gram, @cor:symr-rational).
- Su $A_n$, $\chi^\lambda$ resta irriducibile quando $\lambda \ne \lambda'$ e si spezza in due caratteri quando $\lambda = \lambda'$ (@prop:symr-alternating-split).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lambda'$ | la partizione coniugata, con le lunghezze delle colonne del diagramma di $\lambda$ come sue parti | @sec:symr-opening |
| $z_\lambda$ | l'ordine del centralizzatore di una permutazione di tipo di ciclo $\lambda$ | @sec:symr-opening |
| $S_\lambda$ | il sottogruppo di Young delle permutazioni che conservano ogni blocco di $\lambda$ | @sec:symr-young-modules |
| $\{t\}$ | il tabloide di un riempimento $t$ | @sec:symr-young-modules |
| $M^\lambda$ | il modulo di permutazione di Young sui tabloidi di forma $\lambda$ | @sec:symr-young-modules |
| $\xi^\lambda$ | il carattere di $M^\lambda$, cioè il numero dei tabloidi fissati | @sec:symr-young-modules |
| $\mu \trianglerighteq \lambda$ | $\mu$ domina $\lambda$ | @sec:symr-dominance |
| $\mu \triangleright \lambda$ | dominanza stretta tra partizioni, $\mu$ domina $\lambda$ e $\mu$ non è $\lambda$ | @sec:symr-dominance |
| $\chi^\lambda$ | il carattere irriducibile di $S_n$ associato alla partizione $\lambda$ | @sec:symr-characters |
| $f^\lambda$ | il numero di cammini dal diagramma vuoto a $\lambda$ nel reticolo di Young | @sec:symr-lattice |
