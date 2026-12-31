---
title: Sezioni e riferimenti
source: content/G4-manifolds/06-vector-bundles/03-vbd-sections.md
source_hash: "e5c05349"
translator: agent
reviewed_by: ""
---

Un campo vettoriale su $M$ sceglie un vettore tangente in ogni punto (@def:vff-vector-field). La stessa idea funziona in ogni fibrato.

::: definition def:vbd-section (Sezione di un fibrato)
Sia $\pi \colon E \to M$ un fibrato vettoriale. Una **sezione del fibrato** $E$ è un'applicazione $s \colon M \to E$ con $\pi \circ s = \mathrm{id}_M$, cioè $s(p) \in E_p$ per ogni $p$. È una sezione liscia quando $s$ è liscia. Una sezione su un insieme aperto $U$ è una sezione del fibrato $\pi^{-1}(U) \to U$, una sezione locale. Le sezioni lisce di $E$ formano uno spazio vettoriale $\Gamma(E)$, con le operazioni in ogni fibra, e si possono moltiplicare per funzioni lisce: $(fs)(p) = f(p) s(p)$.
:::

::: lean def:vbd-section
:::

Ogni fibrato ha la sezione nulla $p \mapsto 0_p$, lo zero di $E_p$. È liscia, poiché in una banalizzazione locale si scrive come $p \mapsto (p, \mathbf{0})$. In generale, una banalizzazione locale $\Phi$ su $U$ trasforma una sezione $s$ su $U$ in un'applicazione $\sigma \colon U \to \mathbb{R}^k$ con $\Phi(s(p)) = (p, \sigma(p))$, e $s$ è liscia esattamente quando $\sigma$ è liscia. Le sezioni di $TM$ sono i campi vettoriali del Capitolo 5, e le sezioni di $T^*M$ sono i campi di covettori, che il Capitolo 8 chiama $1$-forme.

::: definition def:vbd-frame (Riferimento locale)
Sia $E$ un fibrato di rango $k$. Un **riferimento locale** di $E$ su un insieme aperto $U$ è una famiglia di sezioni lisce $s_1, \dots, s_k$ su $U$ tali che $s_1(p), \dots, s_k(p)$ sia una base di $E_p$ per ogni $p \in U$. È un riferimento globale quando $U = M$.
:::

::: lean def:vbd-frame
:::

::: example ex:vbd-coordinate-frame (Riferimenti coordinati)
Una carta $(U, (x^i))$ dà il riferimento locale $\partial/\partial x^1, \dots, \partial/\partial x^n$ di $TM$ su $U$ e il riferimento locale $dx^1, \dots, dx^n$ di $T^*M$. Una banalizzazione locale $\Phi$ su $U$ dà il riferimento locale $s_i(p) = \Phi^{-1}(p, \mathbf{e}_i)$. Per le banalizzazioni @eq:vbd-tangent-trivialization questo è di nuovo il riferimento coordinato.
:::

::: definition def:vbd-trivial (Fibrato banale)
Un fibrato vettoriale $E$ di rango $k$ su $M$ è un **fibrato banale** se è isomorfo al prodotto $M \times \mathbb{R}^k$, cioè se ammette una banalizzazione globale. Indichiamo con $\varepsilon^k$ il fibrato prodotto $M \times \mathbb{R}^k$.
:::

::: lean def:vbd-trivial
:::

::: theorem thm:vbd-frame-trivial (Riferimenti e banalizzazioni) {lean="none: this library has not stated it yet"}
Sia $E$ un fibrato vettoriale di rango $k$ su $M$, e $U \subseteq M$ aperto. Per ogni riferimento locale $s_1, \dots, s_k$ su $U$ esiste esattamente una banalizzazione locale $\Phi$ su $U$ con $\Phi(s_i(p)) = (p, \mathbf{e}_i)$. In particolare, $E$ è banale se e solo se ammette un riferimento globale.
:::

::: proof
Sia $F \colon U \times \mathbb{R}^k \to \pi^{-1}(U)$ data da $F(p, c) = \sum_i c^i s_i(p)$. È lineare su ogni fibra ed è una biiezione, poiché gli $s_i(p)$ formano una base di $E_p$. È liscia: in una banalizzazione locale $\Psi$ su un insieme $V \subseteq U$, con $\Psi(s_i(p)) = (p, \sigma_i(p))$, si scrive come $(p, c) \mapsto (p, S(p) c)$, dove $S(p)$ è la matrice con colonne $\sigma_i(p)$. Quindi $F$ è un omomorfismo di fibrati su $U$, un isomorfismo su ogni fibra, e un isomorfismo di fibrati per il @lem:vbd-fibrewise-iso. La sua inversa $\Phi = F^{-1}$ è una banalizzazione locale con $\Phi(s_i(p)) = (p, \mathbf{e}_i)$, e questa condizione fissa $\Phi$ su ogni fibra per linearità. Viceversa, una banalizzazione globale $\Phi$ dà il riferimento globale $\Phi^{-1}(p, \mathbf{e}_i)$ dell'@ex:vbd-coordinate-frame.
:::

Quindi un fibrato in rette è banale esattamente quando ammette una sezione liscia senza zeri. Il nastro di Möbius non ha una sezione di questo tipo, per l'@ex:vbd-mobius-section, e non è banale.

## Varietà parallelizzabili

::: definition def:vbd-parallelizable (Varietà parallelizzabile)
Una varietà liscia $M$ è **parallelizzabile** se il suo fibrato tangente $TM$ è banale, cioè se $TM$ ammette un riferimento globale.
:::

::: lean def:vbd-parallelizable
:::

Ogni insieme aperto di $\mathbb{R}^n$ è parallelizzabile, con il riferimento $\partial/\partial x^1, \dots, \partial/\partial x^n$. La circonferenza è parallelizzabile con il riferimento $\partial_\theta$ della @sec:vbd-pictures. Sul toro di rotazione @eq:smf-torus, i campi angolari $\partial/\partial u$ e $\partial/\partial v$ sono lisci su tutto $T^2$, poiché due carte angolari differiscono per una traslazione, e formano una base di ogni piano tangente. Quindi il toro è parallelizzabile (@exr:vbd-tt2). La sfera $S^3$ è l'esempio successivo. Scrivi un punto di $\mathbb{R}^4$ come un quaternione $q = x_1 + x_2 i + x_3 j + x_4 k$, con $i^2 = j^2 = k^2 = ijk = -1$.

::: proposition prop:vbd-ts3-trivial (La sfera S^3 è parallelizzabile) {lean="none: this library has not stated it yet"}
Per $q \in S^3$ poni $X_1(q) = iq$, $X_2(q) = jq$ e $X_3(q) = kq$, i prodotti di quaternioni. In coordinate,
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$ {#eq:vbd-s3-frame}
Questi sono campi vettoriali lisci su $S^3$, e in ogni punto $q$ formano una base ortonormale di $T_qS^3$. Quindi $TS^3$ è banale.
:::

::: proof
Svolgendo i prodotti: $iq = x_1 i - x_2 + x_3 ij + x_4 ik = -x_2 + x_1 i - x_4 j + x_3 k$, poiché $ij = k$ e $ik = -j$. Questo è $X_1$, e $X_2$ e $X_3$ si ottengono nello stesso modo. Le applicazioni sono lineari, quindi sono lisce su $\mathbb{R}^4$. Il prodotto scalare di $\mathbb{R}^4$ è $\langle a, b \rangle = \operatorname{Re}(a\bar{b})$, e $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$. Quindi $\lvert X_m(q) \rvert = 1$ per $q \in S^3$. Inoltre $\langle iq, q \rangle = \operatorname{Re}(i q \bar{q}) = \operatorname{Re}(i) = 0$, e $\langle iq, jq \rangle = \operatorname{Re}(i q \bar{q} \bar{j}) = \operatorname{Re}(-ij) = \operatorname{Re}(-k) = 0$. Le altre coppie sono analoghe. Quindi $q, X_1(q), X_2(q), X_3(q)$ sono ortonormali. Poiché $T_qS^3 = q^\perp$ per il @thm:sie-regular-level-set, i tre campi sono tangenti a $S^3$, e sono campi vettoriali lisci su $S^3$ per la @prop:vff-restriction. Formano una base dello spazio $3$-dimensionale $T_qS^3$, e il @thm:vbd-frame-trivial si applica.
:::

Questi sono i campi dell'@exr:vff-s3-frame. Il campo $X_1$ è il campo di Hopf della @prop:vff-odd-spheres, tangente alle circonferenze dell'applicazione di Hopf. La @fig:vbd-ts3-frame disegna il riferimento lungo una di queste circonferenze, dopo una proiezione stereografica di $S^3$ in $\mathbb{R}^3$.

::: figure fig:vbd-ts3-frame {fig=g4-vbd-ts3-frame width=0.8}
La terna $X_1, X_2, X_3$ della @prop:vbd-ts3-trivial in otto punti di una circonferenza di Hopf di $S^3$, disegnata in $\mathbb{R}^3$ mediante la proiezione stereografica da $(0, 0, 0, 1)$. Le frecce di $X_1$ sono tangenti alla circonferenza. Lungo la circonferenza la terna ruota, ma resta una base in ogni punto.
:::

La stessa costruzione con gli ottonioni mostra che $S^7$ è parallelizzabile. Un teorema del 1958, dovuto a Bott e Milnor e a Kervaire, afferma che $S^0$, $S^1$, $S^3$ e $S^7$ sono le uniche sfere parallelizzabili. La sfera $S^2$ non è parallelizzabile.

::: theorem thm:vbd-ts2-nontrivial (Il fibrato tangente di S^2) {lean="none: the proof needs the hairy ball theorem, which Mathlib does not have"}
Il fibrato tangente $TS^2$ non è banale: non esistono due campi vettoriali lisci su $S^2$ che formino una base di $T_pS^2$ in ogni punto $p$.
:::

::: proof
La dimostrazione usa la funzione di transizione @eq:vbd-ts2-transition sull'equatore e il numero di avvolgimento di un laccio di matrici. È data alla fine della @sec:vbd-clutching, dopo la @prop:vbd-clutching-degree. In sintesi: un riferimento globale ci permetterebbe di deformare la funzione di transizione lungo l'equatore, attraverso matrici invertibili, in una matrice costante. Ma la sua prima colonna compie due giri attorno all'origine, e nessuna deformazione può cambiare questo numero.
:::

Un campo vettoriale liscio $X$ su $S^2$ senza zeri darebbe il riferimento $X(p)$, $p \times X(p)$, poiché $p \times X(p)$ è tangente e ortogonale a $X(p)$. Quindi il @thm:vbd-ts2-nontrivial afferma anche che ogni campo vettoriale liscio su $S^2$ ha uno zero. Le sfere di dimensione dispari si comportano diversamente: la @prop:vff-odd-spheres dà un campo privo di zeri su ognuna di esse.

::: check chk:vbd-sections
1. Sia $s = (-y, x)$ su $S^1$, come sezione di $TS^1$, e $f(x, y) = 2 + x$. Scrivi $fs$ come $c(p) \, \partial_\theta|_p$. È un riferimento?
2. Dimostra che $\partial/\partial x$ e $x \, \partial/\partial y$ non formano un riferimento di $T\mathbb{R}^2$, mentre $\partial/\partial x$ e $\partial/\partial y + x \, \partial/\partial x$ lo formano.
3. Calcola $X_1$, $X_2$ e $X_3$ dell'@eq:vbd-s3-frame in $q = (1, 0, 0, 0)$.
:::

## Una prima dimostrazione da G3 {#sec:vbd-sections-g3 link=G3}

G3 ha dimostrato il [[hairy-ball-theorem|teorema della palla pelosa]] (@thm:ggb-hairy-ball): ogni campo vettoriale su una superficie compatta orientata $S$ con $\chi(S) \ne 0$ ha uno zero, e $S^2$ è una superficie così. Questo segue dal [[poincare-hopf-theorem|teorema di Poincaré-Hopf]] (@thm:ggb-poincare-hopf), poiché la somma degli indici degli zeri è la [[euler-characteristic|caratteristica di Eulero]] $\chi(S^2) = 2 \ne 0$. Con l'osservazione dopo il @thm:vbd-ts2-nontrivial, questo dà una prima dimostrazione che $TS^2$ non è banale: il primo campo di un riferimento globale non avrebbe zeri. Lo stesso argomento mostra che il fibrato tangente di una superficie compatta orientata con $\chi \ne 0$ non è banale.
