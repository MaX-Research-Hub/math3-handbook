---
title: Vettori cotangenti
source: content/G4-manifolds/02-tangent-spaces/07-tgt-cotangent.md
source_hash: "44919388"
translator: agent
reviewed_by: ""
---

Una funzione liscia $f$ su $M$ ha un differenziale $df_p \colon T_pM \to T_{f(p)}\mathbb{R}$ in ogni punto. Lo spazio d'arrivo è una copia di $\mathbb{R}$, quindi $df_p$ è una funzione lineare su $T_pM$. Le funzioni lineari sugli spazi tangenti formano una seconda famiglia di spazi, importante quanto la prima. Il Capitolo 8 costruisce da esse le forme differenziali.

## Lo spazio cotangente

::: definition def:tgt-cotangent-space (Spazio cotangente)
Lo **spazio cotangente** di $M$ in $p$ è lo [[dual-space|spazio duale]] $T_p^*M$ di $T_pM$, lo spazio delle applicazioni lineari $T_pM \to \mathbb{R}$ (@def:dual-space). I suoi elementi sono i **covettori** in $p$.
:::

::: lean def:tgt-cotangent-space
:::

Per una funzione liscia $f$, identifica $T_{f(p)}\mathbb{R}$ con $\mathbb{R}$ con $c \, d/dt \mapsto c$. Allora $df_p$ diventa il covettore
$$ df_p(v) = v(f) , \qquad v \in T_pM . $$ {#eq:tgt-df}
Infatti $df_p(v)$ è la derivazione $g \mapsto v(g \circ f)$, e il suo coefficiente di $d/dt$ è il suo valore $v(f)$ sulla funzione coordinata $t$ di $\mathbb{R}$. Quindi $df_p$ registra le derivate di $f$ lungo tutti i vettori tangenti in $p$. In $\mathbb{R}^n$, $df_{\mathbf{a}}(\mathbf{v}) = \nabla f(\mathbf{a}) \cdot \mathbf{v}$: il covettore è la riga delle derivate parziali che agisce sui vettori colonna.

::: proposition prop:tgt-dual-basis (La base duale di una carta) {lean="none: this library has not stated it yet"}
Siano $(x^i)$ le coordinate di una carta liscia in $p$. I covettori $dx^1|_p, \dots, dx^n|_p$ formano la [[dual-basis|base duale]] della base $\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$ (@def:dual-basis). Per una funzione liscia $f$ vicina a $p$, e per ogni covettore $\omega \in T_p^*M$,
$$ df_p = \sum_{i=1}^n \frac{\partial f}{\partial x^i}(p) \, dx^i|_p , \qquad \omega = \sum_{i=1}^n \omega\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) \, dx^i|_p . $$ {#eq:tgt-df-coordinates}
Se $(\tilde{x}^j)$ sono le coordinate di una seconda carta, allora
$$ d\tilde{x}^j|_p = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, dx^i|_p , \qquad \omega_i = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \tilde{\omega}_j , $$ {#eq:tgt-covector-change}
dove $\omega_i$ e $\tilde{\omega}_j$ sono le componenti di $\omega$ nelle due basi duali.
:::

::: proof
Per l'@eq:tgt-df, $dx^i|_p(\partial/\partial x^j|_p) = \partial x^i/\partial x^j = \delta^i_j$. Quindi i $dx^i|_p$ formano la base duale. Una funzione lineare è determinata dai suoi valori su una base, il che dà la seconda formula dell'@eq:tgt-df-coordinates. La prima è il caso $\omega = df_p$, poiché $df_p(\partial/\partial x^i|_p) = \partial f/\partial x^i(p)$ per l'@eq:tgt-coordinate-vector. La prima formula dell'@eq:tgt-covector-change è l'@eq:tgt-df-coordinates con $f = \tilde{x}^j$. Per la seconda, $\omega_i = \omega(\partial/\partial x^i|_p)$, e sviluppiamo $\partial/\partial x^i|_p$ con l'@eq:tgt-change-basis.
:::

Confronta le due regole. Le componenti di un vettore tangente cambiano secondo l'@eq:tgt-change-components: le nuove componenti sono la matrice jacobiana moltiplicata per le vecchie. Le componenti di un covettore cambiano nel modo opposto: le vecchie componenti sono la trasposta della matrice jacobiana moltiplicata per le nuove. Per questo motivo la fisica chiama i vettori tangenti contravarianti e i covettori covarianti.

::: example ex:tgt-polar-covectors (Coordinate polari ancora)
Su $\mathbb{R}^2$ privato di una semiretta, con $r = \sqrt{x^2 + y^2}$ e $\theta$ l'angolo, l'@eq:tgt-df-coordinates dà
$$ dr = \frac{x \, dx + y \, dy}{r} , \qquad d\theta = \frac{-y \, dx + x \, dy}{r^2} . $$
Si verificano le relazioni della base duale rispetto all'@ex:tgt-polar: $dr(\partial/\partial r) = (x\cos\theta + y\sin\theta)/r = 1$ e $d\theta(\partial/\partial r) = (-y\cos\theta + x\sin\theta)/r^2 = 0$. Il covettore $d\theta$ è definito su tutto il piano privato dell'origine con questa formula, mentre $\theta$ stesso non lo è. Il Capitolo 10 mostra che nessuna funzione liscia $f$ sul piano privato dell'origine soddisfa $df = d\theta$, e questo è il primo esempio di coomologia di de Rham.
:::

::: example ex:tgt-height-covector (Il differenziale della funzione altezza)
Per l'@ex:tgt-height-differential, nella carta $\varphi_N$,
$$ dh = \frac{4u^1}{(s + 1)^2} \, du^1 + \frac{4u^2}{(s + 1)^2} \, du^2 , $$
che si annulla solo in $\mathbf{u} = \mathbf{0}$, il polo sud. In $\varphi_S$ si annulla solo nel polo nord. Quindi $dh_p = 0$ esattamente nei due poli, il minimo e il massimo di $h$. In tutti gli altri punti, $dh_p$ è un covettore non nullo il cui nucleo è la retta tangente al parallelo per $p$.
:::

## Covettori come mazzi di rette

Un vettore tangente è una freccia. Un covettore si rappresenta meglio come una famiglia di rette parallele. In $\mathbb{R}^2$, il covettore $\omega = a \, dx + b \, dy \ne 0$ ha le rette di livello $ax + by = k$ per $k \in \mathbb{Z}$. Il numero $\omega(\mathbf{v})$ conta quante di queste rette la freccia $\mathbf{v}$ attraversa, con un segno. Un covettore più grande ha rette più fitte. Per $df_p$, le rette sono le curve di livello della parte lineare di $f$ in $p$. Sono le rette tangenti alle curve di livello di $f$, con spaziatura data dal tasso di variazione di $f$. La @fig:tgt-covector mostra un mazzo di questo tipo per $f(x, y) = x^2 + 2y^2$.

::: figure fig:tgt-covector {fig=g4-tgt-covector width=1.0}
Un covettore come mazzo di rette. (a) Le curve di livello $f = 0.25k$ di $f(x, y) = x^2 + 2y^2$ vicino al punto $p = (1, 0.5)$. (b) Il covettore $df_p = 2 \, dx + 2 \, dy$ disegnato con le sue rette di livello $2x + 2y = 0.25k$ attraverso la regione vicina a $p$, con un vettore tangente $\mathbf{v} = (0.25, 0.125)$ in $p$ che termina sulla terza retta dopo quella per $p$, poiché $df_p(\mathbf{v}) = 0.75$.
:::

Questa immagine si adatta al cambio di coordinate. Dilata il piano di $2$ nella direzione $x$. Una freccia diventa più lunga, e le sue componenti crescono di $2$. Un mazzo di rette diventa meno fitto, e le sue componenti si riducono di $2$. Il numero di rette che la freccia attraversa non cambia.

## Il fibrato cotangente

::: definition def:tgt-cotangent-bundle (Fibrato cotangente)
Il **fibrato cotangente** di $M$ è l'unione disgiunta $T^*M = \bigsqcup_{p \in M} T_p^*M$ degli spazi cotangenti, con proiezione $\pi(p, \omega) = p$. Per una carta liscia $(U, (x^i))$ la sua carta naturale manda $\big( p, \sum_i \xi_i \, dx^i|_p \big)$ in $(x^1(p), \dots, x^n(p), \xi_1, \dots, \xi_n)$.
:::

::: lean def:tgt-cotangent-bundle
:::

La dimostrazione del @thm:tgt-tangent-bundle funziona di nuovo, parola per parola. Cambia solo l'applicazione di transizione, che ora è
$$ (\mathbf{x}, \boldsymbol{\xi}) \mapsto \Big( \tau(\mathbf{x}), \, \big( D\tau(\mathbf{x})^{\mathsf T} \big)^{-1} \boldsymbol{\xi} \Big) , $$
per l'@eq:tgt-covector-change. L'inversa di una matrice invertibile a elementi lisci ha elementi lisci, quindi questa applicazione è liscia. Così $T^*M$ è una varietà liscia di dimensione $2n$, e $\pi$ è liscia.

Lo spazio tangente $T_pM$ e lo spazio cotangente $T_p^*M$ hanno tutti e due dimensione $n$, quindi sono isomorfi. Ma non esiste un isomorfismo che venga dalla varietà, poiché le regole di cambio differiscono. Un prodotto scalare su ogni spazio tangente ne fornisce uno, e il Capitolo 7 chiama una scelta di questo tipo una metrica riemanniana.

Il fibrato cotangente è lo spazio delle fasi della meccanica classica. Per un sistema le cui posizioni formano una varietà $M$, con coordinate $q^i$, lo stato è una posizione insieme a un momento, e il momento è un covettore $\sum_i p_i \, dq^i$. Le equazioni di Hamilton sono un campo vettoriale su $T^*M$. Il volume sulla meccanica classica, C8, parte da questa immagine.

::: check chk:tgt-cotangent
1. Calcola $df_{(1, 2)}$ per $f(x, y) = x^2 y$, e valutalo su $\mathbf{v} = (1, -1)$.
2. Scrivi $dx$ in termini di $dr$ e $d\theta$.
3. Qual è la dimensione di $T^*_pM$ per $M = SO(3)$? Per $M = T^*S^2$?
:::
