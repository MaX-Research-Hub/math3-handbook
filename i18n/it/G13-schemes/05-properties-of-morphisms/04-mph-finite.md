---
title: Finiti, interi e quasifiniti
source: content/G13-schemes/05-properties-of-morphisms/04-mph-finite.md
source_hash: "ed05ea90"
translator: agent
reviewed_by: ""
---

## Tre curve su una retta

Guarda tre morfismi verso la retta $\mathbb{A}^1_k = \operatorname{Spec} k[t]$ (@fig:mph-finite).

- La parabola $\operatorname{Spec} k[t, x]/(x^2 - t)$. L'equazione $x^2 = t$ è monica in $x$, quindi nessuna radice va all'infinito.
- L'iperbole $\operatorname{Spec} k[t, x]/(tx - 1)$. Quando $t$ tende a $0$, il punto sopra $t$ va all'infinito.
- L'unione della retta e di una retta verticale, $\operatorname{Spec} k[t, x]/(tx)$. Sopra $t = 0$ c'è un'intera retta.

Tutte e tre sono di tipo finito. Per la prima, l'anello $k[t] \oplus k[t]x$ è un modulo finitamente generato su $k[t]$.

::: figure fig:mph-finite {fig=g13-mph-finite width=0.95}
Tre morfismi verso la retta. A sinistra: un morfismo finito, con al più due punti in ogni fibra. Per $t < 0$ la fibra è un punto con campo residuo $\mathbb{C}$, cosa che la figura reale non mostra. Al centro: fibre finite, e un'immagine che non è chiusa. A destra: una fibra infinita.
:::

::: definition def:mph-finite (Morfismi finiti, interi e quasifiniti)
Sia $f : X \to Y$ un morfismo di schemi.

1. $f$ è un **morfismo finito di schemi** se è affine e $\mathcal{O}_X(f^{-1}(V))$ è una $\mathcal{O}_Y(V)$-algebra finita per ogni aperto affine $V$ di $Y$. Questo significa che è finitamente generata come modulo (@def:intx-finite-algebra).
2. $f$ è un **morfismo intero** se è affine e $\mathcal{O}_X(f^{-1}(V))$ è intero sull'immagine di $\mathcal{O}_Y(V)$ per ogni aperto affine $V$ di $Y$.
3. $f$ è un **morfismo quasifinito** se è di tipo finito e ogni fibra ha un numero finito di punti.
:::

::: lean def:mph-finite
:::

In G7 un [[finite-morphism|morfismo finito]] è un morfismo di varietà con la stessa condizione sugli aperti affini (@def:vdim-finite). L'equivalenza del @thm:schm-varieties trasforma una nozione nell'altra.

::: pitfall pit:mph-finite-words (Finito e di tipo finito)
«Finito» riguarda i generatori di un modulo, «di tipo finito» i generatori di un'algebra. La retta sopra un punto, $\operatorname{Spec} k[x] \to \operatorname{Spec} k$, è di tipo finito. Non è finita, poiché $1, x, x^2, \dots$ sono linearmente indipendenti su $k$.
:::

::: proposition prop:mph-finite-local (Criteri per finito e intero)
1. Per dimostrare che $f : X \to Y$ è finito, o intero, basta verificare la condizione per gli elementi di un ricoprimento aperto affine di $Y$.
2. I morfismi finiti e interi sono stabili per composizione e per cambio di base. I morfismi quasifiniti sono stabili per composizione.
3. Un morfismo è finito esattamente quando è intero e di tipo finito.
:::

::: proof
1. Usiamo il @lem:mph-communication. La parte «affine» è il @thm:mph-affine-local. Sia $V = \operatorname{Spec} A$ e $f^{-1}(V) = \operatorname{Spec} B$. La condizione *Giù* vale, perché i generatori del modulo $B$ generano $B_a$ su $A_a$, e un'equazione monica resta monica. Per *Su*, siano $a_1, \dots, a_n$ elementi che generano l'ideale $A$.

   Supponi che ogni $B_{a_i}$ sia finito su $A_{a_i}$. Per ogni $i$ prendi un numero finito di generatori che provengono da $B$. Sia $M \subseteq B$ l'$A$-modulo generato da tutti questi elementi. Allora $(B/M)_{a_i} = 0$ per ogni $i$, quindi $B = M$ è finitamente generato.

   Supponi che ogni $B_{a_i}$ sia intero su $A_{a_i}$, e sia $b \in B$. Per il caso finito, l'algebra $A[b]$ è finita su $A$, perché ogni $A_{a_i}[b]$ è finita su $A_{a_i}$. Quindi $b$ è intero sull'immagine di $A$ (@thm:intx-integral-criteria).
2. Per la parte 1 questa è una questione su algebre. Se $b_1, \dots, b_m$ generano l'$A$-modulo $B$ e $c_1, \dots, c_n$ generano il $B$-modulo $C$, allora i prodotti $b_ic_j$ generano l'$A$-modulo $C$. Le estensioni intere si compongono in torri per la @prop:intx-tower. Se $b_1, \dots, b_m$ generano $B$ su $A$, allora i $b_i \otimes 1$ generano $B \otimes_A A'$ su $A'$. Se $B$ è intero su $A$, allora gli elementi $b \otimes 1$ sono interi su $A'$ e generano l'algebra $B \otimes_A A'$. Per i morfismi quasifiniti usa la @prop:mph-finite-type-permanence, e osserva che un'unione finita di insiemi finiti è finita.
3. Questa è la @prop:intx-tower per le algebre: un'algebra finita è intera, e un'algebra intera con un numero finito di generatori è finita. Lo dimostri in Lean nell'@exr:mph-lean.
:::

::: lean prop:mph-finite-local
:::

::: proposition prop:mph-finite-closed (I morfismi finiti sono chiusi con fibre finite)
Sia $f : X \to Y$ un morfismo di schemi.

1. Se $f$ è intero, allora $f(Z)$ è chiuso in $Y$ per ogni sottoinsieme chiuso $Z$ di $X$.
2. Se $f$ è finito, allora $f$ è quasifinito. Se l'$\mathcal{O}_Y(V)$-modulo $\mathcal{O}_X(f^{-1}(V))$ è generato da $n$ elementi, allora ogni fibra sopra un punto di $V$ ha al più $n$ punti. Ogni punto di una fibra è chiuso in questa fibra.
:::

::: proof
1. Un sottoinsieme di $Y$ è chiuso quando la sua intersezione con ogni elemento di un ricoprimento aperto è chiusa lì. Sia quindi $Y = \operatorname{Spec} A$, $X = \operatorname{Spec} B$ e $Z = V(J)$. Sia $I$ la controimmagine di $J$ in $A$. Allora $A/I \to B/J$ è iniettivo, e $B/J$ è intero su $A/I$. Per il @thm:intx-lying-over ogni primo di $A$ che contiene $I$ è la controimmagine di un primo di $B$ che contiene $J$. Quindi $f(Z) = V(I)$, un chiuso.
2. Un'algebra finita è di tipo finito. Sia $y \in V$ e $B = \mathcal{O}_X(f^{-1}(V))$. La fibra è $\operatorname{Spec} F$ con $F = B \otimes \kappa(y)$, uno spazio vettoriale su $\kappa(y)$ di dimensione al più $n$. Per un primo $\mathfrak{q}$ di $F$, il dominio $F/\mathfrak{q}$ è intero sul campo $\kappa(y)$, quindi è un campo per la @prop:intx-field. Quindi tutti i primi sono massimali, e tutti i punti sono chiusi. Se $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ sono ideali massimali distinti, allora $F \to F/\mathfrak{q}_1 \times \dots \times F/\mathfrak{q}_r$ è suriettivo per il @thm:rcrt-crt. Il secondo membro ha dimensione almeno $r$, quindi $r \le n$.
:::

::: lean prop:mph-finite-closed
:::

Il cambio di base di un morfismo finito è finito, quindi l'immagine di un chiuso resta chiusa dopo ogni cambio di base. Il Capitolo 6 dà un nome a questa proprietà e costruisce su di essa la nozione di morfismo proprio.

::: example ex:mph-root-five (Un morfismo finito sugli interi)
Sia $X = \operatorname{Spec}\mathbb{Z}[\sqrt{5}]$, con $\mathbb{Z}[\sqrt{5}] = \mathbb{Z}[x]/(x^2 - 5)$. Come $\mathbb{Z}$-modulo l'anello ha base $1, \sqrt{5}$. Quindi $X \to \operatorname{Spec}\mathbb{Z}$ è finito, e ogni fibra sopra un primo $p$ è lo spettro di un'algebra di dimensione $2$ su $\mathbb{F}_p$.

| $p$ | $x^2 - 5$ modulo $p$ | fibra |
| --- | --- | --- |
| $2$ | $(x + 1)^2$ | un punto doppio |
| $3$ | irriducibile | un punto con $9$ elementi nel campo residuo |
| $5$ | $x^2$ | un punto doppio |
| $11$ | $(x - 4)(x + 4)$ | due punti |

La dimensione $2$ c'è sempre, come numero di punti, oppure nel campo residuo, oppure nelle funzioni nilpotenti. Nella @sec:mph-normal troviamo una differenza tra i punti doppi sopra $2$ e sopra $5$.
:::

## Quasifinito è più debole

::: example ex:mph-hyperbola (Quasifinito ma non finito)
1. La proiezione dell'iperbole $tx = 1$ sulla retta delle $t$ è un isomorfismo sull'aperto $D(t)$. Quindi è l'inclusione della retta privata dello $0$ nella retta. Tutte le fibre hanno al più un punto, e il morfismo è di tipo finito. La sua immagine $D(t)$ non è chiusa, quindi per la @prop:mph-finite-closed non è finito.
2. Un morfismo quasifinito con immagine chiusa è finito? No. Aggiungi il punto mancante al dominio: sia $X$ l'unione disgiunta di $D(t)$ e del punto $\{0\}$. Allora $X \to \mathbb{A}^1_k$ è biiettivo e quasifinito. Se fosse finito, la restrizione al sottoinsieme chiuso $D(t)$ di $X$ avrebbe immagine chiusa.
:::

## Una mappa delle proprietà

Le proprietà delle ultime tre sezioni si implicano a vicenda come nella @fig:mph-table. Un'immersione chiusa è finita (@exr:mph-closed-immersion-finite). Finito è intero insieme a tipo finito, e un morfismo intero è affine per definizione. Un morfismo affine è quasicompatto. Nessuna freccia può essere invertita.

::: figure fig:mph-table {fig=g13-mph-table width=0.95}
Proprietà dei morfismi. Una freccia significa che la prima proprietà implica la seconda. Il testo su una freccia è un morfismo che ha la seconda proprietà ma non la prima. Qui $D(t)$ è la retta privata dell'origine, $\mathbb{A}^2 \setminus 0$ è il piano privato dell'origine, $\overline{\mathbb{Q}}$ è il campo dei numeri algebrici e «pt» è $\operatorname{Spec} k$.
:::

Due degli esempi mostrano inoltre che nessuna freccia manca tra la colonna di sinistra e quella di destra. Il campo $\overline{\mathbb{Q}}$ è intero su $\mathbb{Q}$, ma non è di tipo finito, poiché un'estensione algebrica finitamente generata ha grado finito. L'inclusione $\mathbb{A}^2 \setminus 0 \to \mathbb{A}^2$ è quasifinita, ma non è affine.

::: check chk:mph-finite
1. $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ è finito? È quasifinito? E $\operatorname{Spec}\mathbb{F}_2 \to \operatorname{Spec}\mathbb{Z}$?
2. Dimostra che $\operatorname{Spec} k[\varepsilon] \to \operatorname{Spec} k$ con $\varepsilon^2 = 0$ è finito e biiettivo. È un isomorfismo?
3. Per quali $n$ il morfismo $\mathbb{A}^1_k \to \mathbb{A}^1_k$, $t \mapsto t^n$, è finito? Quanti punti ha, al più, la fibra sopra un punto?
4. Sia $X \to Y$ finito e $Y$ noetheriano. $X$ è noetheriano?
:::
