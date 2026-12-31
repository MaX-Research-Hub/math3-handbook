---
title: Spazi finiti
source: content/G5-algebraic-topology/01-homotopy/07-htpy-finite.md
source_hash: "84ca4d48"
translator: agent
reviewed_by: ""
---

Uno spazio con un numero finito di punti sembra troppo piccolo per la teoria dell'omotopia. Un insieme finito con la topologia discreta è un insieme finito di punti, e ogni applicazione da $I$ a valori lì è costante. Ma altre topologie su un insieme finito danno spazi con gli stessi gruppi di omotopia e omologia della circonferenza e di ogni poliedro finito. Qui il tipo omotopico può essere determinato con un calcolo finito.

## Spazi finiti come ordini

::: definition def:htpy-finite-space (Spazio finito)
Uno **spazio topologico finito** è uno spazio topologico con un insieme finito di punti. Per un punto $x$ di uno spazio finito $X$, sia $U_x$ l'intersezione di tutti gli insiemi aperti che contengono $x$. Scrivi $x \le y$ quando $x \in U_y$.
:::

Gli insiemi aperti sono in numero finito, quindi $U_x$ è aperto, ed è il più piccolo insieme aperto che contiene $x$. La relazione $\le$ è riflessiva, poiché $x \in U_x$. È transitiva: se $x \in U_y$ e $y \in U_z$, allora $U_y \subseteq U_z$, poiché $U_z$ è un insieme aperto che contiene $y$, quindi $x \in U_z$. Una relazione riflessiva e transitiva è un *preordine*. Quindi $x \le y$ esattamente quando $U_x \subseteq U_y$.

Un insieme $U \subseteq X$ è un *insieme discendente* quando $y \in U$ e $x \le y$ implicano $x \in U$. Gli insiemi aperti di $X$ sono esattamente gli insiemi discendenti. Un insieme aperto $U$ che contiene $y$ contiene $U_y$, quindi è un insieme discendente. Un insieme discendente $U$ è l'unione degli insiemi aperti $U_y$ per $y \in U$, quindi è aperto. Così la topologia determina il preordine, e il preordine determina la topologia. Viceversa, per ogni preordine su un insieme finito gli insiemi discendenti formano una topologia, con questo preordine come ordine. Quindi gli spazi finiti e i preordini finiti sono la stessa cosa. Un sottospazio $A$ di $X$ ha come insiemi aperti più piccoli gli insiemi $U_z \cap A$ per $z \in A$, quindi $A$ porta l'ordine ristretto.

Lo spazio $X$ è $T_0$ (@def:sax-t0) esattamente quando il preordine è antisimmetrico, cioè un [[partial-order|ordine parziale]]. Due punti $x$ e $y$ con $x \le y$ e $y \le x$ hanno $U_x = U_y$, quindi ogni insieme aperto contiene tutti e due o nessuno dei due. Quindi uno spazio finito $T_0$ è un ordine parziale finito, e lo disegniamo con il suo [[hasse-diagram|diagramma di Hasse]], con i punti minori in basso. I punti aperti sono i punti minimi, e i punti chiusi sono i punti massimi. Per esempio, un insieme di due punti $a$ e $b$ con $a < b$ è lo spazio con insiemi aperti $\varnothing$, $\{ a \}$ e $\{ a, b \}$.

::: proposition prop:htpy-finite-continuous (Applicazioni continue e ordine)
Un'applicazione $f \colon X \to Y$ tra spazi finiti è continua esattamente quando $x \le y$ implica $f(x) \le f(y)$.
:::

::: proof
Sia $f$ continua, e sia $x \le y$. L'insieme $f^{-1}(U_{f(y)})$ è aperto e contiene $y$, quindi contiene $U_y$ e $x$. Così $f(x) \in U_{f(y)}$, cioè $f(x) \le f(y)$. Viceversa, $f$ conservi l'ordine e sia $V$ un insieme aperto di $Y$. Se $y \in f^{-1}(V)$ e $x \le y$, allora $f(x) \le f(y)$ e $f(x) \in V$, poiché $V$ è un insieme discendente. Quindi $f^{-1}(V)$ è un insieme discendente, ed è aperto.
:::

Per applicazioni $f, g \colon X \to Y$ in uno spazio finito, scrivi $f \le g$ quando $f(x) \le g(x)$ per ogni $x$.

::: lemma lem:htpy-finite-order-homotopy (Applicazioni confrontabili sono omotope) {lean="none: this library has not stated it yet"}
Sia $X$ uno spazio, $Y$ uno spazio finito e $f, g \colon X \to Y$ applicazioni con $f \le g$. Allora $f \simeq g$ relativamente all'insieme dei punti dove $f$ e $g$ coincidono.
:::

::: proof
Sia $H(x, t) = f(x)$ per $t < 1$ e $H(x, 1) = g(x)$. Sia $V$ aperto in $Y$. Se $g(x) \in V$, allora $f(x) \in V$, poiché $f(x) \le g(x)$ e $V$ è un insieme discendente. Quindi $g^{-1}(V) \subseteq f^{-1}(V)$ e
$$ H^{-1}(V) = \bigl( f^{-1}(V) \times [0, 1) \bigr) \cup \bigl( g^{-1}(V) \times I \bigr) , $$
che è aperto. Quindi $H$ è un'omotopia da $f$ a $g$. Un punto $x$ con $f(x) = g(x)$ soddisfa $H(x, t) = f(x)$ per ogni $t$.
:::

::: lemma lem:htpy-finite-fence (Le omotopie tra spazi finiti sono recinzioni) {lean="none: this library has not stated it yet"}
Siano $X$ e $Y$ spazi finiti. Le applicazioni $f, g \colon X \to Y$ sono omotope esattamente quando esistono applicazioni $f = f_0, f_1, \dots, f_n = g$ tali che $f_{i-1} \le f_i$ oppure $f_{i-1} \ge f_i$ per ogni $i$.
:::

::: proof
Una successione così dà $f \simeq g$ per il @lem:htpy-finite-order-homotopy e il @thm:htpy-equivalence-relation. Viceversa, sia $H$ un'omotopia da $f$ a $g$, e sia $t \in I$. Per ogni $x$ l'insieme $H^{-1}(U_{H(x, t)})$ è aperto in $X \times I$ e contiene $(x, t)$. Quindi contiene un insieme $U_x \times J$ con $J$ un intervallo aperto intorno a $t$, poiché $U_x$ è il più piccolo insieme aperto intorno a $x$. I punti $x$ sono in numero finito, quindi un singolo intervallo aperto $J_t$ intorno a $t$ vale per tutti. Per $s \in J_t$ ottieni $H(x, s) \in U_{H(x, t)}$, cioè $H_s \le H_t$. Gli insiemi $J_t$ coprono $I$, quindi per il @thm:cpt-lebesgue-number esistono punti $0 = s_0 < s_1 < \dots < s_m = 1$ tali che ogni $[s_{i-1}, s_i]$ sta in un singolo intervallo $J_{t_i}$. Allora $H_{s_{i-1}} \le H_{t_i} \ge H_{s_i}$ per ogni $i$, e la successione $H_{s_0}, H_{t_1}, H_{s_1}, \dots, H_{s_m}$ va da $f$ a $g$.
:::

## Punti di battuta

D'ora in poi tutti gli spazi finiti sono $T_0$, quindi sono ordini parziali. Sia $\hat{U}_x = \{ y : y < x \}$ e $\hat{F}_x = \{ y : y > x \}$.

::: definition def:htpy-beat-point (Punto di battuta)
Un punto $x$ di uno spazio finito $T_0$ è un **punto di battuta inferiore** quando $\hat{U}_x$ ha un [[greatest-element|elemento massimo]], e un **punto di battuta superiore** quando $\hat{F}_x$ ha un elemento minimo. Un **punto di battuta** è un punto di battuta inferiore o un punto di battuta superiore.
:::

Nel diagramma di Hasse, $x$ è un punto di battuta inferiore quando esattamente un lato scende da $x$, e un punto di battuta superiore quando esattamente un lato sale da $x$.

::: proposition prop:htpy-beat-point-removal (Rimozione di un punto di battuta) {lean="none: the proof needs that comparable maps into a finite space are homotopic, which this library has not stated yet"}
Sia $x$ un punto di battuta di uno spazio finito $T_0$ $X$. Allora $X \setminus \{ x \}$ è un retratto per deformazione di $X$.
:::

::: proof
Sia $x$ un punto di battuta inferiore, e sia $y$ l'elemento massimo di $\hat{U}_x$. Definisci $r \colon X \to X \setminus \{ x \}$ ponendo $r(x) = y$ e $r(z) = z$ per $z \ne x$. L'applicazione $r$ conserva l'ordine. Se $z < x$, allora $z \le y = r(x)$. Se $x < z$, allora $r(x) = y < x < z$. Le altre coppie non coinvolgono $x$. Quindi $r$ è una retrazione per la @prop:htpy-finite-continuous. Sia $i$ l'inclusione. Allora $i r \le \mathrm{id}_X$, e le due applicazioni coincidono su $X \setminus \{ x \}$. Quindi il @lem:htpy-finite-order-homotopy dà un'omotopia da $i r$ a $\mathrm{id}_X$ relativa a $X \setminus \{ x \}$, e percorsa al contrario è una retrazione per deformazione. Per un punto di battuta superiore, $r(x)$ è l'elemento minimo di $\hat{F}_x$, e $i r \ge \mathrm{id}_X$.
:::

::: definition def:htpy-minimal-space (Spazio finito minimo)
Uno **spazio finito minimo** è uno spazio finito $T_0$ senza punti di battuta. Un *nucleo* di uno spazio finito $T_0$ $X$ è uno spazio finito minimo che si ottiene da $X$ rimuovendo i punti di battuta, uno alla volta.
:::

Ogni spazio finito $T_0$ ha un nucleo: rimuovi i punti di battuta finché ce ne sono. Il processo termina, poiché ogni passo rimuove un punto. Per la @prop:htpy-beat-point-removal e il @lem:htpy-deformation-equivalence, $X$ ha lo stesso tipo omotopico di ognuno dei suoi nuclei.

## Il teorema di Stong

::: lemma lem:htpy-minimal-identity (Applicazioni vicine all'identità) {lean="none: this library has not stated it yet"}
Sia $X$ uno spazio finito minimo, e sia $f \colon X \to X$ un'applicazione con $f \le \mathrm{id}_X$ oppure $f \ge \mathrm{id}_X$. Allora $f = \mathrm{id}_X$.
:::

::: proof
Sia $f \le \mathrm{id}_X$. Dimostriamo che $f(x) = x$ per induzione sul numero di punti di $U_x$. Supponi che $f(z) = z$ per ogni $z < x$. Se $f(x) \ne x$, allora $f(x) < x$, quindi $f(x) \in \hat{U}_x$. Per ogni $z \in \hat{U}_x$ ottieni $z = f(z) \le f(x)$. Quindi $f(x)$ è l'elemento massimo di $\hat{U}_x$ e $x$ è un punto di battuta inferiore. Questo è impossibile, quindi $f(x) = x$. Il caso $f \ge \mathrm{id}_X$ è identico con l'ordine invertito.
:::

::: theorem thm:htpy-stong (Stong) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
Due spazi finiti minimi hanno lo stesso tipo omotopico esattamente quando sono omeomorfi. Quindi due spazi finiti $T_0$ hanno lo stesso tipo omotopico esattamente quando i loro nuclei sono omeomorfi.
:::

La dimostrazione ha tre passi.

1. Scrivi le due omotopie di un'equivalenza omotopica come recinzioni, per il @lem:htpy-finite-fence.
2. Lungo ogni recinzione parti dall'estremo in cui sta l'identità, usando il @lem:htpy-minimal-identity a ogni passo.
3. Passa dagli spazi minimi ai nuclei per la @prop:htpy-beat-point-removal.

::: proof
Passo 1. Siano $X$ e $Y$ minimi, e siano $f \colon X \to Y$ e $g \colon Y \to X$ applicazioni con $g f \simeq \mathrm{id}_X$ e $f g \simeq \mathrm{id}_Y$. Per il @lem:htpy-finite-fence esistono applicazioni $g f = h_0, h_1, \dots, h_n = \mathrm{id}_X$ con $h_{i-1}$ e $h_i$ confrontabili per ogni $i$.

Passo 2. L'applicazione $h_{n-1}$ è confrontabile con $\mathrm{id}_X$, quindi $h_{n-1} = \mathrm{id}_X$ per il @lem:htpy-minimal-identity. Allora $h_{n-2}$ è confrontabile con $\mathrm{id}_X$, quindi $h_{n-2} = \mathrm{id}_X$. Scendendo lungo la recinzione, $g f = h_0 = \mathrm{id}_X$. Allo stesso modo $f g = \mathrm{id}_Y$. Quindi $f$ è una biiezione continua con inversa continua $g$, un omeomorfismo.

Passo 3. Siano $X_c$ e $Y_c$ nuclei di spazi finiti $T_0$ $X$ e $Y$. Allora $X \simeq X_c$ e $Y \simeq Y_c$. Se $X \simeq Y$, allora $X_c \simeq Y_c$, e i nuclei sono omeomorfi per il passo 2. Viceversa, se $X_c \cong Y_c$, allora $X \simeq X_c \simeq Y_c \simeq Y$.
:::

::: corollary cor:htpy-core-unique (Il nucleo è unico) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
Tutti i nuclei di uno spazio finito $T_0$ sono omeomorfi. Uno spazio finito $T_0$ è contraibile esattamente quando il suo nucleo è un punto.
:::

::: proof
Due nuclei di $X$ hanno lo stesso tipo omotopico di $X$, quindi sono omeomorfi per il @thm:htpy-stong. Un punto è uno spazio finito minimo. Se $X$ è contraibile, allora il suo nucleo ha lo stesso tipo omotopico di un punto, quindi è un punto per il @thm:htpy-stong. Viceversa, se il nucleo è un punto, allora $X$ ha lo stesso tipo omotopico di un punto, quindi $X$ è contraibile.
:::

## La circonferenza a quattro punti

Sia $S$ lo spazio con quattro punti $a$, $b$, $c$ e $d$, con $a < c$, $a < d$, $b < c$ e $b < d$. I suoi insiemi aperti sono gli insiemi discendenti, quindi $a$ e $b$ sono punti aperti, e $c$ e $d$ sono punti chiusi (@fig:htpy-finite). L'insieme $\hat{U}_c = \{ a, b \}$ non ha un elemento massimo, e $\hat{F}_a = \{ c, d \}$ non ha un elemento minimo. Lo stesso vale per $d$ e $b$. Quindi $S$ non ha punti di battuta, ed è uno spazio finito minimo con quattro punti. Per il @cor:htpy-core-unique, $S$ non è contraibile.

Lo spazio $S$ assomiglia a una circonferenza fatta di due archi aperti $a$ e $b$ e due punti chiusi $c$ e $d$, con ogni punto chiuso all'estremità di tutti e due gli archi. La Sezione 7.5 calcola la sua omologia, che è quella di $S^1$. Il teorema di McCord (@exr:htpy-mccord) ne dà la ragione: esiste un'applicazione $S^1 \to S$ che induce isomorfismi sul gruppo fondamentale e sull'omologia. Ma $S^1$ e $S$ non hanno lo stesso tipo omotopico. Lo spazio $S$ è connesso, quindi l'immagine di un'applicazione $S \to S^1$ è un sottoinsieme finito connesso di uno spazio di Hausdorff, cioè un punto. Quindi ogni applicazione $S \to S^1$ è costante, e un'equivalenza omotopica renderebbe $\mathrm{id}_{S^1}$ omotopica a zero. Il Capitolo 2 mostra che non lo è.

::: figure fig:htpy-finite {fig=g5-htpy-finite width=0.9}
Spazi finiti come diagrammi di Hasse. (a) Uno spazio con cinque punti: il punto $e$ sopra $c$ è aggiunto alla circonferenza a quattro punti. Esattamente un lato scende da $e$, quindi $e$ è un punto di battuta inferiore, ed esattamente un lato sale da $c$, quindi $c$ è un punto di battuta superiore. (b) La rimozione di $e$, una retrazione per deformazione su quattro punti. (c) La circonferenza a quattro punti $S$, che non ha punti di battuta, disegnata come una circonferenza: i punti aperti $a$ e $b$ sono due archi aperti, e i punti chiusi $c$ e $d$ uniscono le loro estremità.
:::

Nella @fig:htpy-finite (a), sia $e$ sia $c$ sono punti di battuta. La rimozione di $e$ dà $S$. La rimozione di $c$ dà i punti $a$, $b$, $d$ ed $e$, con $a, b < d$ e $a, b < e$, poiché $a < c < e$ in $X$. Anche questa è una copia di $S$, come afferma il @cor:htpy-core-unique.

## Calcolo dei nuclei

::: algorithm alg:htpy-core (Il nucleo di uno spazio finito)
1. In ingresso: uno spazio finito $T_0$ $X$, come ordine parziale su $\{ 0, 1, \dots, n - 1 \}$
2. trova un punto $x$ tale che $\hat{U}_x$ abbia un elemento massimo oppure $\hat{F}_x$ abbia un elemento minimo
3. se un punto così non esiste, restituisci $X$
4. rimuovi $x$ da $X$ e vai al passo 2
:::

La funzione `Core` in `examples/G5/finitespace/finitespace.go` segue l'algoritmo. Prende il punto di battuta di indice più piccolo, oppure di indice più grande su richiesta, così si può verificare che il risultato non dipende dalla scelta.

Ogni ciclo verifica al più $n$ punti e ne rimuove uno, e ogni verifica esamina solo i punti sotto e sopra un punto. Quindi il tempo è limitato da un polinomio in $n$.

Gli spazi finiti vengono da complessi simpliciali, che il Capitolo 6 tratta. Un complesso simpliciale sui vertici $0, 1, \dots, m$ è un insieme $K$ di sottoinsiemi non vuoti, le sue facce, tale che ogni sottoinsieme non vuoto di una faccia è una faccia. Il suo *spazio delle facce* $\mathcal{X}(K)$ è l'insieme delle facce, ordinato per inclusione.

::: algorithm alg:htpy-face-poset (Lo spazio delle facce di un complesso simpliciale)
1. In ingresso: le facce massimali $\sigma_1, \dots, \sigma_k$ di un complesso simpliciale $K$
2. per ogni $\sigma_j$, elenca i sottoinsiemi non vuoti di $\sigma_j$, e conserva ogni sottoinsieme una sola volta
3. ordina le facce per dimensione e poi per nome
4. restituisci le facce, con $\tau \le \sigma$ quando $\tau \subseteq \sigma$
:::

La funzione `FacePoset` nello stesso file segue l'algoritmo per i vertici da $0$ a $9$, con i sottoinsiemi di $\sigma_j$ elencati con maschere di bit.

::: example ex:htpy-triangle-core (Il triangolo)
Il triangolo con vertici $0$, $1$ e $2$ ha $7$ facce: tre vertici, tre lati e la faccia $012$. Il suo spazio delle facce ha l'elemento massimo $012$, quindi ogni lato è un punto di battuta superiore. Il programma rimuove le facce nell'ordine $01$, $0$, $1$, $02$, $2$, $12$ e lascia il nucleo $\{ 012 \}$. Dopo che $01$ è stata rimossa, il vertice $0$ sta sotto solo $02$ e $012$, e $02 < 012$, quindi $0$ è un punto di battuta superiore. Quindi lo spazio delle facce del triangolo è contraibile.
:::

Il bordo del triangolo ha le $6$ facce diverse da $012$. Il suo spazio delle facce non ha punti di battuta, quindi è il proprio nucleo (@exr:htpy-triangle-boundary-core). Ha $6$ punti e $S$ ne ha $4$, quindi per il @thm:htpy-stong i due spazi non hanno lo stesso tipo omotopico, benché tutti e due siano modelli della circonferenza.

::: check chk:htpy-finite
1. Elenca gli insiemi aperti della circonferenza a quattro punti $S$.
2. Uno spazio finito con un elemento massimo è contraibile? Spiega perché.
3. Nello spazio delle facce del triangolo, quali punti sono punti di battuta prima di qualsiasi rimozione?
:::
