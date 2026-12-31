---
title: La superficie di Riemann di una funzione algebrica
source: content/G6-riemann-surfaces/02-branched-coverings/05-brc-algebraic-functions.md
source_hash: "cf4f4068"
translator: agent
reviewed_by: ""
---

Un'equazione $F(x, y) = 0$ rende $y$ una funzione a molti valori di $x$. N5 ha prolungato gli elementi di funzione lungo cammini e rappresentava il risultato come una superficie sopra il piano (@sec:gz-monodromy). Questa sezione costruisce quella superficie per una funzione algebrica, e la chiude in una superficie di Riemann compatta sulla quale $x$ e $y$ sono meromorfe. Poi mostra che una curva piana liscia è connessa, e ne determina il genere.

## Il rivestimento sopra i punti buoni

Sia
$$ F(x, y) = a_0(x) y^n + a_1(x) y^{n-1} + \dots + a_n(x) $$ {#eq:brc-algebraic}
irriducibile in $\mathbb{C}[x, y]$, con $n \ge 1$ e $a_0 \ne 0$. Allora $F$ è primitiva come polinomio in $y$ su $\mathbb{C}[x]$, quindi è irriducibile in $\mathbb{C}(x)[y]$ (@prop:pring-irreducible-over-fraction-field). La derivata $F_y$ non è $0$ e ha grado minore in $y$, quindi $F$ e $F_y$ non hanno fattore comune in $\mathbb{C}(x)[y]$. Per l'algoritmo di Euclide in $\mathbb{C}(x)[y]$ (@prop:ufd-pid-bezout), dopo aver eliminato i denominatori,
$$ A F + B F_y = D(x) $$ {#eq:brc-discriminant}
per opportuni $A, B \in \mathbb{C}[x, y]$ e un $D \in \mathbb{C}[x]$ non nullo, che gioca il ruolo del discriminante. Sia $S$ l'insieme degli zeri di $a_0$ e dei punti $x_0$ nei quali $F(x_0, y)$ e $F_y(x_0, y)$ hanno una radice comune. Per l'@eq:brc-discriminant, un $x_0$ di questo tipo è uno zero di $D$, quindi $S$ è finito. Per $x_0 \notin S$, il polinomio $F(x_0, y)$ ha grado $n$ e $n$ radici semplici.

Sia $X_0$ l'insieme dei punti $(x, y) \in \mathbb{C}^2$ con $F(x, y) = 0$ e $x \notin S$. Poiché $F_y \ne 0$ su $X_0$, questa è una superficie di Riemann con carta $x$ vicino a ogni punto, come nel @thm:rsurf-affine-curve. Vicino a ogni radice $y_j$ di $F(x_0, y)$, il teorema delle funzioni implicite dà una funzione olomorfa $y_j(x)$ su un disco $\Delta$ vicino a $x_0$, con $y_j(x_0) = y_j$. Per $\Delta$ abbastanza piccolo, gli $n$ valori $y_j(x)$ sono radici distinte di $F(x, y)$ per ogni $x \in \Delta$, e quindi sono tutte le sue radici. Così $x^{-1}(\Delta)$ è unione disgiunta degli $n$ grafici delle $y_j$, e $x \colon X_0 \to \mathbb{C} \setminus S$ è un rivestimento a $n$ fogli.

Ogni coppia $(y_j, \Delta)$ è un elemento di funzione (@def:gz-function-element). Un cammino in $X_0$ sta sopra un cammino in $\mathbb{C} \setminus S$, e gli elementi lungo esso formano un prolungamento analitico lungo quel cammino (@def:gz-continuation-path). Quindi i sollevamenti dei cammini del @cor:covr-path-lifting sono i prolungamenti della radice $y$, e il teorema di monodromia (@thm:gz-monodromy) è l'enunciato che cammini omotopi hanno lo stesso sollevamento.

## Riempire i buchi

Sopra un piccolo disco privato del centro vicino a un punto di $S$ o vicino a $\infty$, il rivestimento è unione dei rivestimenti $t \mapsto t^k$, per un fatto sui rivestimenti di un disco privato del centro.

Il disco privato del centro $D^\ast = \{ 0 < |w| < \delta \}$ ha gruppo fondamentale $\mathbb{Z}$, e $\mathbb{Z}$ ha un unico sottogruppo di indice $k$, cioè $k \mathbb{Z}$. L'applicazione $t \mapsto t^k$ da $\{ 0 < |t| < \delta^{1/k} \}$ a $D^\ast$ è un rivestimento connesso a $k$ fogli, come nell'@ex:covr-sheets-examples. Per il @thm:covr-classification, ogni rivestimento connesso di $D^\ast$ a $k$ fogli gli è isomorfo. Se il rivestimento è un omeomorfismo locale olomorfo, l'isomorfismo $t$ è olomorfo, poiché localmente $t$ è un ramo di $w^{1/k}$ composto con l'applicazione di rivestimento.

::: theorem thm:brc-algebraic-function (La superficie di una funzione algebrica) {lean="none: Mathlib does not build a compact Riemann surface by gluing discs over the branch points and over infinity"}
Sia $F$ come nell'@eq:brc-algebraic, irriducibile. Esiste una superficie di Riemann compatta $X$ che contiene $X_0$ come insieme aperto con complementare finito, tale che $x$ e $y$ si estendono a funzioni meromorfe su $X$ con $F(x, y) = 0$. La funzione $x \colon X \to \mathbb{P}^1$ ha grado $n$, e i suoi punti di diramazione appartengono a $S \cup \{ \infty \}$.
:::

::: proof
*Connessione.* Sia $X_1$ una componente di $X_0$. È aperta e chiusa, quindi $x$ si restringe a un rivestimento $X_1 \to \mathbb{C} \setminus S$, con un certo numero $k$ di fogli (@lem:covr-sheets-constant). Siano $c_1, \dots, c_k$ le funzioni simmetriche elementari dei $k$ valori di $y$ sopra $x$ in $X_1$. Sono olomorfe su $\mathbb{C} \setminus S$, poiché localmente sono polinomi di grado $k$ nelle funzioni $y_j$. Una radice di $F(x, y)$ con $|y| \ge 1$ soddisfa $|y| \le \sum_{i \ge 1} |a_i(x) / a_0(x)|$, dividendo l'@eq:brc-algebraic per $a_0 y^{n-1}$. Quindi ogni radice cresce al più come una potenza di $|x - s|^{-1}$ vicino a $s \in S$, e come una potenza di $|x|$ vicino a $\infty$, e lo stesso vale per le $c_j$. Per il @thm:laur-riemann-removable, applicato a $(x - s)^N c_j$, le $c_j$ sono meromorfe su $\mathbb{P}^1$, quindi sono razionali (@thm:laur-rational). Il polinomio $P = y^k - c_1 y^{k-1} + \dots \pm c_k$ in $\mathbb{C}(x)[y]$ ha $k$ radici distinte per ogni $x \notin S$, tutte radici di $F$. Quindi il resto della divisione di $F$ per $P$ si annulla, e $P$ divide $F$ in $\mathbb{C}(x)[y]$. Poiché $F$ è irriducibile lì, $k = n$ e $X_1 = X_0$.

*Carte nei nuovi punti.* Sia $s \in S \cup \{ \infty \}$, sia $w = x - s$, o $w = 1/x$ se $s = \infty$, e sia $D^\ast$ un disco privato del centro $0 < |w| < \delta$ che non contiene punti di $S$. La controimmagine di $D^\ast$ in $X_0$ è un rivestimento a $n$ fogli, quindi ha un numero finito di componenti, con $k_1, \dots, k_r$ fogli e $k_1 + \dots + k_r = n$. Per il fatto sopra, ogni componente ha una coordinata olomorfa $t$ con $w = t^{k_i}$ e $0 < |t| < \delta^{1/k_i}$. Aggiungi un punto a ogni componente, in $t = 0$, con carta $t$. Si ripete per ogni $s$. Il risultato $X$ ha un atlante olomorfo, poiché le nuove carte coincidono con le vecchie lontano da $t = 0$. È di Hausdorff: l'applicazione continua $x$ separa i punti con valori di $x$ diversi, e due nuovi punti sopra uno stesso $s$ stanno in componenti disgiunte.

*Compattezza.* Togli da $\mathbb{P}^1$ dischi aperti intorno ai punti di $S \cup \{ \infty \}$, e chiama $K$ il resto. Allora $K$ è ricoperto da un numero finito di dischi chiusi, ognuno contenuto in un disco uniformemente rivestito, quindi $x^{-1}(K)$ è unione finita di dischi chiusi ed è compatto. Il resto di $X$ sta in un numero finito di dischi chiusi $|t| \le r$. Quindi $X$ è compatta, ed è connessa perché $X_0$ è densa in $X$.

*Le funzioni.* Nella carta $t$ in un nuovo punto, $x = s + t^{k_i}$, o $x = t^{-k_i}$ se $s = \infty$, quindi $x$ è meromorfa con $e = k_i$. La maggiorazione delle radici dà $|y| \le C |t|^{-M}$ vicino a $t = 0$ per certi $C$ e $M$, quindi $t^M y$ è limitata e $y$ ha al più un polo in $t = 0$ (@thm:laur-riemann-removable). La funzione meromorfa $F(x, y)$ si annulla sull'insieme denso $X_0$, quindi è identicamente $0$. Sopra $\mathbb{C} \setminus S$ le fibre di $x$ hanno $n$ punti con $e = 1$, quindi $\deg x = n$.
:::

::: definition def:brc-algebraic-function (Superficie di Riemann di una funzione algebrica) {lean="none: the definition uses the surface that the theorem on algebraic functions builds, which Mathlib does not have"}
La superficie $X$ del @thm:brc-algebraic-function, con le funzioni $x$ e $y$, è la **superficie di Riemann di una funzione algebrica** $y$ di $x$ definita da $F(x, y) = 0$.
:::

È unica a meno di un'applicazione biolomorfa che conserva $x$ e $y$. Questo mantiene la promessa di N5, Capitolo 12. La superficie di $y^2 = x^5 - 1$ è la superficie della Sezione 2.1, con $S$ le cinque radici quinte dell'unità e un punto sopra $\infty$.

## Serie di Puiseux

Vicino a un nuovo punto, la carta $t$ soddisfa $t^{k} = x - s$, e $y$ è una serie di Laurent in $t$ con un numero finito di termini negativi. Ponendo $t = (x - s)^{1/k}$ si ottiene
$$ y = \sum_{j \ge -M} c_j \, (x - s)^{j/k} , $$ {#eq:brc-puiseux}
una serie di Puiseux. Le $k$ scelte del ramo $(x - s)^{1/k}$ danno i $k$ valori di $y$ vicino a $s$ su questa componente, e un laccio vicino a $s$ li permuta in un $k$-ciclo, come afferma la parte 1 della @prop:brc-monodromy-product.

::: example ex:brc-cusp (La curva $y^3 = x^2$)
Per $F = y^3 - x^2$ il coefficiente $a_0$ è $1$, e $F = F_y = 0$ solo in $(0, 0)$, quindi $S = \{ 0 \}$. Un laccio vicino a $x = 0$ moltiplica $x^{2/3}$ per $e^{4 \pi i / 3}$, quindi permuta i tre valori di $y$ in un $3$-ciclo (@fig:brc-puiseux), e la controimmagine di un disco privato del centro è connessa. Quindi $X$ ha un punto sopra $0$, con carta $t = x^{1/3}$, e lì $y = t^2$. Allo stesso modo $X$ ha un punto sopra $\infty$, con $e = 3$. Per l'@eq:brc-riemann-hurwitz, $2g - 2 = 3(-2) + 2 + 2$, quindi $g = 0$. Infatti $t \mapsto (t^3, t^2)$ manda $\mathbb{P}^1$ su $X$ ed è biolomorfa. La curva affine è singolare nell'origine, e il nuovo punto risolve la cuspide.
:::

::: figure fig:brc-puiseux {fig=g6-brc-puiseux width=0.7}
I tre rami di $y = x^{2/3}$ sopra la circonferenza $|x| = 1$: le parti immaginarie dei tre valori, disegnate in funzione dell'angolo $\theta$ di $x$ da $0$ a $2 \pi$. Ogni ramo termina dove inizia il successivo, quindi un giro completo di $x$ li permuta ciclicamente.
:::

## Curve piane

::: proposition prop:brc-plane-curve-genus (Genere di una curva piana) {lean="none: the proof needs the Riemann-Hurwitz formula and the genus of a compact surface, which Mathlib does not have"}
Una curva piana liscia $C \subset \mathbb{P}^2$ di grado $d \ge 1$ è connessa, e ha genere $(d - 1)(d - 2)/2$.
:::

::: proof
Sia $F$ il polinomio omogeneo di $C$. Un cambiamento lineare di coordinate è un automorfismo di $\mathbb{P}^2$, e manda $C$ biolomorficamente su una curva piana liscia dello stesso grado. Quindi si può assumere che un punto $O \notin C$ sia $(0 : 1 : 0)$, e allora il coefficiente $F(0, 1, 0)$ di $y^d$ non è $0$. L'applicazione $\pi(x : y : z) = (x : z)$ è definita su $C$, poiché $O \notin C$, ed è olomorfa come nella Sezione 2.1.

*Connessione.* Per l'@exr:rsurf-irreducible, $F$ è irriducibile. Poiché $F(0, 1, 0) \ne 0$, $z$ non divide $F$, quindi $f(x, y) = F(x, y, 1)$ è irriducibile, di grado $d$ in $y$ con coefficiente direttivo costante. Per il passo di connessione della dimostrazione del @thm:brc-algebraic-function, i punti di $C$ sopra $\mathbb{C} \setminus S$ formano un insieme connesso $X_0$. Il resto di $C$ è un numero finito di fibre finite di $\pi$, e $C$ non ha punti isolati. Quindi $X_0$ è densa, e $C$ è connessa.

*Forma locale.* Nella carta $z = 1$, supponi che $p = (x_0, y_0)$ appartenga a $C$. Dove $f_y(p) \ne 0$, $x$ è una carta e $e_p = 1$. Dove $f_y(p) = 0$, la regolarità dà $f_x(p) \ne 0$, quindi $y$ è una carta, e $x = x_0 + \varphi(y)$ con $e_p = \operatorname{ord}_{y_0} \varphi$. Derivando $f(x_0 + \varphi(y), y) = 0$ si ottiene
$$ f_y = -f_x \, \varphi'(y) \quad \text{su } C \text{ vicino a } p . $$ {#eq:brc-polar}
Quindi in tutti e due i casi $f_y$, come funzione su $C$, ha uno zero di ordine $e_p - 1$ in $p$. In particolare $p$ non è un punto di ramificazione esattamente quando $y_0$ è una radice semplice di $f(x_0, t)$. La carta $x = 1$ dà lo stesso risultato con $z$ al posto di $x$.

*Conteggio.* Poiché $\pi$ ha un numero finito di punti di diramazione, si possono cambiare le coordinate $x, z$ in modo che $(1 : 0)$ non sia un punto di diramazione. Allora $F(1, t, 0)$, un polinomio di grado $d$ in $t$, ha $d$ radici semplici, quindi la fibra sopra $(1 : 0)$ ha $d$ punti e $\deg \pi = d$. In ognuno di essi $F_y \ne 0$, e $z$ è una carta con uno zero semplice. La funzione $G = F_y(x, y, z) / z^{d - 1}$ è meromorfa su $C$. Coincide con $f_y$ dove $z \ne 0$, e ha un polo di ordine $d - 1$ in ognuno dei $d$ punti sopra $(1 : 0)$. Quindi $G$ ha $d(d - 1)$ poli. Per $d \ge 2$ non è costante, quindi ha altrettanti zeri per la Sezione 2.2; per $d = 1$ è una costante non nulla, senza zeri né poli. Poiché tutti i punti di ramificazione stanno dove $z \ne 0$, danno $\sum_p (e_p - 1) = d(d - 1)$. Ora l'@eq:brc-riemann-hurwitz dà $2g - 2 = -2d + d(d - 1)$. L'@exr:brc-plane-curve chiede i dettagli.
:::

Per la curva di Fermat $C_d$, la Sezione 2.1 ha trovato $n = d$ e $d$ punti di ramificazione con $e = d$, quindi $2g - 2 = d(-2) + d(d - 1)$, come afferma la proposizione. La cubica ha genere $1$ e la quartica genere $3$, come la quartica di Klein $x^3 y + y^3 z + z^3 x = 0$ della @prop:rsurf-fermat-klein-smooth. Poiché nessun grado piano dà genere $2$, la superficie di $y^2 = x^5 - 1$ non è una curva piana liscia.

::: check chk:brc-algebraic-functions
1. Trova $S$ per $F = y^2 - x(x - 1)$, e i punti della superficie sopra $\infty$.
2. Perché $F = y^2 - x^2$ è esclusa? Che cosa dà la costruzione in questo caso?
3. Scrivi le serie di Puiseux delle radici di $y^2 = x^3$ vicino a $x = 0$, e i primi due termini della serie di una radice di $y^2 = x^5 - 1$ vicino a $x = 1$.
:::
