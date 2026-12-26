---
title: Riepilogo
source: content/G1-topology/03-subspaces-products-quotients/summary.md
source_hash: "2da8b5ee"
translator: agent
reviewed_by: ""
---

- La topologia di sottospazio su $A \subseteq X$ ha come insiemi aperti gli insiemi $U \cap A$ con $U$ aperto in $X$ (@def:spq-subspace). I suoi insiemi chiusi sono le tracce degli insiemi chiusi, e la chiusura di $B$ in $A$ è $\overline{B} \cap A$. Un'applicazione a valori in $A$ è continua quando lo è a valori in $X$ (@thm:spq-subspace-universal), e un'immersione è un omeomorfismo su un sottospazio.
- La topologia prodotto su $\prod_i X_i$ è la topologia iniziale delle proiezioni, con aperti della base del tipo $\prod_i U_i$ che vincolano un numero finito di coordinate (@def:spq-product). Un'applicazione a valori in un prodotto è continua quando lo sono le sue componenti (@thm:spq-product-universal). La chiusura di un prodotto è il prodotto delle chiusure (@prop:spq-product-closure), e le proiezioni sono applicazioni aperte (@prop:spq-projection-open).
- La topologia box ha come base tutti i prodotti di aperti (@def:spq-box). Per prodotti infiniti è più fine, e l'applicazione $t \mapsto (t, t, \dots)$ in $\mathbb{R}^\omega$ non è continua per questa topologia (@prop:spq-box-fails).
- La topologia quoziente su $X/{\sim}$ rende aperto un insieme di classi quando la sua unione è aperta (@def:spq-quotient). Un'applicazione quoziente è una suriezione con questa proprietà (@def:spq-quotient-map). Un'applicazione continua costante sulle classi passa al quoziente (@thm:spq-quotient-universal). Le suriezioni continue aperte o chiuse sono applicazioni quoziente (@prop:spq-closed-surjection).
- Incollando gli estremi di $[0, 1]$ si ottiene la circonferenza (@prop:spq-circle). Incollando i lati di un quadrato si ottengono il toro, la bottiglia di Klein, il piano proiettivo e il nastro di Möbius, e riducendo a un punto il bordo di un disco si ottiene la sfera.
- La somma wedge incolla due spazi in un punto (@def:spq-wedge), e uno spazio di aggiunzione incolla lungo un'applicazione (@def:spq-adjunction). La retta con due origini è un quoziente di due rette in cui una successione ha due limiti (@prop:spq-two-origins).
- Un gruppo topologico ha moltiplicazione e inversione continue (@def:spq-topological-group). Lo spazio delle orbite di un'azione di gruppo è un quoziente (@def:spq-orbit-space) la cui applicazione quoziente è aperta (@prop:spq-orbit-open). Esempi sono $\mathbb{R}/\mathbb{Z} \cong S^1$ (@ex:spq-r-mod-z) e $\mathbb{R}P^n = S^n/\{ \pm 1 \}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\prod_i X_i$ | il prodotto degli spazi $X_i$ | @sec:spq-products |
| $X/{\sim}$ | il quoziente di $X$ rispetto alla relazione $\sim$ | @sec:spq-quotients |
| $X/A$ | $X$ con il sottoinsieme $A$ ridotto a un punto | @sec:spq-quotients |
| $X \vee Y$ | la somma wedge di $X$ e $Y$ | @sec:spq-gluing |
| $X \sqcup Y$ | l'unione disgiunta di $X$ e $Y$ | @sec:spq-gluing |
| $X/G$ | lo spazio delle orbite di un gruppo $G$ che agisce su $X$ | @sec:spq-groups |
| $\mathbb{R}P^n$ | lo spazio proiettivo reale di dimensione $n$ | @sec:spq-groups |
