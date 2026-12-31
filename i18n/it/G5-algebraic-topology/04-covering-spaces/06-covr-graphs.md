---
title: Rivestimenti di grafi
source: content/G5-algebraic-topology/04-covering-spaces/06-covr-graphs.md
source_hash: "80b2ff4d"
translator: agent
reviewed_by: ""
---

A3 disegnò un grafo di Schreier per ogni sottogruppo di un gruppo libero e disse che è un rivestimento di un bouquet. Questa sezione lo dimostra. Poi la classificazione dà il teorema di Nielsen-Schreier, un test di appartenenza, un conteggio dei sottogruppi e i gruppi delle trecce.

## I grafi di Schreier sono rivestimenti

Sia $S = \{ a_1, \dots, a_k \}$ e sia $X_k = \bigvee_S S^1$ il bouquet di $k$ circonferenze della @def:svk-bouquet, con vertice $x_0$. Identifichiamo $\pi_1(X_k, x_0)$ con il gruppo libero $F_k = F(S)$. La lettera $a_i$ è la classe del laccio che percorre una volta la circonferenza $a_i$, e una parola $w$ è la classe del laccio $\varphi_w$ della @sec:svk-cells. Per $k = 2$ scriviamo $a$ e $b$ per le lettere, e $X_2$ è la figura a otto.

Sia $H$ un sottogruppo di $F_k$. Il suo grafo di Schreier $\Sigma_H$ ha un vertice per ogni classe a destra $H g$ e una freccia etichettata $a_i$ da $H g$ a $H g a_i$, come nella @sec:pres-nielsen-schreier. Lo consideriamo come un grafo topologico (@def:svk-graph) e definiamo $p \colon \Sigma_H \to X_k$ così: ogni vertice va in $x_0$ e ogni freccia etichettata $a_i$ percorre una volta la circonferenza $a_i$, nel suo verso.

::: proposition prop:covr-schreier (Grafi di Schreier come rivestimenti) {lean="none: Mathlib has no Schreier graph"}
L'applicazione $p \colon \Sigma_H \to X_k$ è un rivestimento, $\Sigma_H$ è connesso, e
$$ p_* \pi_1(\Sigma_H, H) = H . $$ {#eq:covr-schreier-subgroup}
Ogni rivestimento connesso per archi di $X_k$ è isomorfo a un grafo di Schreier $\Sigma_H$, e il numero dei suoi fogli è l'indice di $H$.
:::

::: proof
L'applicazione $p$ è continua, poiché è continua su ogni lato chiuso. Sia $U$ la stella aperta di $x_0$: i punti a distanza minore di $\frac12$ da $x_0$ lungo le circonferenze. In ogni vertice di $\Sigma_H$ esattamente una freccia di ogni etichetta parte ed esattamente una arriva, come dice A3, poiché la moltiplicazione a destra per $a_i$ è una biiezione delle classi. Quindi $p$ manda la stella aperta di ogni vertice omeomorficamente su $U$. La controimmagine $p^{-1}(U)$ è unione disgiunta di queste stelle aperte. Per un punto interno alla circonferenza $a_i$, un arco aperto della circonferenza che non contiene $x_0$ è uniformemente rivestito, con un arco aperto dentro ogni freccia etichettata $a_i$ come un foglio. Quindi $p$ è un rivestimento.

Il sollevamento del laccio $\varphi_w$ dal vertice $H$ percorre le frecce indicate dalle lettere di $w$, in avanti per $a_i$ e all'indietro per $a_i^{-1}$. Questo è il cammino di $w$ da $H$ in A3, e termina nel vertice $H w$. Quindi il grafo è connesso, e il sollevamento è un laccio esattamente quando $H w = H$, cioè quando $w \in H$. Per la @prop:covr-injective, questo dimostra l'@eq:covr-schreier-subgroup. Il bouquet è connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso, poiché è un grafo. Quindi per la @prop:covr-isomorphic un rivestimento connesso per archi con il sottogruppo $H$ è isomorfo a $\Sigma_H$, e per la @prop:covr-sheets il suo numero di fogli è l'indice di $H$.
:::

Numeriamo i vertici di un grafo di rivestimento a $n$ fogli $1, \dots, n$, con $1$ come punto base. Per ogni etichetta $a_i$, le frecce etichettate $a_i$ definiscono una permutazione $\sigma_i$ che manda l'inizio di ogni freccia nella sua fine. Viceversa, $k$ permutazioni definiscono un grafo di rivestimento, come nella dimostrazione precedente. È connesso esattamente quando $\sigma_1, \dots, \sigma_k$ generano un gruppo transitivo, e una nuova numerazione coniuga tutte le $\sigma_i$ per una permutazione.

::: corollary cor:covr-permutations (Rivestimenti finiti di un bouquet) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
Considera le $k$-uple $(\sigma_1, \dots, \sigma_k)$ di permutazioni di $\{ 1, \dots, n \}$ che generano un gruppo transitivo. A meno di coniugazione di tutte le $\sigma_i$ per una permutazione, esse corrispondono ai rivestimenti connessi a $n$ fogli di $X_k$, a meno di isomorfismo. I sottogruppi di indice $n$ in $F_k$ corrispondono alle stesse $k$-uple a meno di coniugazione per le permutazioni che fissano $1$. Un rivestimento è normale esattamente quando le permutazioni che commutano con tutte le $\sigma_i$ agiscono transitivamente.
:::

L'ultima frase vale perché le trasformazioni di rivestimento di un grafo di rivestimento sono le permutazioni dei vertici che commutano con ogni $\sigma_i$, estese freccia per freccia.

::: example ex:covr-figure-eight-covers (Rivestimenti della figura a otto)
Un rivestimento connesso a $2$ fogli della figura a otto è una coppia $(\sigma, \tau)$ di permutazioni di $\{ 1, 2 \}$, non tutte e due l'identità. Ce ne sono tre: $\sigma = (1\ 2)$ e $\tau = 1$, oppure $\sigma = 1$ e $\tau = (1\ 2)$, oppure $\sigma = \tau = (1\ 2)$. Danno i sottogruppi $\langle a^2, b, a b a^{-1} \rangle$, $\langle a, b^2, b a b^{-1} \rangle$ e $\langle a^2, a b, b^2 \rangle$ di indice $2$, nuclei delle applicazioni $F_2 \to \mathbb{Z}/2$ che contano le lettere $a$, le lettere $b$, oppure tutte le lettere, modulo $2$. Tutti e tre i rivestimenti sono normali.

La coppia $\sigma = (1\ 2)$, $\tau = (2\ 3)$ di A3 dà il rivestimento a $3$ fogli della @fig:pres-schreier-graph. Il suo sottogruppo è lo stabilizzatore di $1$, libero su $a^2$, $b$, $a b^2 a^{-1}$ e $a b a b^{-1} a^{-1}$. Solo l'identità commuta sia con $(1\ 2)$ sia con $(2\ 3)$, poiché generano $S_3$, il cui centro è banale. Quindi il gruppo di rivestimento è banale, e questo rivestimento non è normale. A meno di isomorfismo ci sono sette rivestimenti connessi a $3$ fogli (@exr:covr-seven-covers). La @fig:covr-figure-eight-covers disegna sei dei dieci rivestimenti di questo esempio.
:::

::: figure fig:covr-figure-eight-covers {fig=g5-covr-figure-eight-covers width=1.0}
Rivestimenti connessi della figura a otto, con frecce etichettate $a$ continue e frecce etichettate $b$ tratteggiate. Riga superiore: i tre rivestimenti a $2$ fogli, per le coppie $((1\ 2), 1)$, $(1, (1\ 2))$ e $((1\ 2), (1\ 2))$. Riga inferiore: tre dei sette rivestimenti a $3$ fogli, per le coppie $((1\ 2), (2\ 3))$, $((1\ 2\ 3), 1)$ e $((1\ 2\ 3), (1\ 2))$. Il vertice $1$ è pieno.
:::

## Il teorema di Nielsen-Schreier

::: corollary cor:covr-nielsen-schreier (Sottogruppi di gruppi liberi)
Ogni sottogruppo $H$ di un gruppo libero $F(S)$ è libero. Se $S$ ha $k$ elementi e $H$ ha indice $n$, allora $H$ è libero di rango $n (k - 1) + 1$.
:::

::: proof
Sia $X = \bigvee_S S^1$, così che $\pi_1(X, x_0) = F(S)$. Il bouquet è un grafo, quindi è connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso. Per il @thm:covr-classification esiste un rivestimento connesso per archi $p \colon (X_H, \tilde{x}_H) \to (X, x_0)$ con $p_* \pi_1(X_H, \tilde{x}_H) = H$. La dimostrazione della @prop:covr-schreier funziona per ogni insieme $S$, quindi $X_H$ è il grafo di Schreier di $H$, un grafo connesso. Per il @thm:svk-graph-free il suo gruppo è libero, e $p_*$ lo manda isomorficamente su $H$ (@prop:covr-injective). Se $|S| = k$ e l'indice è $n$, allora $X_H$ ha $n$ vertici, e $n k$ lati, poiché ogni vertice è l'inizio di una freccia di ogni etichetta. Per il @cor:svk-graph-rank il suo gruppo è libero di rango $n k - n + 1 = n (k - 1) + 1$.
:::

Questo è il @thm:pres-nielsen-schreier, ora anche per sottogruppi di indice infinito. Per esempio, il rivestimento del sottogruppo dei commutatori di $F_2$ è la griglia intera nel piano. Infiniti dei suoi lati stanno fuori da un albero massimale, quindi questo sottogruppo è libero di rango infinito.

## Piegatura

Sia $H = \langle w_1, \dots, w_m \rangle$ un sottogruppo di $F_k$ dato da un numero finito di parole ridotte. Una parola $w$ appartiene a $H$ e $H$ ha indice finito? Stallings rispose a tutte e due le domande con un grafo finito [@stallings1983]. Un grafo etichettato è un grafo le cui frecce portano lettere di $S$. È piegato quando da un vertice non partono mai due frecce con la stessa etichetta, e a un vertice non arrivano mai due frecce con la stessa etichetta. In un grafo piegato, una parola e un vertice determinano al più un cammino, e il cammino può interrompersi quando la freccia necessaria manca.

::: algorithm alg:covr-fold (Piegatura di Stallings)
In ingresso: parole ridotte $w_1, \dots, w_m$ in $S^{\pm 1}$. In uscita: un grafo etichettato piegato $\Gamma_H$ con un vertice base $v_0$.

1. Parti dal grafo a petali: un vertice base $v_0$, e per ogni $w_j$ un cammino chiuso da $v_0$ di lunghezza $|w_j|$ che legge $w_j$, con nuovi vertici al suo interno.
2. Finché due frecce con la stessa etichetta partono dallo stesso vertice, o arrivano allo stesso vertice, incollale in una sola freccia e incolla i loro altri estremi in un solo vertice.
3. Restituisci il grafo e $v_0$.
:::

Ogni passo abbassa il numero di frecce di uno, quindi l'algoritmo si ferma dopo meno di $|w_1| + \dots + |w_m|$ piegature. La funzione `Fold` in `examples/G5/covers/covers.go` tiene i vertici in una struttura union-find e produce lo stesso grafo.

::: proposition prop:covr-folding (Che cosa decide il grafo piegato) {lean="none: Mathlib has no folded graph"}
Sia $\Gamma_H$ il risultato dell'@alg:covr-fold, con $V$ vertici.

1. Una parola ridotta $w$ appartiene a $H$ se e solo se $w$ legge un cammino chiuso da $v_0$ in $\Gamma_H$.
2. L'indice di $H$ è finito se e solo se ogni vertice di $\Gamma_H$ è l'inizio e la fine di una freccia di ogni etichetta. Allora $\Gamma_H$ è il grafo di Schreier di $H$, e l'indice è $V$.
:::

::: proof
Per un grafo etichettato $\Gamma$ con vertice base $v_0$, sia $L(\Gamma)$ l'insieme degli elementi di $F_k$ letti da cammini chiusi da $v_0$. Nel grafo a petali, $L$ è $H$, poiché un cammino chiuso da $v_0$ percorre i petali uno dopo l'altro, in avanti o all'indietro. Una piegatura non cambia $L$. Un cammino chiuso in $\Gamma$ dà un cammino chiuso nel grafo piegato che legge la stessa parola. Viceversa, supponi che la piegatura incolli le frecce $e_1$ ed $e_2$ con etichetta $x$ che partono dallo stesso vertice, e che incolli i loro estremi $u_1$ e $u_2$. Un cammino chiuso nel grafo piegato proviene da un cammino in $\Gamma$ che può saltare da $u_1$ a $u_2$ o viceversa. Sostituisci ogni salto di questo tipo con il cammino di ritorno lungo $e_1$ e in avanti lungo $e_2$. Legge $x^{-1} x$, quindi il nuovo cammino chiuso legge una parola che si riduce allo stesso elemento. Il caso di due frecce che arrivano allo stesso vertice è analogo.

1. Quindi $L(\Gamma_H) = H$. Se $w$ legge un cammino chiuso, allora $w \in H$. Sia $w \in H$. Allora una qualche parola $u$ che si riduce a $w$ legge un cammino chiuso da $v_0$. Se $u$ contiene una lettera $x$ seguita da $x^{-1}$, il cammino percorre una freccia e poi torna indietro lungo una freccia con la stessa etichetta nello stesso vertice. Poiché $\Gamma_H$ è piegato, è la stessa freccia, quindi puoi cancellare i due passi. Lo stesso vale per $x^{-1} x$. Ogni riduzione libera di $u$ accorcia così il cammino chiuso, e alla fine la parola ridotta $w$ legge un cammino chiuso.
2. Se ogni vertice è l'inizio e la fine di una freccia di ogni etichetta, allora $\Gamma_H$ è un grafo di rivestimento per la dimostrazione della @prop:covr-schreier. Il suo sottogruppo in $v_0$ è l'insieme $L(\Gamma_H) = H$, quindi per la @prop:covr-schreier è $\Sigma_H$, con $V$ fogli. Supponi che un qualche vertice $v$ non abbia una freccia, diciamo nessuna freccia etichettata $x$ parte da $v$. Il caso di una freccia mancante che arriva a $v$ è analogo con $x^{-1}$. Prendi un cammino da $v_0$ a $v$, elimina i tratti percorsi avanti e subito indietro, e sia $u$ la sua parola. È ridotta, poiché in un grafo piegato una lettera seguita dalla sua inversa obbliga a tornare subito indietro. Scrivi $u = u' x^e$ con $e \ge 0$ il più grande possibile, e sia $v'$ la fine del cammino di $u'$. La parola $u'$ non termina con $x$. Non termina nemmeno con $x^{-1}$. Per $e \ge 1$ questo vale poiché $u$ è ridotta. Per $e = 0$, un passo indietro lungo una freccia etichettata $x$ verso $v$ richiederebbe una freccia etichettata $x$ che parte da $v$. Quindi per $d \ge 1$ la parola $u' x^d u'^{-1}$ è ridotta. Da $v'$, le frecce etichettate $x$ danno un cammino $v' = y_0, y_1, \dots, y_e = v$ che si ferma a $v$. Se $y_d = v'$ per qualche $d$ con $1 \le d \le e$, questo cammino si ripeterebbe con periodo $d$ e non si fermerebbe mai, quindi $y_d \ne v'$. Ora sia $d \ge 1$. Se $d > e$, il cammino di $u' x^d$ da $v_0$ si ferma a $v$. Se $d \le e$, esso termina in $y_d$. Allora il cammino di $u'^{-1}$ da $y_d$ non può terminare in $v_0$, poiché il cammino di $u'$ da $v_0$ termina in $v'$ e non in $y_d$. Quindi $u' x^d u'^{-1}$ non legge un cammino chiuso, e per la parte 1 non appartiene a $H$. Così le classi $H u' x^j$, $j \ge 0$, sono distinte, e l'indice è infinito.
:::

::: example ex:covr-folding (Un sottogruppo di indice due)
Sia $H = \langle a^2, b, a b a^{-1} \rangle$ in $F_2$. Il grafo a petali ha il vertice base $0$, un petalo $0 \to 1 \to 0$ per $a^2$ con tutte e due le frecce etichettate $a$, e un cappio in $0$ etichettato $b$. Ha anche un petalo $0 \to 2 \to 3 \to 0$ per $a b a^{-1}$, quindi tre frecce etichettate $a$ partono da $0$ (@fig:covr-folding). La prima piegatura incolla le frecce etichettate $a$ da $0$ a $1$ e da $0$ a $2$, quindi $2 = 1$. La seconda piegatura incolla la freccia etichettata $a$ da $0$ a $3$ con la freccia da $0$ a $1$, quindi $3 = 1$. Ora la freccia etichettata $b$ da $2$ a $3$ è un cappio in $1$, e non resta nessuna piegatura.

Ogni vertice è l'inizio e la fine di una freccia di ogni etichetta, quindi $H$ ha indice $2$. È il primo sottogruppo dell'@ex:covr-figure-eight-covers: le parole con un numero pari di lettere $a$. La parola $a^2$ legge il cammino chiuso $0 \to 1 \to 0$, quindi $a^2 \in H$. La parola $a b$ legge il cammino $0 \to 1 \to 1$, che non è chiuso, quindi $a b \notin H$. Per il @cor:covr-nielsen-schreier, $H$ è libero di rango $2 (2 - 1) + 1 = 3$.
:::

::: figure fig:covr-folding {fig=g5-covr-folding width=1.0}
Piegatura di Stallings per $H = \langle a^2, b, a b a^{-1} \rangle$, con frecce etichettate $a$ continue e frecce etichettate $b$ tratteggiate. (a) Il grafo a petali, con il vertice base $0$ pieno e tre frecce etichettate $a$ che partono da $0$. (b) Dopo la prima piegatura, $2 = 1$. (c) Dopo la seconda piegatura, $3 = 1$: il rivestimento a $2$ fogli della figura a otto con il sottogruppo $H$.
:::

## Conteggio dei sottogruppi

Sia $s_n$ il numero dei sottogruppi di indice $n$ in $F_2$, e sia $t_n$ il numero delle coppie $(\sigma, \tau)$ di permutazioni di $\{ 1, \dots, n \}$ che generano un gruppo transitivo. Hall calcolò $s_n$ nel 1949 con una ricorsione [@hall1949].

::: proposition prop:covr-hall-count (Conteggio di Hall) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
Per $n \ge 1$, $t_n = (n - 1)! \, s_n$, e
$$ s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j . $$ {#eq:covr-hall}
Quindi $s_1, \dots, s_5$ sono $1$, $3$, $13$, $71$ e $461$.
:::

::: proof
Per il @cor:covr-permutations, i sottogruppi di indice $n$ corrispondono alle coppie transitive a meno di coniugazione per le permutazioni che fissano $1$. Una permutazione $\rho$ che fissa $1$ e commuta con una coppia transitiva è l'identità. Infatti ogni punto è $1 \cdot g$ per una parola $g$ in $\sigma$ e $\tau$, e allora $\rho$ lo fissa. Quindi le $(n - 1)!$ permutazioni che fissano $1$ agiscono liberamente sulle coppie transitive, ogni orbita ha $(n - 1)!$ elementi, e $t_n = (n - 1)! \, s_n$.

Ora conta tutte le $(n!)^2$ coppie $(\sigma, \tau)$ per l'orbita di $1$ rispetto al gruppo che generano. L'orbita ha $j$ punti. Ci sono $\binom{n - 1}{j - 1}$ scelte per gli altri punti dell'orbita, $t_j$ coppie transitive sull'orbita, e $((n - j)!)^2$ coppie sugli altri punti. Quindi
$$ (n!)^2 = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j \, ((n - j)!)^2 . $$
Dividi per $(n - 1)!$ e poni $t_j = (j - 1)! \, s_j$. Il termine per $j$ diventa $(n - j)! \, s_j$, e il primo membro diventa $n \cdot n!$. Il termine per $j = n$ è $s_n$, e questo dà l'@eq:covr-hall. Per esempio $s_3 = 18 - 2! \cdot 1 - 1! \cdot 3 = 13$.
:::

Il numero $c_n$ dei rivestimenti connessi a $n$ fogli della figura a otto, a meno di isomorfismo, è il numero delle classi di coniugazione dei sottogruppi di indice $n$. Per $n = 1, \dots, 5$ esso è $1$, $3$, $7$, $26$ e $97$. Le funzioni `HallCounts` e `CoverClasses` in `examples/G5/covers/covers.go` calcolano $s_n$ con l'@eq:covr-hall e $c_n$ con una ricerca sulle coppie transitive.

::: algorithm alg:covr-hall (Ricorsione di Hall)
In ingresso: $N \ge 1$. In uscita: $s_1, \dots, s_N$.

1. Per $n = 1, \dots, N$: poni $s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j$.
2. Restituisci $s_1, \dots, s_N$.
:::

::: algorithm alg:covr-transitive (Rivestimenti a meno di isomorfismo)
In ingresso: $n \ge 1$. In uscita: $t_n$ e $c_n$.

1. Per ogni coppia $(\sigma, \tau)$ di permutazioni di $\{ 1, \dots, n \}$, verifica se l'orbita di $1$ rispetto a $\sigma$ e $\tau$ ha $n$ punti. Conta le coppie che superano il test, e ottieni $t_n$.
2. Per ogni coppia transitiva, calcola le sue coniugate $(\rho^{-1} \sigma \rho, \rho^{-1} \tau \rho)$ per tutti gli $\rho$, e conserva la coppia solo se è la minore delle sue coniugate in un ordine fissato. Conta le coppie conservate, e ottieni $c_n$.
:::

Il test `TestHall` verifica che l'@alg:covr-hall e il primo passo dell'@alg:covr-transitive concordano, con $t_n = (n - 1)! \, s_n$, per $n \le 5$.

## Gruppi delle trecce

Sia $n \ge 2$, e sia $\mathrm{Conf}_n$ l'insieme delle $n$-uple $(z_1, \dots, z_n)$ di numeri complessi distinti, un sottoinsieme aperto di $\mathbb{C}^n$. Il gruppo simmetrico $S_n$ vi agisce permutando le componenti. L'azione è libera, poiché le componenti sono distinte, e $\mathrm{Conf}_n$ è di Hausdorff, quindi è un'azione di tipo rivestimento per il @lem:covr-finite-free. Lo spazio delle orbite $\mathrm{UConf}_n = \mathrm{Conf}_n / S_n$ è lo spazio degli insiemi di $n$ punti nel piano. Il gruppo delle trecce è
$$ B_n = \pi_1(\mathrm{UConf}_n) , $$ {#eq:covr-braid-group}
e il gruppo delle trecce pure è $P_n = \pi_1(\mathrm{Conf}_n)$. Un laccio in $\mathrm{UConf}_n$ muove $n$ punti nel piano e riporta l'insieme in sé. Disegna il grafo del moto in $\mathbb{C} \times I$: i $n$ punti tracciano $n$ fili che non si incontrano mai, come nelle trecce di A3.

::: proposition prop:covr-braids (Trecce e permutazioni) {lean="none: Mathlib has no braid group"}
Il rivestimento $q \colon \mathrm{Conf}_n \to \mathrm{UConf}_n$ è normale con $n!$ fogli, ed esiste un omomorfismo suriettivo $B_n \to S_n$ con nucleo $q_* P_n \cong P_n$.
:::

::: proof
Lo spazio $\mathrm{Conf}_n$ è connesso per archi: due suoi punti sono uniti da un cammino che muove una componente alla volta attorno alle altre. È localmente connesso per archi, come sottoinsieme aperto di $\mathbb{C}^n$. Per il @thm:covr-orbit, $q$ è normale con gruppo di rivestimento $S_n$, e $S_n \cong B_n / q_* P_n$. L'applicazione $q_*$ è iniettiva per la @prop:covr-injective.
:::

L'omomorfismo manda una treccia nella permutazione dei suoi fili. Per $n = 2$, l'applicazione $(z_1, z_2) \mapsto (z_1 + z_2, (z_1 - z_2)^2)$ dà $\mathrm{UConf}_2 \cong \mathbb{C} \times (\mathbb{C} \setminus \{ 0 \})$, quindi $B_2 \cong \mathbb{Z}$ e $q_* P_2 = 2 \mathbb{Z}$. Per $n = 3$, la presentazione di Artin @eq:pres-braid-group vale, ma la sua dimostrazione richiede strumenti più potenti [@artin1925].

::: check chk:covr-graphs
1. Disegna il grafo di rivestimento della figura a otto per $\sigma = (1\ 2\ 3)$ e $\tau = (1\ 2)$, e trova il cammino della parola $a b a$ dal vertice $1$. La parola $a b a$ appartiene al sottogruppo in $1$?
2. Piega il grafo a petali di $H = \langle a b, b a \rangle$. La parola $a^2$ appartiene a $H$? L'indice di $H$ è finito?
3. Usa l'@eq:covr-hall per calcolare $t_4$, il numero delle coppie transitive di permutazioni di quattro punti.
:::
