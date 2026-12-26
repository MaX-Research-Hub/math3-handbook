---
title: Riepilogo
source: content/A4-rings/10-canonical-forms/summary.md
source_hash: "a6f3b9c0"
translator: agent
reviewed_by: ""
---

- Un operatore $T$ su uno spazio $V$ di dimensione finita rende $V$ un modulo di torsione finitamente generato $V_T$ su $F[x]$ (@def:canf-module-of-operator). I suoi sottomoduli sono i sottospazi $T$-invarianti, i suoi sottomoduli ciclici sono i sottospazi ciclici e il suo annullatore è $(m_T)$ (@prop:canf-submodules-invariant, @prop:canf-annihilator-minpoly).
- Per ogni campo, $0 \to F[x]^n \to F[x]^n \to V_A \to 0$ con la prima applicazione $xI - A$ è esatta, quindi $xI - A$ presenta $V_A$ (@thm:canf-presentation).
- La forma normale di Smith di $xI - A$ è $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$. Il teorema di struttura dà $V_A \cong \bigoplus F[x]/(d_i)$, e la base $1, x, \dots$ di ogni addendo dà la forma canonica razionale $C(d_1) \oplus \dots \oplus C(d_s)$, che è unica (@thm:canf-rational, @alg:canf-rational).
- $A$ e $B$ sono simili esattamente quando $V_A \cong V_B$, esattamente quando $xI - A$ e $xI - B$ hanno la stessa forma normale di Smith. I fattori invarianti costituiscono un elenco completo di invarianti di similitudine e non cambiano al crescere del campo (@thm:canf-similarity, @prop:canf-field-extension).
- Quando $\chi_A$ si spezza, ogni divisore elementare $(x - \lambda)^e$ dà un blocco di Jordan $J_e(\lambda)$, e la forma di Jordan esiste ed è unica (@thm:canf-jordan). Il numero di blocchi per $\lambda$ di dimensione almeno $k$ è $\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$ (@prop:canf-block-count, @alg:canf-jordan).
- $\chi_A = d_1 \cdots d_s$ e $m_A = d_s$, quindi $\chi_A(A) = 0$ (@thm:canf-cayley-hamilton). $m_A \mid \chi_A \mid m_A^{\,s}$ (@cor:canf-char-min), e $A$ è diagonalizzabile esattamente quando $m_A$ è un prodotto di fattori di primo grado distinti (@prop:canf-diagonalizable).
- Il teorema di struttura su $\mathbb{Z}$ e su $F[x]$ è un unico teorema. I primi corrispondono ai polinomi irriducibili, i gruppi ciclici corrispondono alle matrici compagne, l'ordine corrisponde a $\chi_T$, l'esponente corrisponde a $m_T$ e i gruppi di ordine $p^n$ corrispondono alle matrici nilpotenti $n \times n$ (@sec:canf-dictionary).
- Su un campo con $q$ elementi ci sono $q^2 + q$ classi di similitudine di matrici $2 \times 2$, e $\mathrm{GL}_2$ ha $q^2 - 1$ classi di coniugio (@prop:canf-classes-gl2).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_T$ | il modulo su $F[x]$ di un operatore $T$ | @sec:canf-module |
| $m_T$ | il polinomio minimo di $T$, il generatore dell'annullatore di $V_T$ | @sec:canf-module |
| $\chi_A$ | il polinomio caratteristico $\det(xI - A)$, il prodotto dei fattori invarianti | @sec:canf-cayley-hamilton |
| $J_k(\lambda)$ | il blocco di Jordan di dimensione $k$ con autovalore $\lambda$ | @sec:canf-jordan |
| $\mathrm{GL}_n(F)$ | il gruppo delle matrici $n \times n$ invertibili su $F$ | @sec:canf-finite-fields |
