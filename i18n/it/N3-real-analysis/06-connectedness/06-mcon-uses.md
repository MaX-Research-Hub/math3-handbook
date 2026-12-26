---
title: Usi della connessione
source: content/N3-real-analysis/06-connectedness/06-mcon-uses.md
source_hash: "db357cbc"
translator: agent
reviewed_by: ""
---

La connessione è una proprietà topologica, quindi può dimostrare che due spazi non sono omeomorfi. Applicata allo spazio intero, distingue pochi spazi: $\mathbb{R}$, $\mathbb{R}^2$ e la circonferenza sono tutti connessi. Applicata allo spazio con un punto rimosso, ne distingue molti di più.

## Punti di taglio

::: definition def:mcon-cut-point (Punto di taglio)
Sia $X$ uno spazio metrico connesso. Un punto $p \in X$ è un **punto di taglio** di $X$ quando $X \setminus \{ p \}$ non è connesso.
:::

::: lean def:mcon-cut-point
:::

::: proposition prop:mcon-cut-points (Gli omeomorfismi conservano i punti di taglio)
Sia $h \colon X \to Y$ un omeomorfismo e sia $p \in X$. Allora $X \setminus \{ p \}$ e $Y \setminus \{ h(p) \}$ sono omeomorfi e hanno lo stesso numero di componenti. In particolare, se $X$ è connesso, allora $p$ è un punto di taglio di $X$ esattamente quando $h(p)$ è un punto di taglio di $Y$.
:::

::: proof
La restrizione di $h$ a $X \setminus \{ p \}$ è una biiezione continua su $Y \setminus \{ h(p) \}$, e la sua inversa è la restrizione di $h^{-1}$, che è anch'essa continua. Quindi i due spazi sono omeomorfi. Un omeomorfismo $g$ manda ogni componente $C$ su una componente: $g(C)$ è connesso per il @thm:mcon-image, quindi è contenuto in una componente $D$, e $g^{-1}(D)$ è un insieme connesso che contiene $C$, quindi coincide con $C$. Dunque $g$ induce una biiezione tra le componenti dei due spazi.
:::

::: lean prop:mcon-cut-points
:::

Il numero di componenti di $X \setminus \{ p \}$ è una proprietà del punto $p$ che un omeomorfismo conserva. Quindi due spazi omeomorfi hanno, per ogni $k$, lo stesso numero di punti la cui rimozione lascia $k$ componenti.

::: example ex:mcon-line-plane (La retta e il piano)
La retta $\mathbb{R}$ e il piano $\mathbb{R}^2$ non sono omeomorfi. Ogni punto di $\mathbb{R}$ è un punto di taglio, poiché $\mathbb{R} \setminus \{ p \}$ non è un intervallo. Il piano non ha punti di taglio. Siano $x, y$ punti di $\mathbb{R}^2 \setminus \{ p \}$. Se il segmento da $x$ a $y$ non contiene $p$, li unisce. Altrimenti prendiamo un punto $z$ fuori dalla retta per $x$ e $y$. I segmenti da $x$ a $z$ e da $z$ a $y$ non contengono $p$ e insieme uniscono $x$ a $y$. Quindi $\mathbb{R}^2 \setminus \{ p \}$ è connesso per cammini, e quindi connesso per il @thm:mcon-path-connected. Lo stesso ragionamento vale in $\mathbb{R}^n$ per ogni $n \ge 2$.
:::

Il ragionamento non distingue $\mathbb{R}^2$ da $\mathbb{R}^3$, poiché nessuno dei due ha un punto di taglio. Il fatto che non siano omeomorfi è un teorema di Brouwer, la cui dimostrazione richiede gli strumenti della topologia algebrica.

::: example ex:mcon-intervals-circle (Intervalli e circonferenza)
1. Gli intervalli $[0, 1]$, $[0, 1)$ e $(0, 1)$ sono a due a due non omeomorfi. Ogni punto di $(0, 1)$ è un punto di taglio. L'intervallo $[0, 1)$ ha un punto che non è punto di taglio, il punto $0$, e $[0, 1]$ ne ha due, i punti $0$ e $1$.
2. La circonferenza $S$ non ha punti di taglio. Se $p = (\cos s, \sin s)$, allora $S \setminus \{ p \}$ è l'immagine dell'intervallo $(s, s + 2\pi)$ tramite l'applicazione $t \mapsto (\cos t, \sin t)$, quindi è connessa. Ogni intervallo con più di un punto ha punti di taglio, quindi $S$ non è omeomorfa a nessun intervallo. Questo è il risultato dell'@exr:mcont-circle-interval.
:::

## Le lettere dell'alfabeto

Disegniamo le lettere maiuscole come unioni di segmenti e archi nel piano, come nella @fig:mcon-letters. Quali sono omeomorfe tra loro? I punti di taglio rispondono alla maggior parte di queste domande.

::: example ex:mcon-letters (Le lettere T, O e X)
1. Nella lettera T, rimuovere il punto dove si incontrano i tre tratti lascia tre componenti. Rimuovendo un altro punto qualsiasi ne restano al massimo due.
2. Nella lettera O, una circonferenza, rimuovere un punto qualsiasi lascia una componente.
3. Nella lettera X, rimuovere il punto d'intersezione lascia quattro componenti.

Quindi T ha un punto di ordine tre e X un punto di ordine quattro, mentre O non ha punti di taglio. Per la @prop:mcon-cut-points nessuna delle tre lettere è omeomorfa a un'altra.
:::

::: figure fig:mcon-letters {fig=n3-mcon-letters width=0.7}
Le lettere T, O e X con un punto rimosso, indicato da un cerchietto vuoto. I colori distinguono le componenti rimanenti: tre per T, una per O e quattro per X.
:::

L'@exr:mcon-letters classifica tutto l'alfabeto nello stesso modo. Alcune coppie richiedono più dei punti di taglio. Le lettere I e S sono omeomorfe: ciascuna è l'immagine di $[0, 1]$ tramite un'applicazione continua e iniettiva, che è un omeomorfismo sulla sua immagine per il @thm:mcont-compact-bijection. Quindi entrambe sono omeomorfe a $[0, 1]$.

## Punti fissi e applicazioni costanti

La connessione dà anche risultati di esistenza, attraverso il @cor:mcon-ivt.

::: example ex:mcon-fixed-point (Un punto fisso su un intervallo)
Sia $f \colon [0, 1] \to [0, 1]$ continua. La funzione $g(x) = f(x) - x$ è continua, con $g(0) = f(0) \ge 0$ e $g(1) = f(1) - 1 \le 0$. Per il @cor:mcon-ivt esiste un $x$ tale che $g(x) = 0$, cioè $f(x) = x$. Questa è la @prop:fixed-point-interval di N1.
:::

Uno spazio $X$ ha la [proprietà del punto fisso]{.idx} quando ogni applicazione continua $X \to X$ ha un punto fisso. Questa è una proprietà topologica. Se $h \colon X \to Y$ è un omeomorfismo e $f \colon Y \to Y$ è continua, allora $h^{-1} \circ f \circ h$ ha un punto fisso $x$, e $h(x)$ è un punto fisso di $f$. La circonferenza non ha questa proprietà, poiché una rotazione di angolo $\pi$ sposta ogni punto. Quindi questa è una seconda dimostrazione che la circonferenza e $[0, 1]$ non sono omeomorfe.

L'ultimo uso unisce la connessione e la disconnessione totale.

::: proposition prop:mcon-constant (Applicazioni continue verso spazi totalmente disconnessi)
Sia $X$ connesso e sia $Y$ totalmente disconnesso. Ogni applicazione continua $f \colon X \to Y$ è costante.
:::

::: proof
L'immagine $f(X)$ è connessa per il @thm:mcon-image. Un sottoinsieme connesso di $Y$ è contenuto in una componente, che è un punto. Quindi $f(X)$ ha al più un punto.
:::

::: lean prop:mcon-constant
:::

Quindi una funzione continua $f \colon \mathbb{R} \to \mathbb{R}$ che assume solo valori razionali è costante, poiché i suoi valori formano un sottoinsieme connesso di $\mathbb{Q}$. Lo stesso vale per le applicazioni continue da un intervallo all'insieme di Cantor o a $\mathbb{Q}_p$.

::: check chk:mcon-uses
1. Quali punti della lettera L sono punti di taglio? Quanti punti della lettera E lasciano tre componenti quando vengono rimossi?
2. Sia $L = ([0, 1) \times \{ 0 \}) \cup (\{ 0 \} \times [0, 1))$, una L con bracci aperti. $L$ è omeomorfa a $(0, 1)$? È omeomorfa a $[0, 1)$?
3. L'intervallo $(0, 1)$ ha la proprietà del punto fisso? E $\mathbb{R}$?
:::
