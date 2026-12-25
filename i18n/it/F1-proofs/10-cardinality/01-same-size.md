---
title: Stessa grandezza
source: content/F1-proofs/10-cardinality/01-same-size.md
source_hash: "41094eff"
translator: agent
reviewed_by: ""
---

Come si verifica che una sala ha tante sedie quante persone, senza contare? Chiedi a tutti di sedersi. Se ogni persona ha una sedia e nessuna sedia è vuota, i numeri sono uguali. Confronti i due insiemi accoppiando i loro elementi, e non usi mai un numero. L'accoppiamento è una biiezione dall'insieme delle persone all'insieme delle sedie. Questa idea funziona anche per gli insiemi infiniti, dove il conteggio non è possibile.

## Insiemi equinumerosi

::: definition def:equinumerous (Insiemi equinumerosi)
Due insiemi $A$ e $B$ sono **equinumerosi**, oppure hanno la stessa grandezza, se esiste una biiezione $f \colon A \to B$. Scriviamo $A \approx B$.
:::

Per dimostrare che $A \approx B$, trova una funzione $f \colon A \to B$ e dimostra che è iniettiva e suriettiva. Spesso è più facile trovare una funzione $g \colon B \to A$ e verificare che $g \circ f = \operatorname{id}_A$ e $f \circ g = \operatorname{id}_B$; allora $f$ è una biiezione per il @thm:bijective-iff-inverse. Per dimostrare che $A \not\approx B$, devi mostrare che nessuna funzione da $A$ a $B$ è una biiezione. Una funzione che non è una biiezione non dimostra nulla.

::: example ex:card-small-sets (Esempi finiti)
1. $\{a, b, c\} \approx \{1, 2, 3\}$ tramite la biiezione $a \mapsto 1$, $b \mapsto 2$, $c \mapsto 3$. Ci sono $3 \cdot 2 \cdot 1 = 6$ biiezioni tra questi due insiemi, e una basta.
2. $\{1, 2, 3\} \not\approx \{1, 2\}$. Una funzione da $\{1, 2, 3\}$ a $\{1, 2\}$ assegna lo stesso valore a due dei tre elementi, quindi non è iniettiva. La @sec:finite-sets dimostra questo tipo di enunciato in generale.
3. $\varnothing \approx \varnothing$ tramite la funzione vuota, e $\varnothing \not\approx \{1\}$, poiché non esiste alcuna funzione da $\{1\}$ a $\varnothing$.
:::

::: example ex:card-hilbert-hotel (L'albergo in simboli)
Sia $P = \{1, 2, 3, \dots\}$ l'insieme degli interi positivi. La prima mossa nell'albergo di Hilbert è la funzione $s \colon P \to P \setminus \{1\}$, $s(n) = n + 1$. È iniettiva, poiché $n + 1 = n' + 1$ implica $n = n'$. È suriettiva, poiché ogni $m \geq 2$ è $s(m - 1)$ con $m - 1 \in P$. Quindi $P \approx P \setminus \{1\}$. L'insieme $P$ ha la stessa grandezza di una sua parte che manca di un elemento.
:::

::: example ex:card-even-numbers (I numeri pari)
Sia $E = \{0, 2, 4, \dots\}$ l'insieme dei numeri naturali pari. La funzione $d \colon \mathbb{N} \to E$, $d(n) = 2n$, è una biiezione: la sua inversa è $m \mapsto m / 2$, che manda $E$ in $\mathbb{N}$. Quindi $\mathbb{N} \approx E$, benché $E$ escluda ogni numero dispari.
:::

::: example ex:card-integers (Gli interi)
Elenca gli interi nell'ordine $0, 1, -1, 2, -2, 3, -3, \dots$. La posizione di ogni intero nell'elenco dà la funzione $z \colon \mathbb{N} \to \mathbb{Z}$,
$$ z(n) = \begin{cases} n/2 & \text{se } n \text{ è pari}, \\ -(n + 1)/2 & \text{se } n \text{ è dispari}. \end{cases} $$
Quindi $z(0) = 0$, $z(1) = -1$, $z(2) = 1$, $z(3) = -2$, $z(4) = 2$. I numeri pari vanno negli interi $\geq 0$, e i numeri dispari vanno negli interi negativi. Su ciascuna delle due parti, $z$ è una funzione lineare con inversa: $k \mapsto 2k$ per $k \geq 0$ e $k \mapsto -2k - 1$ per $k < 0$. Insieme queste danno l'inversa di $z$, quindi $z$ è una biiezione e $\mathbb{N} \approx \mathbb{Z}$.
:::

In ogni esempio un insieme infinito ha la stessa grandezza di un sottoinsieme proprio di sé stesso. Questo non può accadere per un insieme finito, come dimostra la @sec:finite-sets, ed è la prima sorpresa della materia.

## Intervalli e la retta

Le biiezioni tra insiemi di numeri reali possono cambiare la lunghezza di un intervallo, e possono anche distendere un intervallo limitato su tutta la retta.

::: example ex:card-intervals (Due intervalli)
Siano $a < b$ e $c < d$ numeri reali. La funzione $f(x) = c + \frac{d - c}{b - a}(x - a)$ è la funzione lineare con $f(a) = c$ e $f(b) = d$. È crescente, manda $(a, b)$ su $(c, d)$, e la sua inversa è $y \mapsto a + \frac{b - a}{d - c}(y - c)$. Quindi due intervalli aperti qualsiasi sono equinumerosi. Per esempio, $(0, 1) \approx (-1, 1)$ tramite $x \mapsto 2x - 1$, e $(0, 1) \approx (0, 100)$ tramite $x \mapsto 100x$.
:::

::: example ex:card-interval-line (Un intervallo e la retta)
La funzione $k \colon \mathbb{R} \to (-1, 1)$, $k(t) = \frac{t}{1 + \lvert t \rvert}$, è una biiezione. Intanto, $\lvert k(t) \rvert = \frac{\lvert t \rvert}{1 + \lvert t \rvert} < 1$, quindi $k(t)$ appartiene a $(-1, 1)$. Poi, sia $h \colon (-1, 1) \to \mathbb{R}$, $h(s) = \frac{s}{1 - \lvert s \rvert}$, che è definita poiché $\lvert s \rvert < 1$. Poiché $1 - \lvert k(t) \rvert = \frac{1}{1 + \lvert t \rvert}$, si ottiene
$$ h(k(t)) = \frac{t}{1 + \lvert t \rvert} \cdot (1 + \lvert t \rvert) = t . $$
 Allo stesso modo $1 + \lvert h(s) \rvert = \frac{1}{1 - \lvert s \rvert}$, quindi $k(h(s)) = s$. Quindi $h$ è l'inversa di $k$, e $\mathbb{R} \approx (-1, 1)$. Con l'@ex:card-intervals, la retta $\mathbb{R}$ ha la stessa grandezza di ogni intervallo aperto.
:::

La @fig:interval-to-line mostra un'altra biiezione da $(-1, 1)$ su $\mathbb{R}$. Piega l'intervallo in una semicirconferenza e proiettala sulla retta dal suo centro. I punti vicini agli estremi dell'intervallo vanno molto lontano lungo la retta.

::: figure fig:interval-to-line {fig=f1-interval-to-line width=0.8}
Una biiezione da $(-1, 1)$ su $\mathbb{R}$ per proiezione. Il punto $s$ dell'intervallo si proietta sul punto $P$ della semicirconferenza inferiore con centro $C = (0, 1)$ e raggio 1. La semiretta da $C$ per $P$ incontra la retta in $s / \sqrt{1 - s^2}$. Ogni punto della retta è raggiunto esattamente una volta.
:::

## Stessa grandezza è una relazione di equivalenza

::: proposition prop:card-equinumerous-equivalence (L'equinumerosità è una relazione di equivalenza)
Per tutti gli insiemi $A$, $B$ e $C$:

1. $A \approx A$;
2. se $A \approx B$, allora $B \approx A$;
3. se $A \approx B$ e $B \approx C$, allora $A \approx C$.
:::

::: proof
1. La funzione identità $\operatorname{id}_A$ è una biiezione da $A$ a $A$.
2. Sia $f \colon A \to B$ una biiezione. Per il @thm:bijective-iff-inverse essa ha un'inversa $f^{-1} \colon B \to A$, e $f^{-1}$ è una biiezione, poiché $f$ è la sua inversa.
3. Sia $f \colon A \to B$ e $g \colon B \to C$ biiezioni. Allora $g \circ f \colon A \to C$ è una biiezione per il @cor:fun-comp-bijective.
:::

::: lean prop:card-equinumerous-equivalence
:::

La proposizione afferma che $\approx$ ha le tre proprietà di una relazione di equivalenza (@def:equivalence-relation). C'è una differenza: $\approx$ non è una relazione su un insieme dato, poiché non esiste un insieme di tutti gli insiemi (@thm:russell). In pratica la proposizione ti permette di costruire biiezioni a passi. Nell'@ex:card-intervals e nell'@ex:card-interval-line abbiamo trovato $(0, 1) \approx (-1, 1)$ e $(-1, 1) \approx \mathbb{R}$, quindi $(0, 1) \approx \mathbb{R}$, tramite la composizione $t \mapsto h(2t - 1)$.

::: pitfall pit:card-one-map
Per dimostrare $A \not\approx B$, non basta trovare una funzione da $A$ a $B$ che non sia una biiezione. La funzione $n \mapsto n + 1$ da $\mathbb{N}$ a $\mathbb{N}$ è iniettiva e non suriettiva, ma $\mathbb{N} \approx \mathbb{N}$ tramite l'identità. Devi dimostrare che nessuna biiezione esiste, e la dimostrazione richiede un ragionamento su tutte le funzioni, come nel @thm:no-injection-succ e nel @thm:cantor-diagonal.
:::

::: pitfall pit:card-proper-subset
Per gli insiemi finiti, un sottoinsieme proprio ha meno elementi. Per gli insiemi infiniti questa regola non vale: $E \subsetneq \mathbb{N}$ ma $E \approx \mathbb{N}$ nell'@ex:card-even-numbers. Una dimostrazione su insiemi infiniti non deve usare «la parte è più piccola del tutto».
:::

::: check chk:card-same-size
1. Dai una biiezione da $\{1, 2, 3, \dots\}$ a $\mathbb{N}$.
2. Dai una biiezione da $(0, 1)$ a $(3, 7)$, e la sua inversa.
3. Calcola $k(3)$ e $h(-\frac12)$ per le funzioni dell'@ex:card-interval-line.
:::
