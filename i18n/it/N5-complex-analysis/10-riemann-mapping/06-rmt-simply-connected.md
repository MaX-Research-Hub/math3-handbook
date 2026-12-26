---
title: Le regioni semplicemente connesse
source: content/N5-complex-analysis/10-riemann-mapping/06-rmt-simply-connected.md
source_hash: "4b600382"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha definito una regione semplicemente connessa tramite l'omotopia: ogni curva chiusa si può contrarre a un punto (@def:cint-simply-connected). Altri libri propongono condizioni diverse: indici, primitive, logaritmi. Il teorema di rappresentazione conforme chiude il cerchio delle implicazioni e mostra che tutte queste condizioni coincidono.

::: theorem thm:rmt-simply-connected (Regioni semplicemente connesse) {lean="none: rests on thm:rmt-riemann-mapping"}
Per una regione $U \subseteq \mathbb{C}$ le seguenti condizioni sono equivalenti.

1. $U$ è semplicemente connessa: ogni curva chiusa in $U$ è nullomotopa in $U$.
2. $n(\gamma, b) = 0$ per ogni curva chiusa liscia a tratti $\gamma$ in $U$ e ogni $b \notin U$.
3. Ogni funzione olomorfa su $U$ ammette una primitiva su $U$.
4. Ogni funzione olomorfa su $U$ senza zeri ammette un logaritmo olomorfo.
5. Ogni funzione olomorfa su $U$ senza zeri ammette una radice quadrata olomorfa.
6. $U = \mathbb{C}$, oppure $U$ è conformemente equivalente a $\mathbb{D}$.
7. $U$ è omeomorfa a $\mathbb{D}$.
:::

::: proof
1 implica 2. Per $b \notin U$ la funzione $\frac{1}{z - b}$ è olomorfa su $U$. Per il teorema di Cauchy per le regioni semplicemente connesse (@thm:cint-simply-connected) il suo integrale lungo $\gamma$ è $0$, quindi $n(\gamma, b) = 0$.

2 implica 3. Sia $f$ olomorfa su $U$ e $\gamma$ una curva chiusa liscia a tratti in $U$. Per la condizione 2 il ciclo $\gamma$ soddisfa l'ipotesi del @thm:cif-general-formula, quindi $\oint_\gamma f \, dz = 0$. Per il @thm:cint-primitive-exists la funzione $f$ ammette una primitiva.

3 implica 4. Sia $f$ priva di zeri. Allora $f'/f$ è olomorfa, quindi ammette una primitiva $L$. La funzione $f e^{-L}$ ha derivata $(f' - f L') e^{-L} = 0$, dunque è una costante $C \ne 0$ sulla regione $U$. Scegli $c$ tale che $e^c = C$. Allora $e^{L + c} = f$.

4 implica 5. Se $e^{L} = f$, allora $h = e^{L/2}$ soddisfa $h^2 = f$.

5 implica 6. Supponi $U \ne \mathbb{C}$. Nella dimostrazione del teorema di rappresentazione conforme di Riemann nella @sec:rmt-proof la semplice connettività è stata usata solo per estrarre radici quadrate di funzioni prive di zeri, e la condizione 5 le fornisce. Quindi $U$ è conformemente equivalente a $\mathbb{D}$.

6 implica 7. Un'applicazione conforme è un omeomorfismo, e $z \mapsto \frac{z}{1 + |z|}$ è un omeomorfismo di $\mathbb{C}$ su $\mathbb{D}$.

7 implica 1. Sia $\Phi \colon U \to \mathbb{D}$ un omeomorfismo e $\gamma$ una curva chiusa in $U$. La curva $\Phi \circ \gamma$ nell'insieme convesso $\mathbb{D}$ è nullomotopa tramite $H(s, t) = (1 - t) \, \Phi(\gamma(s))$. Allora $\Phi^{-1} \circ H$ è un'omotopia in $U$ da $\gamma$ alla curva costante in $\Phi^{-1}(0)$, come nella @def:cint-homotopy.
:::

Il teorema ha un aspetto sorprendente: le condizioni analitiche 3, 4 e 5 implicano le condizioni topologiche 1 e 7. La dimostrazione passa per il teorema di rappresentazione conforme, e quindi per il teorema di Montel. Esistono dimostrazioni puramente topologiche, ma sono più lunghe.

La condizione 2 fornisce un criterio pratico. Una regione non è semplicemente connessa appena una sua curva chiusa gira attorno a un punto esterno alla regione. La corona circolare $\{ 1 < |z| < 2 \}$ non lo è: la circonferenza $|z| = 3/2$ gira una volta attorno a $0$. Quindi la corona circolare non è conformemente equivalente al disco e, per la condizione 5, la funzione $z$ non vi ammette radice quadrata.

::: example ex:rmt-complement (Complementari di insiemi connessi)
Sia $E \subseteq \mathbb{C}$ chiuso, connesso e non limitato, e sia $U = \mathbb{C} \setminus E$ connessa. Allora $U$ è semplicemente connessa. Infatti, sia $\gamma$ una curva chiusa in $U$ e $b \in E$. L'indice $n(\gamma, \cdot)$ è costante sull'insieme connesso $E$, che sta nel complementare dell'immagine di $\gamma$ (@thm:cint-index-integer). Poiché $E$ è non limitato, interseca la componente non limitata di questo complementare, dove l'indice è $0$. Quindi $n(\gamma, b) = 0$, e la condizione 2 è soddisfatta. Ciò comprende il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$ e il piano privato di una semiretta qualsiasi o di una curva non limitata qualsiasi priva di cappi.
:::

::: check chk:rmt-simply-connected
Quali di queste regioni sono semplicemente connesse: (a) $\mathbb{C} \setminus [0, 1]$; (b) $\mathbb{C} \setminus [0, \infty)$; (c) $\mathbb{D} \setminus [0, 1)$; (d) $\mathbb{D} \setminus \{ 0 \}$?
:::
