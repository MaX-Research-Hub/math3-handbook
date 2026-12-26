---
title: Immagini, unioni e chiusure
source: content/N3-real-analysis/06-connectedness/03-mcon-images.md
source_hash: "756beda1"
translator: agent
reviewed_by: ""
---

Gli intervalli sono i primi insiemi connessi. Questa sezione ne costruisce altri mediante tre strumenti: immagini continue, unioni che condividono punti e chiusure. Ogni dimostrazione usa il criterio della @prop:mcon-two-values con applicazioni a valori in $\{ 0, 1 \}$.

## Immagini continue

::: theorem thm:mcon-image (Immagini continue di insiemi connessi)
Sia $f \colon X \to Y$ continua e sia $A \subseteq X$ connesso. Allora $f(A)$ è un insieme connesso.
:::

::: proof
Sia $g \colon f(A) \to \{ 0, 1 \}$ continua. L'applicazione $g \circ f$ dal sottospazio $A$ a $\{ 0, 1 \}$ è continua, quindi è costante, poiché $A$ è connesso. Ogni punto di $f(A)$ è della forma $f(a)$ per qualche $a \in A$, quindi $g$ è costante su $f(A)$. Dunque $f(A)$ soddisfa il criterio della @prop:mcon-two-values.
:::

::: lean thm:mcon-image
:::

Un omeomorfismo e la sua inversa mandano entrambi insiemi connessi in insiemi connessi. Quindi la connessione è una proprietà topologica nel senso della @def:mcont-topological-property. Per una funzione reale, il @thm:mcon-intervals dà il risultato di N1 per cui l'immagine di un intervallo è un intervallo (@cor:int-image-interval).

::: example ex:mcon-images (Insiemi connessi come immagini)
1. La circonferenza $S = \{ (\cos t, \sin t) : t \in [0, 2\pi] \}$ è l'immagine di $[0, 2\pi]$ mediante un'applicazione continua, quindi è un insieme connesso.
2. Sia $f$ continua su un intervallo $I$. Il grafico $\{ (x, f(x)) : x \in I \}$ è l'immagine di $I$ mediante l'applicazione continua $x \mapsto (x, f(x))$, quindi è un insieme connesso.
3. Il segmento $[x, y] = \{ x + t (y - x) : t \in [0, 1] \}$ tra due punti di $\mathbb{R}^n$ è l'immagine di $[0, 1]$, quindi è un insieme connesso.
:::

::: example ex:mcon-opposite-points (Punti antipodali di una circonferenza)
Sia $f$ una funzione reale continua sulla circonferenza $S$, come una temperatura lungo l'equatore. Mostriamo che due punti antipodali hanno lo stesso valore. Sia $g(p) = f(p) - f(-p)$ per $p \in S$. Allora $g$ è continua e $g(-p) = -g(p)$. Quindi $g$ assume un valore $\ge 0$ e un valore $\le 0$, e $0$ è compreso tra essi. Per il @cor:mcon-ivt esiste un $p$ tale che $g(p) = 0$, cioè $f(p) = f(-p)$.
:::

## Unioni

L'unione di due insiemi connessi può spezzarsi, come mostra $[0, 1] \cup [2, 3]$. Se i due insiemi condividono un punto, come nella @fig:mcon-union-common-point, l'unione resta tutta d'un pezzo.

::: proposition prop:mcon-unions (Unioni di insiemi connessi)
1. Siano $(A_i)_{i \in I}$ insiemi connessi con un punto comune $p$. Allora $\bigcup_{i} A_i$ è un insieme connesso.
2. Sia $A_0$ connesso e ogni $A_i$ connesso con $A_i \cap A_0 \ne \emptyset$. Allora $A_0 \cup \bigcup_{i} A_i$ è un insieme connesso.
:::

::: proof
*Punto 1.* Sia $g$ un'applicazione continua da $B = \bigcup_i A_i$ a $\{ 0, 1 \}$. Su ogni insieme connesso $A_i$ l'applicazione $g$ è costante, e il suo valore è $g(p)$. Ogni punto di $B$ appartiene a qualche $A_i$, quindi $g$ è costante e si applica la @prop:mcon-two-values.

*Punto 2.* Se $A_0$ è vuoto, non ci sono insiemi $A_i$ e non c'è nulla da dimostrare. Altrimenti prendiamo $p \in A_0$. Per ogni $i$, scegliamo un punto $q_i \in A_0 \cap A_i$. Il punto 1 con il punto comune $q_i$ mostra che $A_0 \cup A_i$ è un insieme connesso. Tutti questi insiemi contengono $p$, e il punto 1 si applica di nuovo a essi.
:::

::: lean prop:mcon-unions
:::

::: figure fig:mcon-union-common-point {fig=n3-mcon-union-common-point width=0.6}
Un segmento $A_1$, una circonferenza $A_2$ e una curva ondulata $A_3$, ciascuno connesso, passano per un punto comune $p$. La loro unione è un insieme connesso.
:::

Il punto 1 dà gli spazi connessi di $\mathbb{R}^n$ che usiamo più spesso. Ogni retta $\{ t v : t \in \mathbb{R} \}$ passante per $0$ è l'immagine di $\mathbb{R}$, quindi è un insieme connesso, e tutte contengono $0$. Dunque $\mathbb{R}^n$ è uno spazio connesso. Allo stesso modo, una palla aperta o chiusa di $\mathbb{R}^n$ di centro $c$ è l'unione dei segmenti da $c$ ai suoi punti. Ciascuno di questi segmenti sta nella palla, poiché il punto $c + t (x - c)$ ha distanza $t \lVert x - c \rVert \le \lVert x - c \rVert$ da $c$. Quindi ogni palla di $\mathbb{R}^n$ è un insieme connesso.

## Chiusure

::: proposition prop:mcon-closure (Insiemi compresi tra un insieme connesso e la sua chiusura)
Sia $A$ un insieme connesso e sia $A \subseteq B \subseteq \overline{A}$. Allora $B$ è un insieme connesso. In particolare, $\overline{A}$ è un insieme connesso.
:::

::: proof
Sia $g \colon B \to \{ 0, 1 \}$ continua. Se $A$ è vuoto, allora anche $B$ lo è. Altrimenti $g$ è costante su $A$, con un valore $v$. Ogni $b \in B$ appartiene a $\overline{A}$, quindi per il @thm:mtop-closure-limits esiste una successione $(a_n)$ in $A$ con $a_n \to b$. Poiché $g$ è continua, $g(b) = \lim g(a_n) = v$. Dunque $g$ è costante su $B$.
:::

::: lean prop:mcon-closure
:::

Un insieme connesso resta connesso se gli aggiungiamo punti di accumulazione. L'intervallo $(0, 1)$ dà così gli intervalli $(0, 1]$, $[0, 1)$ e $[0, 1]$. Un caso meno docile è il grafico $G$ di $\sin(1/x)$ per $0 < x \le 1$. È un insieme connesso per l'@ex:mcon-images, e la sua chiusura lo è altrettanto. La @sec:mcon-paths mostra che in questa chiusura ci sono due punti che nessuna curva continua congiunge.

L'interno di un insieme connesso può spezzarsi. Due dischi chiusi del piano che si toccano in un punto hanno un'unione connessa, ma l'interno dell'unione è formato da due dischi aperti senza punti comuni (@exr:mcon-closure-interior).

::: check chk:mcon-images
1. Dimostra che l'insieme $\{ (x, y) \in \mathbb{R}^2 : y = x^2 \} \cup \{ (x, 0) : x \in \mathbb{R} \}$ non ha separazione.
2. Confronta $(0, 1) \cup (1, 2)$ con $(0, 1) \cup [1, 2)$. Quale dei due è connesso? Usa la @prop:mcon-closure o la @prop:mcon-unions per quello che lo è.
3. Dimostra che un'applicazione continua da uno spazio connesso a $\mathbb{Z}$ è costante.
:::
