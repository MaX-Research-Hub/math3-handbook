---
title: Relazioni e soluzioni formali
source: content/G9-differential-topology/11-immersions-h-principle/03-hpri-relations.md
source_hash: "a310036d"
translator: agent
reviewed_by: ""
---

Essere un'immersione è una condizione sulle derivate prime di un'applicazione. Che cosa possiamo dire di altre condizioni di questo tipo? Questa sezione le raccoglie in un unico linguaggio e mostra che il passaggio dalle soluzioni formali a quelle vere a volte funziona e a volte non funziona.

## Una condizione come insieme di getti

Un punto di $J^1(M, N)$ è una terna $(x, y, L)$ con $x \in M$, $y \in N$ e un'applicazione lineare $L \colon T_xM \to T_yN$ (@def:trnv-jet). Un'applicazione liscia $f \colon M \to N$ dà i punti $j^1f(x) = (x, f(x), df_x)$.

::: definition def:hpri-relation (Relazioni del primo ordine) {lean="none: Mathlib has no manifold of jets, so it has no relations as sets of jets"}
Una **relazione differenziale parziale** del primo ordine per le applicazioni da $M$ a $N$ è un sottoinsieme $\mathcal{R} \subseteq J^1(M, N)$. Una *soluzione* di $\mathcal{R}$ è un'applicazione liscia $f$ tale che $j^1f(x) \in \mathcal{R}$ per ogni $x \in M$.

Una *soluzione formale* di $\mathcal{R}$ è una coppia $F = (f, A)$ formata da un'applicazione liscia $f \colon M \to N$ e un omomorfismo liscio di fibrati $A \colon TM \to TN$ su $f$, con $(x, f(x), A_x) \in \mathcal{R}$ per ogni $x \in M$. Chiamiamo $f$ l'*applicazione di base* di $F$. La coppia $F$ è *olonoma* in $x$ se $A_x = df_x$. Un'*omotopia di soluzioni formali* è una famiglia $(f_t, A_t)$ di soluzioni formali che dipende in modo liscio da $(x, t)$.
:::

Una soluzione formale che è olonoma in ogni punto coincide con una soluzione. La relazione è *aperta* se $\mathcal{R}$ è un sottoinsieme aperto di $J^1(M, N)$.

Alcune relazioni hanno un nome. Per la relazione delle immersioni $\mathcal{R}_{\mathrm{imm}}$ l'applicazione $L$ è iniettiva, e le sue soluzioni formali sono le immersioni formali. Per le submersioni $L$ è suriettiva. Per le funzioni $f \colon M \to \mathbb{R}$ senza punti critici $L \neq 0$. Queste tre relazioni sono aperte. Se $M$ e $N$ hanno [[riemannian-metric|metriche riemanniane]], anche la condizione $|L(v)| < |v|$ per ogni $v \neq 0$ è aperta, e le sue soluzioni sono le applicazioni *corte*. La condizione $|L(v)| = |v|$ non è aperta. Le sue soluzioni sono le applicazioni che conservano la lunghezza di ogni curva.

::: definition def:hpri-h-principle (L'h-principio) {lean="none: Mathlib has no jets and no statement on homotopies of formal solutions"}
La relazione $\mathcal{R}$ soddisfa l'**h-principio** se ogni soluzione formale di $\mathcal{R}$ può essere collegata a una olonoma con un'omotopia di soluzioni formali.

- Vale *vicino all'applicazione di base* se per ogni soluzione formale $(f, A)$ e ogni funzione continua $\delta \colon M \to (0, \infty)$ le applicazioni di base $f_t$ di un'omotopia di questo tipo possono essere scelte con $|f_t(x) - f(x)| < \delta(x)$. Qui $N$ è una sottovarietà di un certo $\mathbb{R}^K$ e chiusa come sottoinsieme.
- Vale *relativamente a insiemi chiusi* se l'omotopia può essere scelta costante vicino a un insieme chiuso $C \subseteq M$, per ogni soluzione formale che è olonoma in tutti i punti di un intorno di $C$.
- Vale *con parametri* se quanto segue è vero per ogni varietà $P$. Sia $F_p$, $p \in P$, una famiglia di soluzioni formali liscia in $(p, x)$. Allora esistono omotopie $F_{p,t}$, lisce in $(p, x, t)$, da $F_{p,0} = F_p$ a olonome $F_{p,1}$. Nella forma relativa $C$ è un sottoinsieme chiuso di $P \times M$.
:::

La lettera h sta per omotopia. Il principio riduce una questione sulle derivate a una questione sulle applicazioni continue. Per i parametri $P = \mathbb{R}$ dice quando due soluzioni possono essere collegate attraverso soluzioni, come mostra la @sec:hpri-immersions.

## Due relazioni per cui vale

::: example ex:hpri-line (Funzioni sulla retta con $f' \neq 0$)
Una soluzione formale è una coppia $(f, a)$ di funzioni lisce su $\mathbb{R}$, dove $a$ non si annulla. Poni $g(x) = f(0) + \int_0^x a(s) \, ds$. Allora $g' = a$, quindi $(g, a)$ è olonoma. L'omotopia $\bigl( (1 - t) f + t g, \ a \bigr)$ collega $(f, a)$ a essa. Quindi l'h-principio vale. La formula funziona anche con parametri. Invece non vale vicino all'applicazione di base. Prendi $f(x) = x^2$ e $a = 1$. Ogni soluzione è monotona, quindi nessuna soluzione resta a distanza $1$ da $f$.
:::

::: example ex:hpri-circle-plane (Immersioni della circonferenza nel piano)
Un'immersione formale di $S^1$ in $\mathbb{C}$ è una coppia $(f, a)$ di funzioni lisce $S^1 \to \mathbb{C}$, dove $a$ non si annulla. Sia $k$ il grado del laccio $a/|a|$. Prendi una curva chiusa regolare $c$ con $\operatorname{tn}(c) = k$ (@ex:hpri-turning). Scrivi $a = |a| e^{i\alpha}$ e $c' = |c'| e^{iu}$ con angoli che crescono tutti e due di $2\pi k$ lungo un periodo. Allora $(1 - t)\alpha + tu$ cresce anch'esso di $2\pi k$. Quindi
$$ f_t = (1 - t) f + t c, \qquad a_t = |a|^{1 - t} |c'|^t e^{i((1 - t)\alpha + tu)} $$
è un'omotopia di immersioni formali da $(f, a)$ a quella olonoma $(c, c')$. L'h-principio vale.

Due immersioni formali $(f_0, a_0)$ e $(f_1, a_1)$ sono omotope esattamente quando i due gradi coincidono, dalla stessa formula e dal @lem:fgrp-degree-homotopy. Quindi il @thm:hpri-whitney-graustein dice: due immersioni della circonferenza nel piano sono regolarmente omotope se e solo se i loro differenziali sono omotopi come immersioni formali.
:::

## Una relazione per cui non vale

::: example ex:hpri-circle-functions (Funzioni sulla circonferenza con $f' \neq 0$)
Sia $M = S^1$ e $N = \mathbb{R}$, con la relazione $f' \neq 0$. La coppia $(0, 1)$ di funzioni costanti è una soluzione formale. Invece non esiste nessuna soluzione, perché una funzione liscia sulla circonferenza ha un massimo, e lì $f' = 0$. L'h-principio non vale.

La differenza rispetto all'@ex:hpri-circle-plane sta nell'insieme delle derivate ammesse. Nel piano è $\mathbb{C} \setminus \{0\}$. Un laccio in questo insieme può avere media $0$, mentre la derivata di una funzione sulla circonferenza deve avere media $0$. Nell'esempio presente è $\mathbb{R} \setminus \{0\}$. Un laccio in questo insieme sta da una sola parte di $0$, quindi la sua media non è $0$. Le sezioni seguenti trasformano questa osservazione in un teorema.
:::

::: pitfall pit:hpri-principle (L'h-principio non dice che esistono soluzioni)
Dice che esistono soluzioni se esistono soluzioni formali. Può non esserci nessuna soluzione formale. Un'immersione di $S^2$ in $\mathbb{R}^2$ richiede isomorfismi $T_xS^2 \to \mathbb{R}^2$ che dipendano in modo liscio da $x$, e questi isomorfismi renderebbero $TS^2$ banale. Non è banale (@thm:vbd-ts2-nontrivial).
:::

## Le soluzioni formali continue bastano

Le omotopie spesso provengono dalla topologia, e allora sono soltanto continue. Per le relazioni aperte questo non crea problemi.

::: lemma lem:hpri-smoothing (Soluzioni formali lisce) {lean="none: Mathlib has no jets and no approximation theorem for maps into a manifold"}
Sia $\mathcal{R} \subseteq J^1(M, N)$ aperto.

1. Sia $(f, A)$ una coppia formata da un'applicazione continua e un omomorfismo continuo di fibrati a valori in $\mathcal{R}$. Supponi che sia liscia vicino a un insieme chiuso $C \subseteq M$. Allora può essere collegata a una soluzione formale liscia attraverso coppie continue a valori in $\mathcal{R}$. Questa omotopia può essere scelta costante vicino a $C$, e con $|f_t - f| < \delta$ per una data funzione continua $\delta \colon M \to (0, \infty)$.
2. Se due soluzioni formali possono essere collegate con un'omotopia continua a valori in $\mathcal{R}$, allora possono essere collegate con un'omotopia di soluzioni formali come nella @def:hpri-relation.
:::

::: proof
*Piano.* Scrivi $A$ come una matrice, così che $(f, A)$ diventi un'applicazione in una varietà. Approssimiamo questa applicazione e riportiamo il risultato alle applicazioni tra spazi tangenti.

1. Per il @thm:msrd-whitney possiamo prendere $M \subseteq \mathbb{R}^k$ e $N \subseteq \mathbb{R}^K$ come sottovarietà chiuse come sottoinsiemi. Sia $\pi_x$ la proiezione ortogonale $\mathbb{R}^k \to T_xM$, e $\kappa_y$ quella di $\mathbb{R}^K$ su $T_yN$. Dipendono in modo liscio da $x$ e $y$. Sia $E$ lo spazio delle applicazioni lineari $\mathbb{R}^k \to \mathbb{R}^K$. La coppia $(f, A)$ dà l'applicazione continua
$$ \Psi \colon M \to N \times E, \qquad \Psi(x) = (f(x), A_x \circ \pi_x) , $$
che è liscia vicino a $C$. Per $(x, y, B) \in M \times N \times E$ sia $r(x, y, B) = \bigl( x, y, \kappa_y \circ B|_{T_xM} \bigr) \in J^1(M, N)$. L'applicazione $r$ è liscia, e $r(x, \Psi(x)) = (x, f(x), A_x)$. Quindi l'insieme aperto $r^{-1}(\mathcal{R})$ contiene il grafico di $\Psi$. Ogni punto di $M$ ha un intorno $V_i$ e un numero $c_i > 0$ tali che $(x, z) \in r^{-1}(\mathcal{R})$ se $x \in V_i$ e $|z - \Psi(x)| < c_i$. Possiamo anche prendere $c_i \leq \delta$ su $V_i$. Per il @lem:trnv-small-function esiste una funzione continua $\eta \colon M \to (0, \infty)$ con $\eta \leq \delta$ tale che $(x, z) \in r^{-1}(\mathcal{R})$ per ogni $z \in N \times E$ con $|z - \Psi(x)| < \eta(x)$. Applica ora il @thm:trnv-whitney-approximation a $\Psi$, con la funzione $\eta$ e l'insieme chiuso $C$. Dà un'omotopia $\Psi_t$ da $\Psi$ a un'applicazione liscia, costante vicino a $C$. I getti $r(x, \Psi_t(x))$ stanno in $\mathcal{R}$, e formano l'omotopia che cerchiamo.

2. Sia $(f_t, A_t)$ l'omotopia continua. Come nel @cor:trnv-smooth-homotopy la rendiamo costante per $t \leq 1/3$ e per $t \geq 2/3$, e la prolunghiamo a tutto $t \in \mathbb{R}$. Considera la varietà $M \times \mathbb{R}$ e la relazione $\mathcal{R}'$ di tutti i $((x, t), y, L)$ con $(x, y, L|_{T_xM}) \in \mathcal{R}$. È aperta. Le applicazioni $f_t(x)$, insieme ad $A_t$ su $T_xM$ e $0$ nella direzione di $t$, hanno valori in $\mathcal{R}'$. Sono lisce vicino all'insieme chiuso dove $t \leq 0$ oppure $t \geq 1$. La parte 1 dà una coppia liscia a valori in $\mathcal{R}'$ con gli stessi estremi. Le sue restrizioni a $T_xM$ sono l'omotopia che cerchiamo.
:::

::: check chk:hpri-relations
1. Scrivi la relazione «$f \colon \mathbb{R}^2 \to \mathbb{R}$ è crescente nella prima variabile» come insieme di getti. È aperta? L'h-principio vale?
2. Dai una soluzione formale della relazione delle submersioni $S^2 \to \mathbb{R}$, oppure spiega perché non ne esiste nessuna.
3. Quale passo della parte 1 del @lem:hpri-smoothing non funziona per la relazione $|L(v)| = |v|$?
:::
