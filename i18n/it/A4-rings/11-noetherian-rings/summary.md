---
title: Riepilogo
source: content/A4-rings/11-noetherian-rings/summary.md
source_hash: "66bfa0d6"
translator: agent
reviewed_by: ""
---

- Un modulo soddisfa la condizione della catena ascendente quando ogni catena di sottomoduli $N_1 \subseteq N_2 \subseteq \cdots$ si ferma. Ciò avviene esattamente quando ogni sottomodulo è finitamente generato, ed esattamente quando ogni insieme non vuoto di sottomoduli ha un elemento massimale (@thm:noeth-equivalent). Un anello noetheriano è un anello con questa proprietà per i suoi ideali. I campi e i domini a ideali principali sono noetheriani (@prop:noeth-pid), mentre $\mathbb{Z}[x_1, x_2, \dots]$ non lo è (@ex:noeth-infinitely-many).
- Un modulo $M$ con un sottomodulo $N$ è noetheriano esattamente quando $N$ e $M/N$ lo sono (@prop:noeth-module-extension). Quindi un modulo finitamente generato su un anello noetheriano è noetheriano (@prop:noeth-fg-module), e un quoziente di un anello noetheriano è noetheriano (@prop:noeth-quotient). Un sottoanello di un anello noetheriano non è necessariamente noetheriano.
- Teorema della base di Hilbert: se $R$ è noetheriano, allora anche $R[x]$ lo è (@thm:noeth-hilbert-basis). La dimostrazione usa la catena ascendente degli ideali $L_d(I)$ dei coefficienti direttori. Quindi $F[x_1, \dots, x_n]$, $\mathbb{Z}[x_1, \dots, x_n]$ e ogni algebra finitamente generata su di essi sono noetheriani (@cor:noeth-polynomials).
- Un ideale monomiale contiene un polinomio esattamente quando contiene ciascuno dei suoi termini (@lem:noeth-monomial-membership). Lemma di Dickson: ogni ideale monomiale è generato da un numero finito di monomi, e ogni successione infinita in $\mathbb{N}^n$ ha due termini $\alpha(i) \leq \alpha(j)$ con $i < j$ (@thm:noeth-dickson). I generatori minimali sono gli angoli della scalinata. I monomi standard, sotto la scalinata, formano una base del quoziente (@prop:noeth-standard-basis).
- Con i monomi direttori nell'ordine lessicografico, il lemma di Dickson fornisce una seconda dimostrazione del teorema della base su un campo (@prop:noeth-leading-terms). Questo è l'inizio delle basi di Gröbner.
- La varietà affine $V(S)$ è l'insieme degli zeri comuni di un insieme $S$ di polinomi. Ogni varietà è l'insieme degli zeri di un numero finito di polinomi, ogni catena discendente di varietà si ferma (@prop:noeth-varieties-stop), e ogni varietà è un'unione finita di varietà irriducibili (@prop:noeth-components).
- In un dominio noetheriano ogni elemento non nullo e non invertibile è un prodotto di elementi irriducibili (@prop:noeth-factorization-exists). L'unicità può non valere, come in $\mathbb{Z}[\sqrt{-5}]$. In un anello noetheriano ogni ideale proprio è contenuto in un ideale massimale, senza il lemma di Zorn (@prop:noeth-maximal-ideal).
- Un ideale $Q \neq R$ è primario quando ogni divisore dello zero di $R/Q$ è nilpotente. Il suo radicale è un ideale primo (@prop:noeth-primary-radical). In $\mathbb{Z}$ gli ideali primari sono $(0)$ e gli $(p^k)$ (@prop:noeth-primary-z). In un anello noetheriano ogni ideale proprio è un'intersezione finita di ideali primari (@thm:noeth-lasker-noether), ma la scomposizione non è necessariamente unica: $(x^2, xy) = (x) \cap (x^2, y) = (x) \cap (x, y)^2$.
- Un anello artiniano è un anello in cui le catene discendenti di ideali si fermano. Gli anelli finiti e $F[x]/(f)$ sono artiniani (@prop:noeth-artinian-examples), $\mathbb{Z}$ non lo è, e un dominio artiniano è un campo (@prop:noeth-artinian-domain).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L_d(I)$ | l'ideale dei coefficienti direttori dei polinomi di grado $d$ in un ideale $I$ di $R[x]$, con $0$ | @sec:noeth-hilbert |
| $V(S)$ | l'insieme degli zeri di un insieme $S$ di polinomi, una varietà affine | @sec:noeth-varieties |
| $I(X)$ | l'ideale dei polinomi che si annullano in ogni punto di $X$ | @sec:noeth-varieties |
