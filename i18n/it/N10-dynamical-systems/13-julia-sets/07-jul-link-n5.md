---
title: Famiglie normali e l'insieme di Fatou
source: content/N10-dynamical-systems/13-julia-sets/07-jul-link-n5.md
source_hash: "0caa0376"
translator: agent
reviewed_by: ""
---

## Famiglie normali e l'insieme di Fatou {#sec:jul-normal link=N5}

Questa sezione usa l'analisi complessa di N5 per dimostrare quello che le sezioni precedenti hanno solo enunciato: il teorema di Fatou sui cicli attrattivi (@rem:jul-one-cycle) e la densità delle orbite all'indietro. Lo strumento è la famiglia normale di N5, Capitolo 10. Lì una famiglia di funzioni olomorfe su un aperto $U$ si dice normale se ogni sua successione ha una sottosuccessione che converge in modo uniforme sui sottoinsiemi compatti di $U$. Per le iterate ammettiamo anche la convergenza a $\infty$: una successione $g_k$ converge a $\infty$ in modo localmente uniforme se $\min_B |g_k| \to \infty$ per ogni compatto $B \subseteq U$. In questo senso esteso, l'**insieme di Fatou** $F_c$ di $f_c$ è l'insieme dei punti $z$ che hanno un intorno aperto su cui le iterate $f^n$, $n \ge 1$, formano una famiglia normale.

::: proposition prop:jul-fatou (Insieme di Fatou e insieme di Julia)
$F_c = \mathbb{C} \setminus J_c$.
:::

::: proof
Sia $z \in A(\infty)$ e sia $B$ un disco chiuso di centro $z$ contenuto nell'aperto $A(\infty)$. Ogni punto di $B$ ha un intorno aperto che esce da $D_R$ dopo un numero fisso di passi. Un numero finito di questi intorni copre $B$, quindi qualche $f^N$ manda $B$ fuori da $D_R$ e per il @thm:jul-escape $f^n \to \infty$ in modo uniforme su $B$. Sia $z \in \operatorname{int} K_c$, con un disco aperto $U \subseteq K_c$ che lo contiene. Allora $|f^n| \le R$ su $U$ per ogni $n$, e il teorema di Montel di N5, Capitolo 10, rende la famiglia normale. Infine sia $z \in J_c$ e $U$ un disco aperto centrato in $z$. Una sottosuccessione $f^{n_k}$ non può tendere a $\infty$ su $U$, poiché $|f^{n_k}(z)| \le R$. Non può nemmeno tendere a una funzione finita, poiché $U$ contiene un punto di $A(\infty)$, dove $f^{n_k} \to \infty$. Quindi $z \notin F_c$.
:::

La proposizione trasforma un enunciato sulle orbite in uno sulle famiglie di applicazioni. Sull'insieme di Fatou le orbite vicine restano vicine in modo uniforme, se contiamo tra i limiti anche $\infty$. Su $J_c$ nessuna sottosuccessione di iterate converge, per piccolo che sia il disco. Questa è la forma complessa della dipendenza sensibile, ed è così che Fatou e Julia definirono per la prima volta i due insiemi. In N41 la definizione con famiglie normali è quella che si prolunga alle applicazioni razionali, per le quali in generale non c'è un bacino che abbia il ruolo di $A(\infty)$.

## Orbite inverse e punti isolati

Il teorema più forte di Montel dice che una famiglia di funzioni olomorfe su $U$ che evitano tutte gli stessi due valori di $\mathbb{C}$ è normale in senso esteso [@milnor2006]. N5 dimostra solo il caso limitato, quindi lo prendiamo da Milnor. Sia $U$ aperto con $U \cap J_c$ non vuoto. Per la @prop:jul-fatou le iterate non sono normali su $U$, quindi l'unione degli insiemi $f^n(U)$, $n \ge 1$, evita al più un punto $a$. Se evita $a$, evita anche ogni controimmagine di $a$, quindi $f^{-1}(a) = \{a\}$ e allora $a = c = 0$. Ma $0 \notin J_0$. Quindi ogni $w \in J_c$ è della forma $f^n(u)$ per qualche $u \in U$ e $n \ge 1$, e $u \in J_c$ per il @thm:jul-invariant. L'orbita all'indietro di $w$ incontra ogni aperto che incontra $J_c$: è il fatto 2 della @sec:jul-properties.

Per il fatto 1, sia $z_0 \in J_c$ e sia $U$ un disco aperto che contiene $z_0$. Scegli $w \in J_c$ con $f^n(z_0) \ne w$ per ogni $n \ge 1$. Se $z_0$ non è periodico, prendi $w = z_0$. Se $z_0$ è periodico, allora $z_0 \ne c$, perché altrimenti $0$ apparterrebbe al suo ciclo, che sarebbe allora superattrattivo e starebbe fuori da $J_c$. Quindi $z_0$ ha due controimmagini, una sul suo ciclo, e prendiamo come $w$ l'altra. La sua orbita entra nel ciclo, quindi $w$ non è periodico, e nessun $f^n(z_0)$ è uguale a $w$. Per il paragrafo precedente $w = f^n(u)$ con $u \in U \cap J_c$ e $n \ge 1$, e $u \ne z_0$ per la scelta di $w$. Quindi $z_0$ non è isolato in $J_c$.

## Un ciclo attrattivo

::: proposition prop:jul-one-cycle (Fatou)
Se $f_c$ ha un ciclo attrattivo, l'orbita di $0$ tende a questo ciclo.
:::

::: proof
Trattiamo un punto fisso attrattivo $z^*$ con moltiplicatore $\lambda$. Se $\lambda = 0$, allora $z^* = 0$. Sia $0 < |\lambda| < 1$ e sia $A$ la componente del bacino di attrazione che contiene $z^*$, il bacino immediato. Allora $f(A) \subseteq A$, poiché $f(A)$ è connesso, contiene $z^*$ e sta nel bacino. Se $\gamma$ è una curva chiusa in $A$, allora $f^n \to z^*$ in modo uniforme su $\gamma$, e il principio del massimo modulo (N5, Capitolo 4) per $f^n - z^*$ dà lo stesso risultato sulla regione delimitata da $\gamma$. Quindi $A$ non ha buchi. Supponi che l'orbita di $0$ non tenda a $z^*$. Allora $c \notin A$, quindi $z \mapsto z - c$ non ha zeri su $A$ e ha una radice quadrata olomorfa su $A$ (N5, Capitolo 3). Con il segno opportuno questo dà $\varphi$ su $A$ con $\varphi(z)^2 + c = z$ e $\varphi(z^*) = z^*$. Come sopra, $\varphi(A) \subseteq A$. Allora $\varphi^n$ manda un disco di raggio $r$ e centro $z^*$ dentro $D_R$, mentre $(\varphi^n)'(z^*) = \lambda^{-n}$. Le stime di Cauchy (N5, Capitolo 4) danno $|\lambda|^{-n} \le R/r$ per ogni $n$, e questo è falso.
:::

Per un ciclo di periodo $p$ la stessa dimostrazione vale con $f^p$ al posto di $f$. I suoi valori critici sono $c, f(c), \ldots, f^{p-1}(c)$. Se nessuno di questi appartiene al bacino immediato di un punto del ciclo, il teorema di monodromia (N5, Capitolo 12) dà un ramo inverso di $f^p$ su quel bacino. Quindi l'orbita di $0$ tende a ogni ciclo attrattivo, e ce n'è al più uno.

## Il metodo di Newton e le applicazioni razionali

L'iterazione nel piano complesso cominciò con il metodo di Newton $N(z) = z - p(z)/p'(z)$ per un polinomio $p$, che è un'applicazione razionale. Per $z^2 - 1$ l'applicazione di Newton è $N(z) = (z^2 + 1)/(2z)$, e la trasformazione di Möbius $w = (z - 1)/(z + 1)$ dà
$$ \frac{N(z) - 1}{N(z) + 1} = \frac{(z - 1)^2}{(z + 1)^2} = w^2 . $$
Quindi $N$ è coniugata all'elevamento al quadrato, e l'$n$-esimo passo di Newton da $z_0$ ha $w_n = w_0^{2^n}$. Vicino alla radice $1$ la quantità $w$ è circa la metà dell'errore $z - 1$, quindi a ogni passo il nuovo errore è circa la metà del quadrato del precedente. È la convergenza quadratica del metodo di Newton, vista qui in tutto il piano. Il bacino della radice $1$ è $|w| < 1$, il semipiano $\operatorname{Re} z > 0$, e l'insieme di Julia è l'asse immaginario, l'immagine della circonferenza $J_0$. Per $z^3 - 1$ l'applicazione è
$$ N(z) = z - \frac{z^3 - 1}{3z^2} = \frac{2z^3 + 1}{3z^2} , $$
e ogni radice cubica di $1$ è un punto fisso superattrattivo di $N$. Cayley si chiese nel 1879 quale radice trova il metodo da un dato punto di partenza [@cayley1879]. Per il polinomio di secondo grado il bacino di ogni radice è il semipiano dalla sua parte, come sopra. Per quello di terzo grado la risposta è nella @fig:jul-newton: tre bacini il cui bordo comune è l'insieme di Julia di $N$. Ogni punto del bordo di un bacino sta anche sul bordo degli altri due, poiché per un'applicazione razionale l'insieme di Julia è il bordo del bacino di ogni ciclo attrattivo [@milnor2006]. Su una griglia di $400 \times 400$ punti di $[-2, 2]^2$ il pacchetto Go trova $56504$ punti nel bacino di $1$ e $51748$ in ognuno degli altri due. La teoria di Fatou e Julia copre le applicazioni razionali sulla sfera di Riemann [@julia1918; @fatou1919], e N41 la tratta.

::: figure fig:jul-newton {fig=n10-jul-newton panels=1 width=0.8}
Metodo di Newton per $z^3 = 1$: ogni bacino è l'interno della curva $|N^{12}(z) - w| = 0.3$ per la sua radice $w$, chiaro per $1$, medio per $e^{2\pi i/3}$ e scuro per $e^{4\pi i/3}$. Le strisce bianche vicino al bordo comune sono i punti che dopo $12$ passi sono ancora lontani da una radice.
:::
