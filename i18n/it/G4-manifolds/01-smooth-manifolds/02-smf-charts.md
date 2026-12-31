---
title: Varietà topologiche e carte
source: content/G4-manifolds/01-smooth-manifolds/02-smf-charts.md
source_hash: "abece133"
translator: agent
reviewed_by: ""
---

G1 ha definito una [[topological-manifold|varietà topologica]] di dimensione $n$ (@def:ury-manifold). È uno spazio $M$ con tre proprietà:

1. $M$ è [[hausdorff-space|Hausdorff]]: due punti distinti hanno intorni aperti disgiunti;
2. $M$ è [[second-countable|a base numerabile]]: la sua topologia ha una base numerabile;
3. $M$ è localmente euclidea di dimensione $n$: ogni punto $p$ ha un intorno aperto $U$ con un omeomorfismo $\varphi \colon U \to \varphi(U)$ su un insieme aperto di $\mathbb{R}^n$.

La coppia $(U, \varphi)$ nella condizione 3 è una carta, e $U$ è il suo dominio. Scrivi $\varphi = (x^1, \dots, x^n)$ per le coordinate di una carta, con gli indici in alto. Chiamiamo le funzioni $x^i \colon U \to \mathbb{R}$ le funzioni coordinate. Una carta con $p \in U$ è una carta in $p$, ed è centrata in $p$ quando $\varphi(p) = 0$. Una carta in $p$ dà una carta centrata in $p$ dopo una traslazione di $\mathbb{R}^n$.

## Le carte stereografiche della sfera

Siano $N = (0, 0, 1)$ e $S = (0, 0, -1)$ i poli di $S^2$. La proiezione stereografica da $N$ manda un punto $p \ne N$ della sfera nel punto in cui la retta da $N$ per $p$ incontra il piano $z = 0$ (@fig:smf-stereographic). I punti di questa retta sono $N + s(p - N)$, e la terza coordinata $1 + s(z - 1)$ è $0$ per $s = 1/(1 - z)$. Quindi
$$ \varphi_N(x, y, z) = \frac{(x, y)}{1 - z} , \qquad \varphi_S(x, y, z) = \frac{(x, y)}{1 + z} , $$ {#eq:smf-stereographic}
dove $\varphi_S$ è la proiezione da $S$, definita nello stesso modo su $S^2 \setminus \{ S \}$.

::: figure fig:smf-stereographic {fig=g4-smf-stereographic width=1.0}
(a) Le proiezioni stereografiche di un punto $p$ della sfera dal polo nord $N$ e dal polo sud $S$ sul piano dell'equatore. (b) La sezione per il piano passante per $N$, $S$ e $p$: le due immagini stanno su un raggio da $0$, alle distanze $r$ e $1/r$.
:::

::: example ex:smf-stereographic (L'inversa della carta stereografica)
Verifichiamo che $\varphi_N$ è un omeomorfismo da $U_N = S^2 \setminus \{ N \}$ su $\mathbb{R}^2$, con inversa
$$ \varphi_N^{-1}(\mathbf{u}) = \frac{\big( 2u^1, \ 2u^2, \ \lVert \mathbf{u} \rVert^2 - 1 \big)}{\lVert \mathbf{u} \rVert^2 + 1} . $$ {#eq:smf-stereo-inverse}
Chiamiamo il secondo membro $\sigma(\mathbf{u})$ e scriviamo $s = \lVert \mathbf{u} \rVert^2$. Il punto $\sigma(\mathbf{u})$ sta sulla sfera, poiché $4s + (s - 1)^2 = (s + 1)^2$, e la sua terza coordinata $(s - 1)/(s + 1)$ è minore di $1$. Le sue prime due coordinate sono $2\mathbf{u}/(s + 1)$, e $1 - (s - 1)/(s + 1) = 2/(s + 1)$, quindi $\varphi_N(\sigma(\mathbf{u})) = \mathbf{u}$.

Nell'altro ordine, sia $p = (x, y, z) \in U_N$ e $\mathbf{u} = \varphi_N(p)$. Allora $s = (x^2 + y^2)/(1 - z)^2 = (1 - z^2)/(1 - z)^2 = (1 + z)/(1 - z)$. Quindi $s + 1 = 2/(1 - z)$ e $s - 1 = 2z/(1 - z)$, e $\sigma(\mathbf{u}) = (x, y, z)$. Tutte e due le applicazioni sono continue, come quozienti di polinomi con denominatori diversi da $0$. Quindi $\varphi_N$ è un omeomorfismo. Lo stesso calcolo con $z$ sostituito da $-z$ funziona per $\varphi_S$. G1 ha trattato il caso della circonferenza nella @prop:tmap-stereographic.
:::

Le due carte $(U_N, \varphi_N)$ e $(U_S, \varphi_S)$ coprono $S^2$. Quindi $S^2$ è localmente euclidea di dimensione $2$. È di Hausdorff e a base numerabile come sottospazio di $\mathbb{R}^3$. Quindi $S^2$ è una varietà topologica di dimensione $2$. Allo stesso modo le proiezioni stereografiche di $S^n \subseteq \mathbb{R}^{n+1}$ dai due poli $(0, \dots, 0, \pm 1)$ sono carte su $\mathbb{R}^n$, date dalle stesse formule con $(x^1, \dots, x^n)$ al posto di $(x, y)$.

## Perché di Hausdorff

Ogni sottospazio di $\mathbb{R}^N$ è di Hausdorff. Gli spazi costruiti per incollamento possono non esserlo. G1 ha costruito la retta con due origini $L$ incollando due copie di $\mathbb{R}$ in ogni punto $x \ne 0$ (@prop:spq-two-origins). Scrivi $0_1$ e $0_2$ per le due origini. Gli insiemi $U_1 = L \setminus \{ 0_2 \}$ e $U_2 = L \setminus \{ 0_1 \}$ sono aperti, e ognuno è una copia di $\mathbb{R}$. Quindi $L$ è localmente euclidea di dimensione $1$, ed è a base numerabile. Ma ogni intorno di $0_1$ incontra ogni intorno di $0_2$, e la successione $1/n$ converge a tutte e due le origini (@fig:smf-two-origins).

::: figure fig:smf-two-origins {fig=g4-smf-two-origins width=0.85}
La retta con due origini. I punti $1, \frac12, \frac13, \dots$ convergono a $0_1$ e a $0_2$. Le carte $U_1$ e $U_2$ contengono ognuna un'origine, e insieme coprono la retta.
:::

Se il limite non è unico, gran parte dell'analisi non funziona più. Una funzione su $L$ che vale $0$ in $0_1$, $1$ in $0_2$ ed è continua altrove è discontinua in almeno una delle due origini. I capitoli successivi costruiscono oggetti globali, come una metrica o un integrale, incollando pezzi locali. Queste costruzioni richiedono che i limiti siano unici e che gli insiemi compatti siano chiusi. La condizione 1 garantisce tutte e due le cose, per G1.

## Perché a base numerabile

La retta lunga di G1 (@prop:metz-long-line) è di Hausdorff, e ogni suo punto ha un intorno omeomorfo a un intervallo aperto di $\mathbb{R}$. È troppo lunga per avere una base numerabile. G1 ha dimostrato che non è metrizzabile e non è paracompatta. Una varietà topologica, con la condizione 2, è paracompatta, e ha partizioni dell'unità (@thm:ury-partition). Il Capitolo 4 costruisce partizioni dell'unità lisce su ogni varietà liscia, e molte costruzioni di questo libro ne hanno bisogno. La condizione 2 esclude la retta lunga.

La condizione 2 ha un secondo uso. Uno spazio a base numerabile ha al più una quantità numerabile di componenti, e lo stesso vale per ognuno dei suoi aperti. Un insieme non numerabile con la topologia discreta è localmente euclideo di dimensione $0$, Hausdorff e non a base numerabile. La condizione 2 esclude anche questo, e quindi esclude l'unione disgiunta di un numero non numerabile di rette.

## La dimensione

Il numero $n$ nella condizione 3 è la dimensione di $M$. Uno spazio non vuoto potrebbe avere carte su aperti di $\mathbb{R}^n$ e di $\mathbb{R}^m$ con $m \ne n$? Un aperto non vuoto di $\mathbb{R}^n$ e uno di $\mathbb{R}^m$ non sono mai omeomorfi quando $m \ne n$. È l'invarianza della dimensione, un teorema di Brouwer [@brouwer1911b]. G5 lo dimostra con gli strumenti della topologia algebrica. Per le varietà lisce la questione è più facile. Il Capitolo 2 dimostra che un diffeomorfismo tra aperti di $\mathbb{R}^n$ e $\mathbb{R}^m$ impone $m = n$, per la regola della catena. Quindi la dimensione di una varietà liscia è ben definita, e scriviamo $\dim M = n$. Chiamiamo una varietà di dimensione $n$ una $n$-varietà.

::: check chk:smf-charts
1. Calcola $\varphi_N(0, 0.6, 0.8)$ e $\varphi_S(0, 0.6, 0.8)$, e verifica che il secondo è il primo diviso per il quadrato della sua lunghezza.
2. Calcola $\varphi_N^{-1}(1, 0)$ e $\varphi_N^{-1}(0, 0)$.
3. L'unione dei due assi coordinati in $\mathbb{R}^2$, con la topologia di sottospazio, è localmente euclidea di dimensione $1$? Guarda l'origine.
:::
