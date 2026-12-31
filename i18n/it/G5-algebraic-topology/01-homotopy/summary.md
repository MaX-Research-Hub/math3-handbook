---
title: Riepilogo
source: content/G5-algebraic-topology/01-homotopy/summary.md
source_hash: "f8ed7111"
translator: agent
reviewed_by: ""
---

- Le omotopie su un quoziente vengono da omotopie sullo spazio di partenza che rispettano l'incollaggio (@cor:htpy-quotient-homotopy).
- L'omotopia è una relazione di equivalenza che rispetta la composizione (@thm:htpy-equivalence-relation, @prop:htpy-composition), e un'applicazione da $S^n$ è nullomotopa esattamente quando si estende a $D^{n+1}$ (@prop:htpy-nullhomotopic-extends).
- $\mathbb{R}^n \setminus \{ 0 \} \simeq S^{n-1}$, il nastro di Möbius è $\simeq S^1$, e le lettere maiuscole rientrano in tre tipi omotopici (@prop:htpy-punctured-space, @ex:htpy-mobius, @ex:htpy-letters).
- Una retrazione per deformazione induce un'equivalenza omotopica (@lem:htpy-deformation-equivalence); il toro forato e la bottiglia di Klein forata sono $\simeq S^1 \vee S^1$, e lo spazio pettine mostra che il punto fisso conta (@ex:htpy-punctured-torus, @prop:htpy-comb-no-retraction).
- Ogni applicazione è un'inclusione seguita da un'equivalenza omotopica, con il suo cilindro di applicazione (@thm:htpy-mapping-cylinder); i coni sono contraibili e $S(S^n) \cong S^{n+1}$ (@prop:htpy-cone-contractible, @prop:htpy-suspension-sphere).
- La contrazione di un sottospazio contraibile con la proprietà di estensione dell'omotopia è un'equivalenza omotopica (@thm:htpy-collapse), quindi un grafo connesso è un wedge di $E - V + 1$ circonferenze (@prop:htpy-graph-wedge).
- La rimozione dei punti di battuta riduce uno spazio finito $T_0$ al suo nucleo, e due spazi finiti $T_0$ hanno lo stesso tipo omotopico esattamente quando i loro nuclei sono omeomorfi (@thm:htpy-stong, @alg:htpy-core).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $I$ | l'intervallo unitario $[0, 1]$ | @sec:htpy-examples |
| $H_t$ | l'applicazione $x \mapsto H(x, t)$ di un'omotopia $H$ | @sec:htpy-examples |
| $f \simeq g$ | le applicazioni $f$ e $g$ sono omotope | @sec:htpy-classes |
| $[X, Y]$ | l'insieme delle classi di omotopia delle applicazioni da $X$ a $Y$ | @sec:htpy-classes |
| $X \simeq Y$ | gli spazi $X$ e $Y$ hanno lo stesso tipo omotopico | @sec:htpy-equivalence |
| $\Theta$ | il grafo theta | @sec:htpy-retraction |
| $M_f$ | il cilindro di applicazione di un'applicazione $f$ | @sec:htpy-cylinder |
| $[x, s]$ | il punto di $M_f$ che deriva da $(x, s)$ | @sec:htpy-cylinder |
| $C X$ | il cono su $X$ | @sec:htpy-cylinder |
| $S X$ | la sospensione di $X$ | @sec:htpy-cylinder |
| $U_x$ | il più piccolo insieme aperto che contiene un punto $x$ di uno spazio finito | @sec:htpy-finite |
| $x \le y$ | l'ordine di uno spazio finito: $x \in U_y$ | @sec:htpy-finite |
| $\hat{U}_x$ | i punti sotto $x$ in uno spazio finito | @sec:htpy-finite |
| $\hat{F}_x$ | i punti sopra $x$ in uno spazio finito | @sec:htpy-finite |
| $\mathcal{X}(K)$ | lo spazio delle facce di un complesso simpliciale $K$ | @sec:htpy-finite |
