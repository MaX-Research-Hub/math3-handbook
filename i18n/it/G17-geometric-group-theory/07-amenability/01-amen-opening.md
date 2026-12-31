---
title: Bordo contro volume
source: content/G17-geometric-group-theory/07-amenability/01-amen-opening.md
source_hash: "6366f445"
translator: agent
reviewed_by: ""
---

Sia $G$ un gruppo con un insieme finito di generatori $S$. Usiamo il grafo di Cayley semplice della @sec:wmet-graph: due vertici diversi $x$ e $y$ sono uniti da un lato se $y = xs$ oppure $x = ys$ per qualche $s \in S$. Per un insieme finito $F$ di vertici, sia $\partial F$ l'insieme dei lati con un estremo in $F$ e l'altro fuori. Diciamo che questi lati *escono* da $F$, e confrontiamo il loro numero con il numero $|F|$ di vertici.

::: example ex:amen-square (Un quadrato nella griglia del piano)
Sia $F$ il quadrato dei punti $(p, q) \in \mathbb{Z}^2$ con $0 \leq p, q < n$. Ha $n^2$ punti. Un lato che esce da $F$ attraversa uno dei quattro lati del quadrato, e ognuno di questi è attraversato da $n$ lati del grafo. Quindi $|\partial F| = 4n$, e $|\partial F| / |F| = \frac4n$ è piccolo quanto si vuole.
:::

Nell'albero di $F_2$ possiamo contare per tutti gli insiemi finiti in una volta.

::: proposition prop:amen-tree-boundary (Bordi nell'albero)
Sia $F$ un insieme finito non vuoto di vertici nel grafo di Cayley di $F_2$ rispetto alla base $a, b$. Supponi che $F$ sia formato da $c$ parti connesse. Allora
$$ |\partial F| = 2|F| + 2c . $$
In particolare, un insieme connesso di $n$ vertici ha esattamente $2n + 2$ lati uscenti, qualunque sia la sua forma.
:::

::: proof
Sia $e$ il numero dei lati con tutti e due gli estremi in $F$. L'insieme $F$ con questi lati è un grafo privo di cammini chiusi, quindi è unione di $c$ alberi. In un albero finito c'è un lato in meno dei vertici. Quindi $e = |F| - c$. Ogni vertice ha quattro lati. Se contiamo i lati in tutti i vertici di $F$, un lato interno a $F$ è contato due volte e un lato di $\partial F$ una volta sola. Quindi $4|F| = 2e + |\partial F|$, e $|\partial F| = 4|F| - 2(|F| - c) = 2|F| + 2c$.
:::

Quindi in $\mathbb{Z}^2$ un insieme può avere molti punti e pochi lati verso l'esterno. Nell'albero per ogni punto escono più di due lati, e nessuna scelta dell'insieme cambia questo fatto.

Che cosa significa questa differenza? Supponi che ogni elemento di un gruppo abbia una moneta. Ognuno dà la sua moneta a un elemento che dista al più $k$ passi. In $F_2$ ogni parola ridotta $y \neq 1$ può dare la sua moneta alla parola senza l'ultima lettera. Dopo ogni vertice ha almeno tre monete. In $\mathbb{Z}^2$ questo non può accadere, per nessuna regola e per nessun $k$: un quadrato grande riceve monete solo da un quadrato leggermente più grande, e questo ne ha troppo poche. Il bordo decide se un gruppo può arricchirsi spostando monete.

Banach e Tarski costruirono due palle da una sola con un gruppo libero di rotazioni (@thm:riem-banach-tarski). Quali gruppi rendono possibile una cosa così e quali la vietano? Vedremo che le monete, i paradossi, le misure invarianti e i bordi tracciano tutti la stessa linea tra due classi di gruppi. Alla fine la linea si può leggere da un solo numero, la norma di un operatore.

::: check chk:amen-opening
1. Un insieme $F$ di cinque vertici nell'albero di $F_2$ ha $16$ lati uscenti. Quante parti connesse ha $F$?
2. Quanti lati escono dall'insieme $\{ 0, 1, \dots, n - 1 \}$ in $\mathbb{Z}$ con i generatori $1$ e $-1$? Quanti ne escono con i generatori $\pm 1$ e $\pm 2$, per $n \geq 2$?
3. In $\mathbb{Z}^2$ ogni punto dà la sua moneta a un punto che dista al più $k$. Dimostra che qualche punto riceve al più una moneta.
:::
