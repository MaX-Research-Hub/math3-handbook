---
title: Morfismi proiettivi
source: content/G13-schemes/07-proj/06-prj-projective.md
source_hash: "13a01019"
translator: agent
reviewed_by: ""
---

## La definizione e il risultato principale

::: definition def:prj-projective (Morfismo proiettivo) {lean="none: the definition uses projective space over a ring as a scheme, which Mathlib does not have"}
Un morfismo $f : X \to S$ è un **morfismo proiettivo** se per qualche $n \ge 0$ è una composizione
$$ X \xrightarrow{\ i\ } \mathbb{P}^n_S \xrightarrow{\ \pi\ } S $$ {#eq:prj-factor}
con un'immersione chiusa $i$ e la proiezione $\pi$. Diciamo allora che $X$ è *proiettivo su* $S$. Per $S = \operatorname{Spec} A$ diciamo «proiettivo su $A$».
:::

Come mostra la @fig:prj-factor, $i$ dà le coordinate su $X$. La definizione chiede solo che esista un $i$ di questo tipo. Non fa parte dei dati.

::: figure fig:prj-factor {fig=g13-prj-factor width=0.95}
Un morfismo proiettivo. Lo schema $X$ è una parte chiusa di $\mathbb{P}^n_S$, e $f$ è la proiezione. La fibra di $X$ sopra un punto $s$ è un sottoschema chiuso dello spazio proiettivo su $\kappa(s)$.
:::

::: theorem thm:prj-projective-proper (I morfismi proiettivi sono propri) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
Ogni morfismo proiettivo è proprio.
:::

::: proof
L'immersione chiusa $i$ è propria (@prop:vlc-finite-proper) e $\pi$ è propria (@thm:prj-space-proper). Le composizioni di morfismi propri sono proprie (@prop:vlc-proper-rules).
:::

Questo è il risultato principale della prima metà del volume. Fornisce molti morfismi propri, e la dimostrazione consiste nel trovare equazioni omogenee. Per la @prop:vlc-image ogni morfismo da uno schema proiettivo su $S$ a uno schema separato su $S$ ha immagine chiusa.

::: corollary cor:prj-projective-affine (Schemi proiettivi su un anello) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
Consideriamo le $A$-algebre graduate $S_\bullet$ generate da un numero finito di elementi di grado $1$ su $S_0$ e per cui $A \to S_0$ è suriettivo. Uno schema $X$ su $A$ è proiettivo su $A$ esattamente quando $X \cong \operatorname{Proj} S_\bullet$ per una di queste algebre.
:::

::: proof
Per il @thm:prj-saturation ogni sottoschema chiuso di $\mathbb{P}^n_A$ è $\operatorname{Proj} A[x_0, \dots, x_n]/I$ per un ideale omogeneo $I$. Viceversa, siano $s_0, \dots, s_n$ generatori di $S_\bullet$ su $S_0$, di grado $1$. L'omomorfismo $A[x_0, \dots, x_n] \to S_\bullet$ con $x_i \mapsto s_i$ è suriettivo, e la @prop:prj-maps dà un'immersione chiusa in $\mathbb{P}^n_A$.
:::

::: remark rem:prj-wider (Una definizione più ampia)
Al posto di $\mathbb{P}^n_S$, Grothendieck ammette i fibrati proiettivi di fasci quasicoerenti di tipo finito su $S$ [@grothendieck1961a, Definition 5.5.2]. Per $S$ affine le due definizioni coincidono [@grothendieck1961a, Remark 5.5.4]. In generale la sua classe è più ampia. Consulta la definizione quando usi un teorema di un altro libro.
:::

## L'embedding di Segre

Un prodotto di due spazi proiettivi in generale non è uno spazio proiettivo. È però un sottoschema chiuso di uno spazio proiettivo più grande. Sia $N = (m + 1)(n + 1) - 1$ e siano $z_{ij}$ con $0 \le i \le m$ e $0 \le j \le n$ le coordinate su $\mathbb{P}^N$.

::: proposition prop:prj-segre (Embedding di Segre e regole per i morfismi proiettivi) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
Sia $S$ uno schema.

1. L'applicazione $\big( (x_i), (y_j) \big) \mapsto (x_iy_j)$ definisce un'immersione chiusa $\sigma : \mathbb{P}^m_S \times_S \mathbb{P}^n_S \to \mathbb{P}^N_S$. La sua immagine è il sottoschema chiuso con equazioni
$$ z_{ij}z_{kl} = z_{il}z_{kj} \qquad (0 \le i, k \le m, \ 0 \le j, l \le n) . $$ {#eq:prj-segre}
2. Un cambio di base di un morfismo proiettivo è proiettivo.
3. Una composizione di due morfismi proiettivi è proiettiva.
:::

::: proof
1. Le immersioni chiuse sono stabili per cambio di base, e lo sono anche le equazioni. Poni quindi $S = \operatorname{Spec}\mathbb{Z}$. Siano $U_i$, $V_j$ e $W_{ij}$ gli aperti in cui $x_i \ne 0$, $y_j \ne 0$ e $z_{ij} \ne 0$. Il prodotto $U_i \times V_j$ è affine, e il suo anello $B_{ij}$ è l'anello dei polinomi negli $x_k/x_i$ con $k \ne i$ e negli $y_l/y_j$ con $l \ne j$. Su questo pezzo il vettore di tutti gli $(x_k/x_i)(y_l/y_j)$ ha una coordinata uguale a $1$, e quindi definisce un morfismo verso $\mathbb{P}^N$ (@lem:schm-vector-map). Sull'intersezione di due pezzi i due vettori differiscono per un'unità. Quindi i morfismi si incollano in $\sigma$.

Su $U_k \times V_l$ la controimmagine di $W_{ij}$ è l'insieme dove $(x_i/x_k)(y_j/y_l)$ è un'unità, e questo coincide con la parte in $U_i \times V_j$. Quindi $\sigma^{-1}(W_{ij}) = U_i \times V_j$, e lì $\sigma$ è dato da
$$ \mathbb{Z}\Big[ \frac{z_{kl}}{z_{ij}} \Big] \to B_{ij} , \qquad \frac{z_{kl}}{z_{ij}} \mapsto \frac{x_k}{x_i} \cdot \frac{y_l}{y_j} . $$ {#eq:prj-segre-pieces}
Questa applicazione è suriettiva: prendi $l = j$ oppure $k = i$. Quindi $\sigma$ è un'immersione chiusa sopra ogni $W_{ij}$, e quindi è un'immersione chiusa. Le equazioni @eq:prj-segre sono vere per $z_{ij} = x_iy_j$. Su $W_{ij}$ esse danno $z_{kl}/z_{ij} = (z_{kj}/z_{ij})(z_{il}/z_{ij})$. Modulo queste relazioni l'anello a sinistra è generato dagli $z_{kj}/z_{ij}$ e dagli $z_{il}/z_{ij}$, che vanno nelle variabili indipendenti di $B_{ij}$. Le equazioni generano quindi il nucleo.

2. Per $S' \to S$ il cambio di base dell'@eq:prj-factor è $X \times_S S' \to \mathbb{P}^n_{S'} \to S'$, con un'immersione chiusa a sinistra (@prop:fpr-immersions).

3. Sia $X \to Y$ fattorizzato attraverso un'immersione chiusa $X \to \mathbb{P}^m_Y$, e $Y \to S$ attraverso un'immersione chiusa $Y \to \mathbb{P}^n_S$. Abbiamo $\mathbb{P}^m_Y = \mathbb{P}^m_S \times_S Y$. Questo dà le immersioni chiuse
$$ X \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S . $$ {#eq:prj-composition}
La loro composizione è un'immersione chiusa su $S$.
:::

Per le varietà la parte 1 è la @prop:mrat-segre. La novità è che le equazioni valgono su ogni base, per esempio modulo ogni primo. L'@exr:prj-product usa lo stesso embedding per un prodotto $X \times_S Y$.

::: example ex:prj-diagonal (La diagonale della retta)
Sia $m = n = 1$. L'embedding di Segre trasforma $\mathbb{P}^1_S \times_S \mathbb{P}^1_S$ nella quadrica $z_{00}z_{11} = z_{01}z_{10}$ in $\mathbb{P}^3_S$. La diagonale ha equazione $x_0y_1 = x_1y_0$. Su $U_0 \times V_0$ ciò dice $x_1/x_0 = y_1/y_0$, e su $U_0 \times V_1$ dice $(x_1/x_0)(y_0/y_1) = 1$. Nelle coordinate $z_{ij}$ l'equazione è $z_{01} = z_{10}$. Quindi la diagonale è una sezione piana della quadrica. È la conica $z_{00}z_{11} = z_{01}^2$, e $(x_0 : x_1)$ va in $(x_0^2 : x_0x_1 : x_1^2)$.
:::

::: check chk:prj-projective
1. Perché $\mathbb{A}^1_S \to S$ non è proiettivo per $S \ne \emptyset$? Usa un risultato, non la definizione.
2. Quante equazioni @eq:prj-segre ci sono per $m = 1$ e $n = 2$, se escludiamo le ripetizioni e i casi $0 = 0$?
3. Sia $X$ proiettivo su $S$ e sia $Z$ un sottoschema chiuso di $X$. Anche $Z$ è proiettivo su $S$?
4. L'anello $S_\bullet = k[x][y]$ con $\deg x = 0$ e $\deg y = 1$ è generato in grado $1$ su $S_0$. Lo schema $\operatorname{Proj} S_\bullet$ è proiettivo su $k$?
:::
