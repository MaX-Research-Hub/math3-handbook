---
title: I numeri reali non sono numerabili
source: content/N1-calculus/01-real-numbers/07-reals-uncountable.md
source_hash: "e49ae178"
translator: agent
reviewed_by: ""
---

F1, Capitolo 10 chiama numerabile un insieme quando è finito o quando i suoi elementi possono essere elencati come una successione $x_1, x_2, x_3, \dots$ in cui ogni elemento compare. I numeri naturali, i numeri interi e i numeri razionali sono numerabili; F1 elenca i razionali seguendo un percorso a zigzag attraverso una griglia di frazioni. I numeri reali non sono numerabili. Georg Cantor lo dimostrò nel 1874 con intervalli incapsulati [@cantor1874], diciassette anni prima del suo più noto argomento diagonale del 1891. Seguiamo l'idea della sua prima dimostrazione.

::: theorem thm:reals-uncountable (I reali non sono numerabili)
Per ogni successione $x_1, x_2, x_3, \dots$ di numeri reali esiste un numero reale in $[0, 1]$ che non è un termine della successione. Quindi $[0, 1]$ e $\mathbb{R}$ non sono numerabili.
:::

::: proof
Costruiamo intervalli chiusi incapsulati $I_0 \supseteq I_1 \supseteq I_2 \supseteq \dots$ tali che $I_n$ abbia lunghezza $3^{-n}$ e $x_n \notin I_n$. Sia $I_0 = [0, 1]$. Supponiamo che $I_{n-1} = [a, b]$ sia già costruito. Lo tagliamo in tre terzi chiusi,
$$ [a, a + h], \quad [a + h, a + 2h], \quad [a + 2h, b], \qquad h = (b - a)/3 . $$
Due dei terzi si incontrano solo in un punto, e il primo e l'ultimo non si incontrano, quindi il punto $x_n$ appartiene ad al massimo due dei terzi. Sia $I_n$ il terzo più a sinistra che non contiene $x_n$.

Gli intervalli $I_n$ sono incapsulati, chiusi e limitati, e $3^{-n} < 1/n$ per $n \ge 1$, quindi per il @cor:reals-one-over-n le loro lunghezze diventano minori di ogni $\varepsilon > 0$. Per la @prop:reals-nested-intervals essi hanno esattamente un punto comune $y$, e $y \in [0, 1]$. Per ogni $n$, $y \in I_n$ e $x_n \notin I_n$, quindi $y \neq x_n$. Quindi $y$ non è un termine della successione.

Nessuna successione elenca tutti gli elementi di $[0, 1]$, e $[0, 1]$ è infinito, quindi $[0, 1]$ non è numerabile. Un sottoinsieme di un insieme numerabile è numerabile (F1, Capitolo 10), quindi anche $\mathbb{R}$ non è numerabile.
:::

::: lean thm:reals-uncountable
:::

::: example ex:reals-uncountable-run (La dimostrazione su una lista)
Supponi che la lista cominci con $0.2$, $0.5$, $0.35$, $0.39$. Allora $x_1 = 0.2$ appartiene a $[0, \tfrac13]$, quindi $I_1 = [\tfrac13, \tfrac23]$. Poi $x_2 = 0.5$ appartiene al terzo centrale $[\tfrac49, \tfrac59]$ di $I_1$, quindi $I_2 = [\tfrac13, \tfrac49]$, il terzo più a sinistra. Poi $x_3 = 0.35$ appartiene al primo terzo $[\tfrac{9}{27}, \tfrac{10}{27}]$ di $I_2$, quindi $I_3 = [\tfrac{10}{27}, \tfrac{11}{27}] \approx [0.3704, 0.4074]$. Infine, $x_4 = 0.39$ appartiene al secondo terzo di $I_3$, quindi $I_4 = [\tfrac{30}{81}, \tfrac{31}{81}] \approx [0.3704, 0.3827]$. Il numero $y$ che la lista completa produce appartiene a $I_4$, quindi differisce da tutti e quattro i termini. La @fig:reals-uncountable-thirds disegna i quattro passi.
:::

::: figure fig:reals-uncountable-thirds {fig=n1-uncountable-thirds width=1}
L'argomento di Cantor sulla lista $x_1 = 0.2$, $x_2 = 0.5$, $x_3 = 0.35$, $x_4 = 0.39$. Ogni riga mostra un intervallo, ingrandito e tagliato in terzi. Il terzo conservato, in colore, è il terzo più a sinistra che non contiene il punto della lista (punto pieno), e la riga successiva lo ingrandisce. I terzi conservati convergono verso un numero che differisce da ogni $x_n$.
:::

La dimostrazione usa la completezza tramite la @prop:reals-nested-intervals, e ne ha bisogno: se si esegue la stessa costruzione in $\mathbb{Q}$ con una lista di tutti i razionali, si ottengono intervalli incapsulati senza nessun punto comune razionale. Non è una contraddizione. Mostra solo, ancora una volta, che intervalli incapsulati in $\mathbb{Q}$ possono avere intersezione vuota.

F1, Capitolo 10 dimostra con l'argomento diagonale che l'insieme delle successioni di 0 e 1 non è numerabile. La stessa idea funziona per gli sviluppi decimali. Da una lista di numeri in $[0, 1]$, costruisci un numero la cui $n$-esima cifra decimale è diversa dall'$n$-esima cifra decimale di $x_n$. Evita le cifre 0 e 9, così che il problema di $0.999\dots = 1$ della @sec:nested-intervals non sorga. L'@exr:reals-diagonal chiede i dettagli.

Poiché $\mathbb{Q}$ è numerabile e $\mathbb{R}$ non lo è, i numeri irrazionali non sono numerabili. Se si potessero elencare in una successione, potremmo fonderla con una lista di $\mathbb{Q}$, prendendo i termini delle due liste a turno. Questo elencherebbe tutti gli elementi di $\mathbb{R}$. Quindi, dal punto di vista del contare, quasi ogni numero reale è irrazionale, anche se ogni intervallo contiene razionali.

::: check chk:reals-uncountable
1. Continua l'@ex:reals-uncountable-run con $x_5 = 0.38$. Quale terzo di $I_4$ è $I_5$?
2. Perché il punto $x_n$ può appartenere a due dei terzi, ma non a tutti e tre?
3. L'insieme di tutte le radici reali delle equazioni $x^2 = q$ con $q \in \mathbb{Q}$, $q \ge 0$, è numerabile?
:::
