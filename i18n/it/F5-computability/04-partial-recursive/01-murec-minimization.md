---
title: "Ricerca illimitata"
source: content/F5-computability/04-partial-recursive/01-murec-minimization.md
source_hash: "52b8c3a0"
translator: agent
reviewed_by: ""
---

La minimizzazione limitata del Capitolo 3 cerca il minimo $y \le z$ con una data proprietà e restituisce $z + 1$ quando non ce n'è nessuno. Si ferma sempre. Molte ricerche in matematica non hanno un limite noto in partenza: il minimo $y$ tale che $y^2 > x$ ha il limite $x + 1$, ma il minimo controesempio a una congettura non ne ha nessuno. Eliminando il limite, la ricerca può durare per sempre.

::: definition def:murec-minimization (Minimizzazione)
Sia $f \colon \mathbb{N}^{k + 1} \rightharpoonup \mathbb{N}$ una funzione parziale. La **minimizzazione** di $f$ è la funzione parziale $\mathbb{N}^k \rightharpoonup \mathbb{N}$
$$ x \mapsto \mu y \, [\, f(x, y) = 0 \,], $$ {#eq:murec-mu}
il cui valore in $x = (x_1, \dots, x_k)$ è il numero $y$ tale che $f(x, y) = 0$ e $f(x, z)$ è definita e non nulla per ogni $z < y$. Se non esiste un tale $y$, il valore è indefinito. Per una relazione $P \subseteq \mathbb{N}^{k + 1}$ scriviamo $\mu y \, [\, P(x, y) \,]$ per $\mu y \, [\, \overline{\operatorname{sg}}(\chi_P(x, y)) = 0 \,]$, il minimo $y$ tale che $P(x, y)$.
:::

::: lean def:murec-minimization
:::

L'operatore $\mu$ è detto anche operatore μ, o ricerca illimitata. Il valore si trova con l'algoritmo ovvio: calcolare $f(x, 0)$, $f(x, 1)$, $f(x, 2)$ e così via, e fermarsi al primo valore $0$. La definizione dice esattamente ciò che questo algoritmo restituisce. Il valore è indefinito in due casi, illustrati nella @fig:murec-search:

1. ogni $f(x, y)$ è definito e nessuno è $0$, quindi la ricerca non si ferma mai;
2. qualche $f(x, z)$ è indefinito prima che si raggiunga il primo $0$, quindi il calcolo di $f(x, z)$ non termina mai e la ricerca non supera $z$.

Il secondo caso non è una formalità tecnica. Un algoritmo non può saltare $f(x, z)$, perché non può sapere che il calcolo di $f(x, z)$ non terminerà mai. Un $\mu$ che ignorasse i valori indefiniti deciderebbe se un programma si ferma. Sia $g(e, 0)$ uguale a $0$ quando il programma $P_e$ si ferma sull'ingresso $e$ e non sia definito altrimenti. Un programma calcola questa funzione eseguendo $P_e$ su $e$ e poi scrivendo $0$. Sia $g(e, 1) = 0$. (Il Capitolo 6 costruisce il programma universale che esegue $P_e$.) Una ricerca che saltasse i valori indefiniti restituirebbe $0$ quando $P_e$ si ferma su $e$ e $1$ quando non lo fa. Il Capitolo 6 dimostra che nessun programma può farlo.

::: figure fig:murec-search {fig=f5-murec-search width=1.0}
Due ricerche. In alto, $\mu y \, [\, (x + 1) \mathbin{\dot -} (y + 1)^2 = 0 \,]$ con $x = 10$: i valori $10$, $7$, $2$, $0$ per $y = 0, 1, 2, 3$, quindi la ricerca si ferma a $3$, la radice quadrata intera di $10$. In basso, una funzione che vale $2$ in $y = 0$, è indefinita in $y = 1$ e vale $0$ in $y = 2$: la ricerca attende per sempre in $y = 1$ e la minimizzazione è indefinita, benché $f(x, 2) = 0$.
:::

Alcuni esempi mostrano l'ampiezza dell'operatore.

- La radice quadrata intera $\lfloor \sqrt{x} \rfloor$ è $\mu y \, [\, (y + 1)^2 > x \,]$, la ricerca in alto della @fig:murec-search. È totale ed è pure ricorsiva primitiva, poiché la ricerca si ferma a $y \le x$ (@exr:murec-isqrt).
- $\mu y \, [\, x + y = 3 \,]$ vale $3 - x$ per $x \le 3$ ed è indefinito per $x > 3$.
- $\mu y \, [\, x + 1 = 0 \,]$ è indefinito per ogni $x$: è la funzione vuota, con dominio vuoto.
- $\mu y \, [\, 2y = x \,]$ vale $x / 2$ per $x$ pari ed è indefinito per $x$ dispari. Inverte l'applicazione $y \mapsto 2y$, e la @prop:murec-inverse fa lo stesso per ogni funzione strettamente crescente.

Quando la proprietà $P$ è decidibile ed esiste un $y$ tale che $P(x, y)$ per ogni $x$, la ricerca si ferma sempre e $x \mapsto \mu y \, [\, P(x, y) \,]$ è totale. La ricerca non ha bisogno di un limite scritto in partenza, solo di una dimostrazione che termina. La funzione di Ackermann-Péter del Capitolo 3 è di questo tipo: il suo grafo è un predicato ricorsivo primitivo (@exr:prec-ackermann-graph), quindi $A(m, n) = \mu v \, [\, G(m, n, v) \,]$ per il predicato ricorsivo primitivo $G(m, n, v)$: «$A(m, n) = v$». La ricerca si ferma perché $A$ è totale. Nessuna funzione ricorsiva primitiva limita questa ricerca, per il @thm:prec-ackermann-not-pr.

::: check chk:murec-minimization
1. Calcola $\mu y \, [\, y^2 \ge x \,]$ per $x = 0, 1, 5, 9$.
2. Sia $f(x, y) = 1$ per $y < x$ e $f(x, y)$ indefinita per $y \ge x$. Dove è definita $\mu y \, [\, f(x, y) = 0 \,]$?
3. Perché la radice quadrata intera non richiede una ricerca illimitata?
:::
