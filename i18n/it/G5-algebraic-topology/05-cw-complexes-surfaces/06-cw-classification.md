---
title: La classificazione delle superfici
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/06-cw-classification.md
source_hash: "d374b321"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che ogni superficie chiusa è una sfera, una somma connessa di tori o una somma connessa di piani proiettivi, e che due di queste superfici non sono mai omeomorfe. La dimostrazione ha tre parti. Il teorema di Radó, che enunciamo senza dimostrazione, taglia la superficie in triangoli. I triangoli si incollano in un solo poligono. Poi tagliare e incollare porta la parola del poligono a una forma normale.

## Triangolazioni

::: theorem thm:cw-rado (Teorema di Radó) {lean="none: the proof needs the Schoenflies theorem, which Mathlib does not have"}
Ogni superficie chiusa $S$ è omeomorfa alla superficie $X_W$ di una famiglia $W$ di parole di lunghezza $3$.
:::

La famiglia $W$ è una *triangolazione* di $S$: la superficie è tagliata in un numero finito di triangoli, e ogni lato di un triangolo è incollato a esattamente un altro lato. Radó dimostrò il teorema nel 1925 [@rado1925]. La dimostrazione è lunga e si basa sul teorema di Schoenflies: una curva chiusa semplice nel piano delimita un disco chiuso. Moise dà una dimostrazione completa [@moise1977], e Thomassen ne dà una più breve con la teoria dei grafi [@thomassen1992]. Tutte le superfici di questo volume hanno parole esplicite, quindi per esse non serve mai il teorema.

Il quadrato $a b a^{-1} b^{-1}$ tagliato lungo una diagonale è già una famiglia di due triangoli, con un vertice. Le triangolazioni di Radó sono più rigide: due lati diversi hanno coppie di estremi diverse, e due triangoli diversi hanno insiemi di vertici diversi. La @fig:cw-triangulation mostra una triangolazione di questo tipo del toro con solo $7$ vertici. Ha $V - E + F = 7 - 21 + 14 = 0$, il valore del quadrato del toro. Ognuna delle $\binom{7}{2} = 21$ coppie di vertici è un lato. Infatti nessuna triangolazione rigida del toro ha meno vertici. Con $\chi = 0$, che il @cor:cw-distinct-surfaces rende un invariante, e $3F = 2E$, ottieni $E = 3V$, e $E \le \binom{V}{2}$ impone $V \ge 7$.

::: figure fig:cw-triangulation {fig=g5-cw-triangulation width=0.6}
Una triangolazione del toro con $7$ vertici, $21$ lati e $14$ triangoli, disegnata sul quadrato $a b a^{-1} b^{-1}$. I vertici sono $0, 1, \ldots, 6$, e i triangoli sono $\{ i, i + 1, i + 3 \}$ e $\{ i, i + 2, i + 3 \}$ per $i$ modulo $7$. Ogni coppia di vertici è unita da un lato.
:::

::: lemma lem:cw-one-polygon (Un solo poligono) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Sia $W$ una famiglia di parole la cui superficie $X_W$ è connessa. Allora l'incollaggio dà una sola parola $w$ con $X_w \cong X_W$ e $\chi(w) = \chi(W)$.
:::

::: proof
Sia $W$ composta da $F \ge 2$ parole. Supponi che nessuna lettera compaia in due parole diverse. Allora i poligoni di una parola formano un insieme che l'incollaggio non unisce mai agli altri. Così $X_W$ è unione disgiunta di due insiemi chiusi non vuoti, le immagini delle due parti, e questo contraddice la connessione. Quindi qualche lettera $u$ compare in due parole. Sostituiscine una con la sua inversa, se serve, in modo che le parole siano $u X$ e $u^{-1} Y$ a meno di una rotazione ciclica. Incollale per la parte 1 del @lem:cw-cut-paste. Questo mantiene $\chi$ e abbassa $F$ di uno. Dopo $F - 1$ passi c'è una sola parola.
:::

## Leggere una parola

Due numeri di una parola ne determinano la superficie: la caratteristica di Eulero e il tipo. Il primo passo è calcolarli.

::: algorithm alg:cw-word (Leggere una parola)
1. In ingresso: una parola $w$ di lunghezza $k$ in cui ogni lettera compare due volte
2. numera i vertici $v_0, \ldots, v_{k-1}$, in modo che il lato $i$ vada da $v_i$ a $v_{i+1}$, con indici modulo $k$
3. La freccia del lato $i$ parte da $v_i$ se il suo esponente è $+1$, e da $v_{i+1}$ se è $-1$
4. per ogni lettera con i lati $i$ e $j$, unisci i due inizi delle frecce e le due fini, in una struttura union-find
5. Sia $V$ il numero delle classi, $E = k/2$ e $\chi = V - E + 1$
6. La parola è orientabile se nessuna lettera compare due volte con lo stesso esponente
7. restituisci $V$, $\chi$, il tipo e il nome: $S^2$ per $\chi = 2$, $M_g$ con $g = (2 - \chi)/2$, oppure $N_h$ con $h = 2 - \chi$
:::

Le funzioni `Classes`, `Euler`, `Orientable` e `Classify` in `examples/G5/surfaces/surfaces.go` seguono l'algoritmo. I loro test controllano le parole della @sec:cw-surfaces: $a b a^{-1} b^{-1}$ è il toro con $\chi = 0$, $a b a b$ è $\mathbb{R}P^2$ con $\chi = 1$, e $a b a b^{-1}$ e $a a b b$ sono la bottiglia di Klein con $\chi = 0$. L'ultimo passo dell'algoritmo, il nome, è giustificato dal teorema seguente.

## Le mosse

La dimostrazione riduce una parola con quattro mosse. Il @lem:cw-twisted ha dato la prima. Le altre tre seguono.

::: lemma lem:cw-moves (Mosse su una parola) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Siano $A$, $P$, $Q$, $R$, $S$, $U$, $U_1$, $U_2$ sottoparole, e siano $c$ e $d$ lettere nuove.

1. Cancellazione: se $A$ non è vuota, allora $X_{x x^{-1} A} \cong X_A$.
2. Manico: $X_{a P b Q a^{-1} R b^{-1} S} \cong X_{c d c^{-1} d^{-1} R Q P S}$.
3. Mossa al vertice: sia la parola $a b U$, con $a$ e $b$ lettere diverse, in modo che l'altro lato di $a$ stia in $U$. Se $U = U_1 a^{-1} U_2$, allora $X_{a b U} \cong X_{b c^{-1} U_2 c U_1}$. Se $U = U_1 a U_2$, allora $X_{a b U} \cong X_{U_2 c U_1 c b^{-1}}$.
:::

::: proof
Per la parte 1, prendi il poligono come il semidisco superiore chiuso $H = \{ z \in \mathbb{C} : |z| \le 1, \ \operatorname{Im} z \ge 0 \}$. Metti $x$ sul segmento da $-1$ a $0$ e $x^{-1}$ sul segmento da $0$ a $1$, in modo che tutte e due le frecce puntino a $0$. L'incollaggio della coppia identifica $-s$ con $s$. Metti i lati di $A$ sulla semicirconferenza. L'applicazione $z \mapsto z^2$ manda $H$ sul disco unitario chiuso $D^2$, e incolla esattamente $-s$ con $s$. Quindi, come nel @lem:cw-recognize, $H$ con la coppia incollata è il disco $D^2$, la cui circonferenza di bordo è la semicirconferenza con i suoi due estremi uniti. I due estremi $-1$ e $1$ sono incollati anche in $X_{x x^{-1} A}$, come inizi delle due frecce. Quindi tutte e due le superfici sono $D^2$ con il bordo incollato secondo la parola $A$.

Per la parte 2, taglia lungo un arco $c$ dall'inizio di $a$ alla fine di $a^{-1}$. I pezzi sono $a P b Q a^{-1} c^{-1}$ e $c R b^{-1} S$. Incollali lungo $b$, e ottieni $Q a^{-1} c^{-1} a P S c R$. Ora taglia lungo un arco $d$ dall'inizio di $c^{-1}$ alla fine di $S$. I pezzi sono $c^{-1} a P S d^{-1}$ e $d c R Q a^{-1}$. Incollali lungo $a$, e ottieni $P S d^{-1} c^{-1} d c R Q$. Una rotazione ciclica e il cambio di nome di $d^{-1}$ in $c$ e di $c^{-1}$ in $d$ danno la tesi.

Per la parte 3, taglia lungo un arco $c$ dall'inizio di $a$ alla fine di $b$. I pezzi sono il triangolo $a b c^{-1}$ e $c U$. Nel primo caso incollali lungo $a$: le parole $a \, b c^{-1}$ e $a^{-1} U_2 c U_1$ danno $b c^{-1} U_2 c U_1$. Nel secondo caso sostituisci il triangolo con la sua inversa $c b^{-1} a^{-1}$ e incolla lungo $a$: le parole $a \, U_2 c U_1$ e $a^{-1} c b^{-1}$ danno $U_2 c U_1 c b^{-1}$.
:::

Le mosse mantengono $\chi$, poiché tagliare e incollare la mantengono. Una cancellazione rimuove una lettera e una classe di vertici, la classe dell'angolo tra $x$ e $x^{-1}$. Le mosse mantengono anche il tipo. Una cancellazione rimuove una coppia dritta. Una mossa del manico sostituisce le coppie dritte $a$ e $b$ con le coppie dritte $c$ e $d$, e mantiene gli esponenti di tutte le altre lettere. La prima mossa al vertice sostituisce la coppia dritta $a$ con la coppia dritta $c$. La seconda parte dalla coppia attorta $a$ e finisce con la coppia attorta $c$, quindi la parola non è orientabile né prima né dopo. La mossa attorta del @lem:cw-twisted ha una coppia attorta prima e dopo.

La mossa al vertice cambia gli angoli. Sia $v$ il vertice tra $a$ e $b$, nella classe $C$, e sia $v'$ il vertice dopo $b$, in una classe $C' \neq C$. L'angolo in $v$ va con il triangolo, e l'incollaggio lo fonde con l'angolo nell'altro estremo dell'altro lato $a$, che sta anch'esso in $C$. Il triangolo porta un nuovo angolo in $v'$ dentro il poligono. Quindi la classe $C$ perde un angolo, la classe $C'$ ne guadagna uno, e le altre classi mantengono i loro.

## La forma normale

::: theorem thm:cw-classification (Classificazione delle superfici) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Sia $w$ una parola di un poligono. Allora $X_w$ è omeomorfa a esattamente una delle superfici $S^2$, $M_g$ per $g \ge 1$, e $N_h$ per $h \ge 1$. Se $w$ è orientabile, è $S^2$ per $\chi(w) = 2$ e $M_g$ per $\chi(w) = 2 - 2g$. Se $w$ non è orientabile, è $N_h$ per $\chi(w) = 2 - h$.
:::

::: proof
Modifichiamo $w$ con le mosse del @lem:cw-moves e del @lem:cw-twisted. Mantengono la superficie, il tipo e $\chi$. Quindi basta arrivare a una parola dell'elenco.

Passo 1. Cancella le coppie di vicini, anche tra la fine e l'inizio della parola, $x x^{-1}$, finché la parola ha lunghezza almeno $4$. Se la parola diventa $x x^{-1}$, allora $X_w \cong S^2$, e ci fermiamo.

Passo 2. Sia $V \ge 2$. Una classe di vertici con un solo angolo $v$ significa che i due lati in $v$ sono $x$ e $x^{-1}$. Infatti per la dimostrazione della @prop:cw-word-surface, il lato che arriva in $v$ è incollato al lato che parte da $v$, con $v$ che va a $v$. Quindi per il passo 1 ogni classe ha almeno due angoli. Scegli una classe $C$ che non contiene tutti i vertici. Qualche vertice $v$ di $C$ è seguito da un vertice $v'$ fuori da $C$. Siano $a$ e $b$ i lati prima e dopo $v$. Sono lettere diverse: $a = b^{-1}$ permetterebbe una cancellazione, e $a = b$ metterebbe $v$ e $v'$ in un'unica classe. Applica una mossa al vertice. La classe $C$ perde un angolo, quindi dopo un numero finito di mosse ne ha uno, e una cancellazione lo rimuove. Se la parola è o diventa $x x^{-1}$, allora $X_w \cong S^2$, e ci fermiamo, come nel passo 1. Altrimenti $V$ cala di uno. Ripeti finché $V = 1$. Allora nessuna cancellazione è possibile, poiché richiederebbe una classe con un solo angolo.

Passo 3. Sia $x$ una coppia attorta i cui due lati non sono vicini. Applica il @lem:cw-twisted. Crea il blocco $y y$, e ogni blocco precedente $z z$ sta dentro $A$ o dentro $B$, quindi resta un blocco, forse come $z^{-1} z^{-1}$. La mossa mantiene $\chi$ ed $E$, quindi $V$ resta $1$. Ripeti finché tutte le coppie attorte sono blocchi.

Passo 4. Sia $a$ una coppia dritta che non fa parte di un blocco $c d c^{-1} d^{-1}$. Scrivi la parola come $a P a^{-1} Q$. Qualche coppia dritta $b$ fuori dai blocchi ha un lato in $P$ e uno in $Q$. Altrimenti, ogni lettera di $P$ ha tutti e due i lati in $P$, poiché i blocchi non contengono mai $a$. Allora i vertici dalla fine di $a$ all'inizio di $a^{-1}$ sono incollati solo tra loro, per i lati di $P$ e per la coppia $a$. Quindi formano una classe senza l'inizio di $a$, contro $V = 1$. Applica la mossa del manico a $a$ e $b$. Crea un blocco $c d c^{-1} d^{-1}$, e i blocchi precedenti stanno in $P$, $Q$, $R$ o $S$, quindi restano blocchi. Ripeti finché tutte le coppie sono in blocchi.

Passo 5. Ora la parola è un elenco ciclico di blocchi $x x$ e $c d c^{-1} d^{-1}$. Se compaiono tutti e due i tipi, allora qualche blocco attorto sta accanto a un blocco del secondo tipo. Sostituisci la parola con la sua inversa se serve, in modo che la parola sia $x x a b a^{-1} b^{-1} R$ a meno di una rotazione ciclica. Le quattro mosse della dimostrazione della @prop:cw-three-crosscaps danno una parola con tre blocchi attorti e $R$ o $R^{-1}$, di nuovo un elenco di blocchi. Quindi il numero di blocchi del secondo tipo cala di uno. Ripeti finché resta un solo tipo.

Ora la parola è un elenco di $g$ blocchi $c d c^{-1} d^{-1}$, che è $M_g$ dopo un cambio di nomi, oppure un elenco di $h$ blocchi $x x$, che è $N_h$. Il valore $\chi = 2 - 2g$ o $\chi = 2 - h$ fissa $g$ o $h$. Infine, due superfici diverse dell'elenco non sono mai omeomorfe, per il @cor:svk-abelianization-distinguishes.
:::

La @fig:cw-surface-list disegna le prime superfici dell'elenco.

::: figure fig:cw-surface-list {fig=g5-cw-surface-list width=1}
Le superfici dell'elenco. (a) La sfera $S^2$, parola $a a^{-1}$. (b) Il toro $M_1$, parola $a b a^{-1} b^{-1}$. (c) La superficie $M_2$ di genere $2$. (d) Il piano proiettivo $N_1$, parola $a a$, disegnato come un disco con punti antipodali del bordo incollati. (e) La bottiglia di Klein $N_2$, parola $a b a b^{-1}$, disegnata come un tubo che passa attraverso se stesso, cosa che in $\mathbb{R}^3$ non si può evitare.
:::

La dimostrazione è un algoritmo, che `NormalForm` in `examples/G5/surfaces/surfaces.go` esegue.

::: algorithm alg:cw-normal-form (Forma normale di una parola)
1. In ingresso: una parola $w$ di un poligono
2. finché esiste una coppia di vicini $x x^{-1}$ e la lunghezza è almeno $4$, cancellala
3. se la lunghezza è $2$ e la parola è $x x^{-1}$, restituisci $S^2$
4. finché $V \ge 2$, applica una mossa al vertice a un angolo di una classe con il minor numero di angoli, e cancella ancora
5. finché una coppia attorta non è un blocco, applica la mossa attorta
6. finché una coppia dritta non sta in un blocco, applica la mossa del manico con una coppia che si incrocia con lei
7. finché un blocco attorto sta accanto a un blocco manico, sostituiscili con tre blocchi attorti
8. restituisci la parola, con le lettere rinominate, come $a_1 b_1 a_1^{-1} b_1^{-1} \cdots$ o come $a_1 a_1 a_2 a_2 \cdots$
:::

I test eseguono l'algoritmo su tutte le $1680$ parole con $4$ coppie le cui lettere compaiono per la prima volta in ordine alfabetico con esponente $+1$. Controllano che ogni risultato abbia la forma normale, e che ogni passo mantenga il nome dell'@alg:cw-word. Per esempio, l'esagono $a b c b a c$ è $N_3$. In esso tutte e tre le coppie sono attorte, e il passo 5 lo trasforma in $x x y y z z$.

Ogni passo abbassa una misura. Le mosse al vertice abbassano il numero di angoli nella classe scelta, le mosse attorte e del manico alzano il numero di blocchi, e il passo 7 abbassa il numero di blocchi manico. Quindi l'algoritmo si ferma.

## Le superfici sono diverse

Con il teorema di Radó, il @thm:cw-classification dà il **teorema di classificazione delle superfici**, il @cor:cw-distinct-surfaces qui sotto. Trasforma il tipo e la caratteristica di Eulero in proprietà della superficie, non della parola.

::: proposition prop:cw-surface-groups (I gruppi delle superfici) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Sia $w$ una parola di un poligono. Il gruppo $\pi_1(X_w)$ ha una presentazione con $2 - \chi(w)$ generatori e una relazione. La sua abelianizzazione è $\mathbb{Z}^{2 - \chi(w)}$ se $w$ è orientabile, e $\mathbb{Z}^{1 - \chi(w)} \oplus \mathbb{Z}/2$ se non lo è.
:::

::: proof
Per la @prop:cw-word-surface, $X_w$ è un complesso CW con $V$ vertici, $E$ lati e una $2$-cella. Un albero massimale dello $1$-scheletro ha $V - 1$ lati. Quindi la @prop:cw-presentation dà $E - V + 1 = 2 - \chi(w)$ generatori e una relazione. Per l'abelianizzazione, il @thm:cw-classification identifica $X_w$ con $S^2$, $M_g$ o $N_h$. Per il @cor:svk-abelianization-distinguishes le abelianizzazioni sono $0$, $\mathbb{Z}^{2g}$ e $\mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$. Con $\chi = 2$, $2 - 2g$ e $2 - h$ questi sono i gruppi dell'enunciato.
:::

::: corollary cor:cw-distinct-surfaces (Le superfici chiuse sono determinate da due invarianti) {lean="none: the proof needs the classification of surfaces, which this library has not stated yet"}
Ogni superficie chiusa $S$ è omeomorfa a esattamente una tra $S^2$, $M_g$ e $N_h$. Per due superfici chiuse $S$ e $S'$ sono equivalenti:

1. $S$ e $S'$ sono omeomorfe.
2. $S$ e $S'$ hanno lo stesso tipo omotopico.
3. $\pi_1(S)$ e $\pi_1(S')$ hanno abelianizzazioni isomorfe.
4. Le parole di $S$ e $S'$ hanno lo stesso tipo e la stessa caratteristica di Eulero.
:::

::: proof
Per il @thm:cw-rado e il @lem:cw-one-polygon, $S$ è omeomorfa a $X_w$ per una parola $w$, e il @thm:cw-classification la colloca nell'elenco. Gli spazi omeomorfi hanno lo stesso tipo omotopico, quindi 1 implica 2, e 2 implica 3 per il @thm:fgrp-homotopy-invariance. Per la @prop:cw-surface-groups l'abelianizzazione dà il tipo, dalla parte di torsione, e $\chi$, dal rango. Quindi 3 implica 4. Per il @thm:cw-classification il tipo e $\chi$ danno il nome nell'elenco, quindi 4 implica 1.
:::

Quindi la caratteristica di Eulero $\chi(S)$ di una superficie chiusa è ben definita: ogni parola, e ogni triangolazione, di $S$ dà lo stesso numero. Una superficie chiusa si dice *orientabile* se è omeomorfa a $S^2$ o a qualche $M_g$. Per $S \cong M_g$ il numero $g$ è il *genere* di $S$, con genere $0$ per $S^2$, e $\chi(S) = 2 - 2g$. Per $S \cong N_h$ il numero $h$ è il numero di crosscap, e $\chi(S) = 2 - h$. Per esempio, $T^2 \# \mathbb{R}P^2$ non è orientabile e ha $\chi = -1$, quindi è $N_3$, come la @prop:cw-three-crosscaps ha trovato con le mosse. Per la @prop:cw-sum-words, $M_g \# M_{g'} \cong M_{g + g'}$ e $N_h \# N_{h'} \cong N_{h + h'}$, e l'@exr:cw-handle-crosscap dimostra che $M_g \# N_h \cong N_{2g + h}$. In ogni caso $\chi(S \# S') = \chi(S) + \chi(S') - 2$.

::: check chk:cw-classification
1. Trova la superficie della parola $a b c a^{-1} b^{-1} c^{-1}$ con l'@alg:cw-word, e poi con le mosse.
2. Quale superficie è $M_2 \# \mathbb{R}P^2$? Quale superficie è $N_3 \# T^2$?
3. Una superficie chiusa ha il gruppo con abelianizzazione $\mathbb{Z}^3 \oplus \mathbb{Z}/2$. Quale superficie è, e qual è la sua caratteristica di Eulero?
:::
