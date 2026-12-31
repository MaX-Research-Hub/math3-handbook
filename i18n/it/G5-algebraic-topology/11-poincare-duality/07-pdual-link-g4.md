---
title: "Collegamento: orientamenti differenziabili e de Rham"
source: content/G5-algebraic-topology/11-poincare-duality/07-pdual-link-g4.md
source_hash: "79a9ea46"
translator: agent
reviewed_by: ""
---

G4 orienta le varietà differenziabili con carte e integra forme differenziali. Questa sezione confronta quella teoria con quella omologica del capitolo. I capitoli successivi non la usano.

## Due tipi di orientamento {#sec:pdual-link-orientation link=G4}

Sia $M$ una varietà differenziabile di dimensione $n$ con un orientamento nel senso della @def:stk-orientation. Fissa il generatore $g$ di $H_n(\mathbb{R}^n \mid 0)$ dato dal simplesso standard. Per una carta positiva $(U, x)$ e $p \in U$, l'escissione e la traslazione per $x(p)$ mandano $g$ in un generatore $\mu_p$ di $H_n(M \mid p)$. Un'applicazione lineare $A$ agisce su $H_n(\mathbb{R}^n \mid 0)$ con il segno di $\det A$, poiché $GL_n(\mathbb{R})$ ha due componenti per archi e una riflessione ha grado $-1$. Un diffeomorfismo che fissa $0$ agisce con la sua derivata in $0$. Due carte positive differiscono per un'applicazione con determinante jacobiano positivo, quindi definiscono lo stesso $\mu_p$. Le classi $\mu_p$ sono localmente coerenti, poiché una carta ricopre un'intera palla. Un orientamento differenziabile induce quindi un orientamento omologico.

Viceversa, un orientamento omologico rende una carta con dominio connesso positiva o negativa, a seconda che mandi ogni $\mu_p$ in $g$ o in $-g$. Su una varietà differenziabile le due nozioni di orientabilità coincidono. Il rivestimento doppio degli orientamenti della @def:stk-orientation-cover è il rivestimento $\hat{M}$ della @prop:pdual-orientation-cover, con due punti sopra ogni $p$. La @prop:stk-double-cover mostra che è orientato.

## Integrali e classe fondamentale {#sec:pdual-link-integration link=G4}

Sia $M$ una varietà differenziabile compatta, connessa, orientata e di dimensione $n$, senza bordo. Per il @thm:drc-de-rham la coomologia di de Rham di $M$ è isomorfa a $H^\bullet(M; \mathbb{R})$, e il prodotto esterno diventa il prodotto cup. Con questo isomorfismo
$$ \int_M \omega = \langle [\omega], [M] \rangle , $$ {#eq:pdual-integral}
dove $[M] \in H_n(M; \mathbb{R})$ è la classe fondamentale dell'orientamento. Tutti e due i membri sono applicazioni lineari su uno spazio di dimensione $1$, per il @thm:drc-top-cohomology e il @thm:pdual-top-homology. Una forma con supporto in una piccola palla di una carta positiva e con integrale $1$ dà $1$ in tutti e due i membri.

Allora l'@eq:drc-poincare-pairing diventa
$$ \int_M \omega \wedge \eta = \langle [\omega] \smile [\eta], [M] \rangle . $$
Così la @prop:drc-poincare-duality, che G4 enuncia senza dimostrazione, è la parte 1 del @thm:pdual-pairing con $R = \mathbb{R}$. La dimostrazione citata in G4 usa forme a supporto compatto e Mayer-Vietoris su un ricoprimento buono, la stessa induzione del @lem:pdual-mv. La parte 2 del @thm:drc-top-cohomology, secondo cui $H^n = 0$ per una $M$ non orientabile, segue dalla parte 2 del @thm:pdual-top-homology. Infatti il @thm:coh-uct su $\mathbb{R}$ dà $H^n(M; \mathbb{R}) \cong \operatorname{Hom}(H_n(M), \mathbb{R}) \oplus \operatorname{Ext}(H_{n-1}(M), \mathbb{R})$. Il primo termine è $0$, e il secondo è $0$ poiché $H_{n-1}(M)$ è finitamente generato e $\mathbb{R}$ è divisibile.

## Il grado modulo 2 {#sec:pdual-link-degree link=G4}

Sia $F \colon M \to N$ un'applicazione differenziabile tra varietà $n$-dimensionali chiuse, con $N$ connessa. Allora $F_* [M] = d \, [N]$ in $H_n(N; \mathbb{Z}/2) \cong \mathbb{Z}/2$, con le classi fondamentali del @thm:pdual-fundamental-class. Questo è il grado della @def:cell-degree con $\mathbb{Z}/2$ al posto di $\mathbb{Z}$. Allora $d$ è il grado modulo 2 della @def:pou-mod2-degree.

Scegli un valore regolare $y$ con le controimmagini $x_1, \ldots, x_r$. Scegli palle disgiunte $B_i$ attorno agli $x_i$ che $F$ manda diffeomorficamente su una palla attorno a $y$. Per il @thm:pdual-top-homology, $[N]$ va nel generatore di $H_n(N \mid y; \mathbb{Z}/2)$. L'immagine di $[M]$ in $H_n(M \mid \{ x_1, \ldots, x_r \}; \mathbb{Z}/2)$ è la somma dei generatori locali, uno per ogni $B_i$, per escissione. Ognuno va nel generatore in $y$. Quindi $d \equiv r$ modulo $2$. Poiché $F_*$ dipende solo dalla classe di omotopia di $F$, questo dimostra di nuovo il @thm:pou-mod2-degree quando $N$ è chiusa. Con gli orientamenti e $\mathbb{Z}$, lo stesso ragionamento conta gli $x_i$ con i segni dei determinanti jacobiani.
