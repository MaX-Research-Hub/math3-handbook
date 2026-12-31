---
title: Immersioni
source: content/G9-differential-topology/11-immersions-h-principle/07-hpri-immersions.md
source_hash: "e8a1f193"
translator: agent
reviewed_by: ""
---

Il teorema per le relazioni ampie dà ora la classificazione delle immersioni in una varietà di dimensione maggiore. Per la sfera nello spazio il resto è un calcolo in $SO(3)$.

## La relazione delle immersioni

::: proposition prop:hpri-immersions-ample (Le immersioni formano una relazione ampia) {lean="none: Mathlib has no relations as sets of jets; the Lean project on the sphere eversion proves this outside of Mathlib"}
Se $m < n$, la relazione $\mathcal{R}_{\mathrm{imm}} \subseteq J^1(M, N)$ delle immersioni è aperta e ampia.
:::

::: proof
Un'applicazione lineare è iniettiva esattamente quando uno dei minori $m \times m$ della sua matrice non è $0$. Quindi $\mathcal{R}_{\mathrm{imm}}$ è aperta. Siano $L$, $H$ e $v$ come nella @def:hpri-ample. Se $L$ non è iniettiva su $H$, la fetta è vuota. Sia $L$ iniettiva su $H$. Allora $W = L(H)$ è un sottospazio di $T_yN$ di dimensione $m - 1 \leq n - 2$. L'applicazione $L'$ è iniettiva esattamente quando $L'(v) \notin W$. Quindi la fetta è $T_yN \setminus W$.

*La fetta è connessa.* Lo spazio quoziente $T_yN / W$ ha dimensione almeno $2$, quindi resta connesso anche senza il punto $0$. Siano $w_0, w_1 \notin W$. Collega le loro classi con un cammino in $(T_yN / W) \setminus \{0\}$ e solleva il cammino con un'applicazione lineare $T_yN / W \to T_yN$ che è un inverso destro della proiezione. Gli estremi del cammino sollevato differiscono da $w_0$ e $w_1$ per vettori di $W$. I segmenti paralleli a $W$ li collegano a $w_0$ e $w_1$, fuori da $W$.

*Il suo inviluppo convesso è $T_yN$.* Un punto $w \notin W$ appartiene alla fetta. Per $w \in W$ prendi un vettore $z \notin W$. Allora $w \pm z \notin W$, e $w = \frac{1}{2}(w + z) + \frac{1}{2}(w - z)$.
:::

Per $m = n$ lo spazio $W$ ha codimensione $1$, e la fetta è fatta di due semispazi. Per $T^2 \to \mathbb{R}^2$ o per una curva chiusa nella retta il teorema deve fallire. Il toro e la circonferenza sono parallelizzabili, quindi esistono immersioni formali. Ma una varietà chiusa di dimensione $n \geq 1$ non ha immersioni in $\mathbb{R}^n$: l'immagine sarebbe aperta e compatta.

::: theorem thm:hpri-smale-hirsch (Teorema di Smale-Hirsch) {lean="none: Mathlib has immersions, but no formal immersions and no regular homotopies"}
Siano $M$ e $N$ varietà senza bordo, compatte o no, con $m < n$.

1. Ogni immersione formale $(f, A)$ di $M$ in $N$ può essere collegata al differenziale di un'immersione $g \colon M \to N$ con un'omotopia di immersioni formali. L'applicazione $g$ può essere scelta vicina quanto si vuole a $f$ in distanza.
2. Due immersioni $f_0, f_1 \colon M \to N$ sono regolarmente omotope se e solo se le immersioni formali $(f_0, df_0)$ e $(f_1, df_1)$ sono omotope. Basta che siano omotope con omomorfismi di fibrati iniettivi continui.
:::

Quindi $f \mapsto df$ è una biiezione dall'insieme delle classi di immersioni a meno di omotopia regolare all'insieme delle classi di immersioni formali a meno di omotopia. Questo è il **teorema di Smale-Hirsch**. Sostituisce un problema su condizioni differenziali non lineari con un problema di teoria dell'omotopia.

::: proof
Per il @thm:msrd-whitney possiamo prendere $N$ come sottovarietà di un certo $\mathbb{R}^K$ che è chiusa come sottoinsieme. La parte 1 è il @thm:hpri-ample per la relazione $\mathcal{R}_{\mathrm{imm}}$, dove $P$ è un punto e $C = \varnothing$.

2. Un'omotopia regolare $f_t$ dà l'omotopia $(f_t, df_t)$. Viceversa, sia data un'omotopia di immersioni formali da $(f_0, df_0)$ a $(f_1, df_1)$. Per il @lem:hpri-smoothing possiamo supporla liscia. Con il passo $h$ la rendiamo costante per $t \leq 1/3$ e per $t \geq 2/3$, e la prolunghiamo a tutto $t \in \mathbb{R}$. Questa è una famiglia $F_t$ di soluzioni formali con varietà dei parametri $P = \mathbb{R}$. È olonoma per $t < 1/3$ e per $t > 2/3$. Applica il @thm:hpri-ample con l'insieme chiuso $C = \bigl( (-\infty, 1/4] \cup [3/4, \infty) \bigr) \times M$. Al termine dell'omotopia tutti i membri della nuova famiglia sono olonomi, quindi sono i differenziali di immersioni $g_t$, e $g_t(x)$ è liscia in $(t, x)$. Poiché non cambia niente vicino a $C$, si ha $g_0 = f_0$ e $g_1 = f_1$. Quindi $g_t$ è un'omotopia regolare da $f_0$ a $f_1$.
:::

La dimostrazione usa la famiglia stessa come posto della corrugazione, e il parametro $t$ è una delle coordinate da cui dipendono i lacci. Non serve nessun teorema sulle fibrazioni. La stessa dimostrazione con altri spazi dei parametri mostra di più: l'applicazione $f \mapsto df$ dallo spazio delle immersioni allo spazio delle immersioni formali è un'equivalenza omotopica debole [@eliashberg2002]. Ci limitiamo ad enunciarla.

## Sfere nello spazio

::: corollary cor:hpri-smale-sphere (Smale) {lean="none: Mathlib has no regular homotopies; the Lean project on the sphere eversion proves the eversion outside of Mathlib"}
Tutte le immersioni $S^2 \to \mathbb{R}^3$ sono regolarmente omotope.
:::

::: proof
*Piano.* Mostriamo che tutte le immersioni formali di $S^2$ in $\mathbb{R}^3$ sono omotope. Con il vettore normale diventano applicazioni $S^2 \to SO(3)$. Un'applicazione di questo tipo si solleva a $S^3$, e là è omotopa a un'applicazione costante.

*Dalle immersioni alle matrici.* Un'immersione formale è un'applicazione $f \colon S^2 \to \mathbb{R}^3$ con applicazioni lineari iniettive $A_x \colon T_xS^2 \to \mathbb{R}^3$. L'omotopia $((1 - t) f, A)$ porta $f$ a $\mathbf{0}$, quindi conta solo $A$. Sia $(u, v)$ una base ortonormale positiva di $T_xS^2$. Prolunga $A_x$ a un'applicazione lineare $B_x \colon \mathbb{R}^3 \to \mathbb{R}^3$ con
$$ B_x(x) = A_x(u) \times A_x(v) . $$
Questo non dipende dalla scelta della base. Le immagini di $x, u, v$ soddisfano $\det(A_x(u) \times A_x(v), A_x(u), A_x(v)) = |A_x(u) \times A_x(v)|^2 > 0$. Quindi $B$ è un'applicazione continua da $S^2$ al gruppo $GL_3^+$ delle matrici con determinante positivo. Se $B$ e $B'$ sono omotope in $GL_3^+$, le restrizioni delle applicazioni $B_{x,t}$ a $T_xS^2$ formano un'omotopia di omomorfismi di fibrati iniettivi da $A$ ad $A'$.

*Dalle matrici alle rotazioni.* Scrivi $B_x = R_x T_x$ con $R_x \in SO(3)$ e una matrice triangolare superiore $T_x$ a diagonale positiva. L'ortogonalizzazione di Gram e Schmidt dà $R_x$ e $T_x$, e dipendono continuamente da $x$. Le matrici $R_x \bigl( (1 - t) T_x + t I \bigr)$ restano in $GL_3^+$ e collegano $B$ all'applicazione $R \colon S^2 \to SO(3)$.

*Dalle rotazioni a $S^3$.* Per il @thm:lgp-su2-so3 l'applicazione $\rho \colon S^3 \to SO(3)$ è il quoziente per $\{1, -1\}$ ed è un diffeomorfismo locale. Quindi è un [[covering-map|applicazione di rivestimento]] a due fogli. La sfera $S^2$ è [[simply-connected-space|semplicemente connessa]] (@prop:fgrp-sphere). Per il @cor:covr-simply-connected-lift esiste un'applicazione continua $\tilde{R} \colon S^2 \to S^3$ con $\rho \circ \tilde{R} = R$. Per l'@exr:trnv-sphere-null $\tilde{R}$ è omotopa a un'applicazione costante: un'applicazione liscia vicina a $\tilde{R}$ manca un punto, e $S^3$ privata di quel punto si contrae. Quindi $R$ è omotopa a un'applicazione costante. Il gruppo $SO(3)$ è l'immagine dello spazio connesso $S^3$, quindi due applicazioni costanti qualsiasi verso di esso sono omotope.

Quindi tutte le immersioni formali di $S^2$ in $\mathbb{R}^3$ sono omotope tra loro attraverso immersioni formali continue. Per il @thm:hpri-smale-hirsch tutte le immersioni sono regolarmente omotope.
:::

Nel linguaggio dei gruppi di omotopia superiori, che in questo capitolo non servono, l'ultimo passo dice $\pi_2(SO(3)) = 0$. Per la circonferenza un ragionamento analogo non c'è: $\pi_1(S^1) = \mathbb{Z}$ è il gruppo dei numeri di rotazione.

::: theorem thm:hpri-eversion (Eversione della sfera) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
Esiste un'omotopia regolare dall'inclusione $\iota \colon S^2 \to \mathbb{R}^3$ all'applicazione $-\iota \colon x \mapsto -x$.
:::

Un'omotopia regolare di questo tipo è detta **eversione della sfera**. Per la @sec:hpri-opening gira la sfera al rovescio.

::: proof
Questo è un caso del @cor:hpri-smale-sphere. Ma l'omotopia formale ha una formula, e allora le applicazioni in $SO(3)$ non servono. Per $x \in S^2$ e $v \in T_xS^2$ sia
$$ f_t(x) = (1 - 2t) x, \qquad A_{t,x}(v) = \cos(\pi t) \, v + \sin(\pi t) \, x \times v . $$ {#eq:hpri-formal-eversion}
L'applicazione $A_{t,x}$ è la rotazione del piano $T_xS^2$ dell'angolo $\pi t$ attorno all'asse $x$. Quindi è iniettiva. Si ha $A_{0,x}(v) = v = d\iota_x(v)$ e $A_{1,x}(v) = -v = d(-\iota)_x(v)$. Quindi $(f_t, A_t)$ è un'omotopia di immersioni formali da $(\iota, d\iota)$ a $(-\iota, d(-\iota))$. Per la parte 2 del @thm:hpri-smale-hirsch le immersioni $\iota$ e $-\iota$ sono regolarmente omotope.
:::

La formula mostra dove entra la dimensione $2$. Il piano tangente a $S^2$ ammette una rotazione da $1$ a $-1$ che dipende continuamente da $x$. Per la circonferenza nel piano la retta tangente ha solo due direzioni, e nessun cammino di rotazioni della retta porta da $1$ a $-1$. Potremmo ruotare nel piano, ma allora l'angolo $\pi t$ è lo stesso per ogni $x$. Porta il laccio tangente della circonferenza al suo opposto, che ha di nuovo numero di rotazione $1$. La circonferenza con il verso opposto ha $-1$.

Un disegno in dimensione $2$ nasconde anche la complicazione delle superfici che la dimostrazione produce. La dimostrazione del @thm:hpri-ample aggiunge onde su onde in ogni carta, con un $N$ grande ogni volta. Nessuno riconoscerebbe una sfera in esse. La @sec:hpri-computing dà un'eversione che si può disegnare.

::: pitfall pit:hpri-antipodal (L'interno dipende dalla dimensione)
Su $S^2$ l'applicazione $x \mapsto -x$ mette il lato rosso dentro. Su $S^1$ e su ogni $S^n$ con $n$ dispari non è così: lì $-I$ ha determinante $1$ su $\mathbb{R}^{n+1}$, e rotazioni la collegano all'identità. In queste dimensioni la sfera girata al rovescio è l'immagine speculare $x \mapsto r(x)$ per una riflessione $r$ di $\mathbb{R}^{n + 1}$ in un iperpiano. Per $S^2$ le applicazioni $-\iota$ e $r \circ \iota$ differiscono per una rotazione.
:::

::: check chk:hpri-immersions
1. Quante classi di immersioni $S^1 \to \mathbb{R}^3$ esistono a meno di omotopia regolare? Quali immersioni formali devi confrontare?
2. Nella dimostrazione della parte 2 del @thm:hpri-smale-hirsch, perché $C$ non è l'insieme dove $t \leq 1/3$ o $t \geq 2/3$?
3. Calcola $A_{1/2, x}$ dell'@eq:hpri-formal-eversion al polo nord come matrice nella base $(1, 0, 0), (0, 1, 0)$.
:::
