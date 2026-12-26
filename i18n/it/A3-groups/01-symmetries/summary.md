---
title: Riepilogo
source: content/A3-groups/01-symmetries/summary.md
source_hash: "336581fb"
translator: agent
reviewed_by: ""
---

- Una simmetria di una figura è una mappa del piano che conserva le distanze e manda la figura su sé stessa. Un quadrato ha 8 simmetrie, un triangolo equilatero 6 e un fiocco di neve 12. Due simmetrie composte danno una simmetria, e la tabella di Cayley elenca tutti i prodotti.
- Un gruppo è un insieme dotato di un'operazione associativa che ha un elemento neutro e inversi (@def:grp-group). L'identità e gli inversi sono unici, vale la legge di cancellazione, $(ab)^{-1} = b^{-1}a^{-1}$, e un prodotto di un numero qualsiasi di fattori non richiede parentesi. Un gruppo è abeliano quando $ab = ba$ per ogni $a$ e $b$.
- Gli esempi includono gli interi con l'addizione, $\mathbb{Z}/n$ e il gruppo degli elementi invertibili $U(n)$ di ordine $\varphi(n)$. Altri sono $\mathrm{GL}_n(F)$ con $\mathrm{SL}_n$ e $\mathrm{O}(n)$ al suo interno, il gruppo circolare, le radici dell'unità e il gruppo di Klein a quattro elementi.
- Il gruppo diedrale $D_n$ ha i $2n$ elementi $r^k$ e $r^k s$ (@thm:grp-dihedral-elements), con $r^n = s^2 = e$ e $srs = r^{-1}$. I suoi elementi sono matrici in $O(2)$.
- Il gruppo simmetrico $S_n$ ha $n!$ elementi. Le permutazioni si compongono da destra a sinistra e si scrivono come prodotti di cicli disgiunti. Le matrici di permutazione formano una copia di $S_n$ dentro $\mathrm{GL}_n$. Un programma trova tutti i prodotti di poche permutazioni tramite l'@alg:grp-closure.
- L'ordine di $g$ è il più piccolo $n \geq 1$ tale che $g^n = e$. Allora $g^k = e$ esattamente quando $n \mid k$, l'ordine di $g^k$ è $n/\gcd(n, k)$, e l'ordine di una permutazione è il minimo comune multiplo delle lunghezze dei suoi cicli (@alg:grp-order).
- Un isomorfismo è una biiezione con $\varphi(ab) = \varphi(a)\varphi(b)$, un cambio di nomi nella tabella. Gruppi isomorfi hanno lo stesso ordine, sono entrambi abeliani o entrambi non abeliani, e hanno lo stesso numero di elementi di ciascun ordine. $D_3 \cong S_3$ e $U(5) \cong \mathbb{Z}/4$, ma $U(8) \not\cong \mathbb{Z}/4$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e$ | l'elemento neutro di un gruppo | @sec:grp-axioms |
| $\lvert G \rvert$ | l'ordine di un gruppo | @sec:grp-axioms |
| $\mathbb{Z}/n$ | gli interi modulo $n$ con l'addizione | @sec:grp-examples |
| $U(n)$ | gli elementi invertibili modulo $n$ con la moltiplicazione, il gruppo degli elementi invertibili | @sec:grp-examples |
| $\mathrm{GL}_n(F)$ | le matrici $n$ per $n$ invertibili su un campo $F$, il gruppo lineare generale | @sec:grp-examples |
| $\mathrm{SL}_n(F)$ | le matrici $n$ per $n$ di determinante 1 su un campo $F$ | @sec:grp-examples |
| $\mathrm{O}(n)$ | le matrici reali $n$ per $n$ ortogonali, il gruppo ortogonale | @sec:grp-examples |
| $\mathbb{T}$ | il gruppo circolare dei numeri complessi di modulo 1 | @sec:grp-examples |
| $V_4$ | il gruppo di Klein a quattro elementi | @sec:grp-examples |
| $D_n$ | il gruppo diedrale di ordine $2n$, le simmetrie di un $n$-gono regolare | @sec:grp-dihedral |
| $S_n$ | il gruppo simmetrico su $n$ punti | @sec:grp-permutations |
| $(a_1\ a_2\ \dots\ a_k)$ | un ciclo | @sec:grp-permutations |
| $\operatorname{ord}(g)$ | l'ordine di un elemento | @sec:grp-order |
| $G \cong H$ | $G$ e $H$ sono isomorfi | @sec:grp-isomorphic |
