---
title: Superfici e nodi
source: content/G5-algebraic-topology/03-van-kampen/06-svk-surfaces.md
source_hash: "2012a31d"
translator: agent
reviewed_by: ""
---

I sei spazi di questo volume sono ormai alla tua portata. Questa sezione calcola i gruppi delle superfici chiuse date da parole, le distingue con le loro abelianizzazioni, e poi si occupa di due curve nello spazio: una circonferenza e il nodo trifoglio.

## Le parole delle superfici

Un poligono con una parola sul bordo viene incollato come in G1 (@fig:spq-gluing-words). Leggi i lati facendo un giro in senso antiorario a partire da un vertice contrassegnato, e incolla i lati con la stessa lettera in modo che le loro frecce coincidano. Quando tutti i vertici finiscono in una sola classe, il @lem:svk-polygon fa del poligono incollato un bouquet con un disco, e il @thm:svk-attach-cell ne dà il gruppo: un generatore per ogni lettera e una relazione, la parola stessa. Le parole della @fig:svk-surface-words sono l'elenco che il Capitolo 8 utilizza.

::: figure fig:svk-surface-words {fig=g5-svk-surface-words width=1}
Quattro poligoni con le loro parole, lette in senso antiorario dal vertice contrassegnato. (a) Il toro, $a b a^{-1} b^{-1}$. (b) Il piano proiettivo, il disco con $a a$: ogni punto del bordo è incollato al punto opposto. (c) La bottiglia di Klein, $a b a b^{-1}$. (d) La superficie di genere $2$, l'ottagono con $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$. In ogni poligono tutti i vertici sono incollati in un solo punto.
:::

::: proposition prop:svk-surfaces (I gruppi delle superfici) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
I seguenti poligoni incollano tutti i loro vertici in un solo punto, e gli spazi incollati hanno i gruppi indicati.

1. Il toro $T^2$, il quadrato con $a b a^{-1} b^{-1}$: $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$.
2. Il piano proiettivo $\mathbb{R}P^2$, il disco con $a a$: $\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$.
3. La bottiglia di Klein $K$, il quadrato con $a b a b^{-1}$: $\langle a, b \mid a b a b^{-1} \rangle$.
4. La superficie $M_g$ di genere $g \ge 1$, il poligono con $4g$ lati e la parola $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$: il gruppo con $2g$ generatori $a_1, b_1, \dots, a_g, b_g$ e l'unica relazione $[a_1, b_1] \cdots [a_g, b_g]$, dove $[a, b] = a b a^{-1} b^{-1}$.
5. La superficie $N_h$ per $h \ge 1$, il poligono con $2h$ lati e la parola $a_1 a_1 a_2 a_2 \cdots a_h a_h$: $\langle a_1, \dots, a_h \mid a_1^2 a_2^2 \cdots a_h^2 \rangle$.
:::

::: proof
Per il @lem:svk-polygon e il @thm:svk-attach-cell, con il gruppo $F(S)$ del bouquet (@prop:svk-wedge), basta verificare che i vertici formino una sola classe. Numera i vertici $v_0, v_1, \dots$ nell'ordine di lettura. Un lato con la lettera $x$ va da $v_{i-1}$ a $v_i$, e un lato con $x^{-1}$ ha la sua freccia da $v_i$ a $v_{i-1}$. Incollare due lati con la stessa lettera incolla i loro due inizi e le loro due fini.

Per un blocco $a b a^{-1} b^{-1}$ sui vertici $v_0, \dots, v_4$, i lati $a$ incollano $v_0$ a $v_3$ e $v_1$ a $v_2$, e i lati $b$ incollano $v_1$ a $v_4$ e $v_2$ a $v_3$. Così tutti e cinque i vertici stanno in una sola classe. I blocchi di $M_g$ condividono i loro vertici terminali, quindi tutti i vertici di $M_g$ stanno in una sola classe, e $M_1 = T^2$ è il caso 1. Per un blocco $a a$ su $v_0, v_1, v_2$, i due lati incollano $v_0$ a $v_1$ e $v_1$ a $v_2$, il che risolve il caso 5. Il caso 2 è $N_1$, il disco con due lati $a a$. Qui il secondo lato è l'immagine del primo con $z \mapsto -z$, quindi ogni punto $z$ del bordo è incollato a $-z$, e questo è il piano proiettivo di G1 e del Capitolo 1. Per $a b a b^{-1}$ su $v_0, \dots, v_4 = v_0$, i lati $a$ incollano $v_0$ a $v_2$ e $v_1$ a $v_3$, e i lati $b$ incollano $v_1$ a $v_4 = v_0$ e $v_2$ a $v_3$. Così tutti e quattro gli angoli stanno in una sola classe. Il gruppo $\mathbb{Z}^2$ nel caso 1 è l'@ex:svk-torus-cell.
:::

La parola $a b a b^{-1}$ è la parola $a b a^{-1} b$ di G1 letta da un altro angolo, con i nomi $a$ e $b$ scambiati, quindi tutte e due danno la bottiglia di Klein. Il caso 2 risolve il problema di G2: il piano proiettivo ha il gruppo $\mathbb{Z}/2$. Un laccio che percorre una volta una retta di $\mathbb{R}P^2$ non si può contrarre in un punto, mentre il laccio che la percorre due volte sì. Le superfici $N_h$ includono anche la bottiglia di Klein: l'@exr:svk-klein-mobius mostra che $N_2$, con la parola $a a b b$, ha lo stesso gruppo di $K$, e il Capitolo 5 mostra che $N_2$ è omeomorfo a $K$. Quel capitolo dimostra anche che ogni superficie chiusa è una tra $S^2$, $M_g$ o $N_h$.

La sfera è il disco con la parola $a a^{-1}$. I suoi due vertici non vengono incollati insieme, quindi il @lem:svk-polygon non si applica. Il bordo incollato è un arco, che è contraibile, e il gruppo è banale (@prop:fgrp-sphere).

## Un avvertimento sul quadrato del piano proiettivo

G1 e il Capitolo 1 danno anche $\mathbb{R}P^2$ come il quadrato con la parola $a b a b$. Viene la tentazione di leggere direttamente $\langle a, b \mid a b a b \rangle$, ma quel gruppo è sbagliato. Poni $c = a b$. Allora il gruppo è $\langle a, c \mid c^2 \rangle \cong \mathbb{Z} \ast \mathbb{Z}/2$, che è infinito. L'errore è questo: il @lem:svk-polygon richiede tutti i vertici in una sola classe, e il quadrato con $a b a b$ ne ha due classi, come ha rilevato il Capitolo 1. I lati $a$ incollano l'angolo in basso a sinistra $v_0$ con l'angolo in alto a destra $v_2$, e i lati $b$ incollano $v_1$ a $v_3$.

La dimostrazione del @lem:svk-polygon funziona ancora con il bordo incollato al posto del bouquet. Qui il bordo incollato è un grafo con i due vertici $[v_0] = \{ v_0, v_2 \}$ e $[v_1] = \{ v_1, v_3 \}$, un lato $a$ da $[v_0]$ a $[v_1]$ e un lato $b$ da $[v_1]$ a $[v_0]$. È una circonferenza. Prendi il lato $a$ come albero massimale. Per il @thm:svk-graph-free il suo gruppo è $\mathbb{Z}$, generato da $c = [a \cdot b]$. Il disco è attaccato lungo il laccio $a b a b$, che è $c^2$. Quindi il @thm:svk-attach-cell dà $\langle c \mid c^2 \rangle \cong \mathbb{Z}/2$, come deve essere. In generale, contrai un albero massimale del bordo incollato prima di leggere la parola.

## Distinguere le superfici

I gruppi della @prop:svk-surfaces sono dati da presentazioni, e decidere in generale se due presentazioni danno lo stesso gruppo è difficile. Le loro abelianizzazioni sono facili da confrontare. Per una parola $r$ e una lettera $s$, la somma degli esponenti $e_s(r)$ è la somma degli esponenti di $s$ in $r$. Quindi $e_a(a b a b^{-1}) = 2$ e $e_b(a b a b^{-1}) = 0$.

::: lemma lem:svk-abelianize (L'abelianizzazione di una presentazione) {lean="none: Mathlib has presented groups and the abelianization, but not the abelianization of a presentation"}
Sia $G = \langle S \mid R \rangle$. Allora l'abelianizzazione $G / G'$ è isomorfa a $\mathbb{Z}^S / L$, dove $L$ è il sottogruppo generato dai vettori $(e_s(r))_{s \in S}$ per $r \in R$.
:::

::: proof
Tutti e due i gruppi sono abeliani, e mostriamo che hanno gli stessi omomorfismi verso ogni gruppo abeliano $A$, in modo compatibile con la composizione. Un omomorfismo $G/G' \to A$ è un omomorfismo $G \to A$ (@prop:hom-abelianization). Per il teorema di von Dyck (@thm:pres-dyck) è un'applicazione $f \colon S \to A$ tale che l'estensione a $F(S)$ annulli ogni $r \in R$. Poiché $A$ è abeliano, l'estensione manda $r$ in $\sum_s e_s(r) f(s)$, scritto additivamente. Un omomorfismo $\mathbb{Z}^S / L \to A$ è anch'esso un'applicazione $f \colon S \to A$ con $\sum_s e_s(r) f(s) = 0$ per ogni $r \in R$. Prendi come $A$ prima l'uno e poi l'altro dei due gruppi. Le applicazioni che vengono dalle identità sono isomorfismi inversi, poiché fissano le classi delle lettere.
:::

Per $S$ e $R$ finiti, scrivi le somme degli esponenti come una matrice con una riga per ogni relazione e una colonna per ogni lettera. Per il @thm:fab-smith esistono matrici intere invertibili che la riducono alla forma di Smith, con diagonale $d_1 \mid d_2 \mid \dots \mid d_\ell$, $d_i > 0$. Allora l'abelianizzazione è $\mathbb{Z}^{|S| - \ell} \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_\ell$, dove i termini $\mathbb{Z}/1$ si eliminano, come nell'@ex:fab-structure.

::: algorithm alg:svk-abelianize (L'abelianizzazione di una presentazione finita)
1. In ingresso: una presentazione finita $\langle s_1, \dots, s_n \mid r_1, \dots, r_m \rangle$
2. costruisci la matrice $m \times n$ con l'elemento $e_{s_j}(r_i)$ nella riga $i$ e colonna $j$
3. riduci la matrice alla forma di Smith con operazioni di riga e colonna su $\mathbb{Z}$
4. siano $d_1, \dots, d_\ell$ gli elementi diagonali non nulli
5. restituisci il rango $n - \ell$ e i coefficienti di torsione $d_i$ con $d_i > 1$
:::

La funzione `Abelianize` in `examples/G5/freegroup/freegroup.go` segue l'algoritmo. Prende i relatori come stringhe, con una lettera minuscola per un generatore e la lettera maiuscola per il suo inverso, così che `abaB` sia $a b a b^{-1}$. I suoi test verificano i quattro gruppi del corollario seguente. La bottiglia di Klein dà il rango $1$ e la torsione $2$, il toro il rango $2$, la superficie di genere $2$ il rango $4$, e il gruppo $\langle x, y \mid x^2 y^{-3} \rangle$ il rango $1$.

::: corollary cor:svk-abelianization-distinguishes (Le superfici sono diverse) {lean="none: the proof needs the groups of the surfaces, which this library has not stated yet"}
I gruppi di $S^2$, $M_g$ e $N_h$ hanno le abelianizzazioni
$$ 0, \qquad \mathbb{Z}^{2g}, \qquad \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
Quindi, tra gli spazi $S^2$, $M_g$ per $g \ge 1$ e $N_h$ per $h \ge 1$, due spazi diversi non hanno mai lo stesso tipo omotopico, e non sono mai omeomorfi. In particolare $T^2$, $\mathbb{R}P^2$, $K$ e $S^2$ sono diversi.
:::

::: proof
Per $M_g$ ogni lettera compare una volta con ogni segno, quindi la matrice degli esponenti è la riga nulla, $\ell = 0$, e il rango è $2g$. Per $N_h$ la matrice è la riga $(2, 2, \dots, 2)$. Sottrai la prima colonna dalle altre e ottieni $(2, 0, \dots, 0)$, quindi $\ell = 1$, $d_1 = 2$, e il rango è $h - 1$. Per il @thm:fab-structure il rango e i $d_i$ determinano il gruppo a meno di isomorfismo e ne sono determinati, quindi i gruppi elencati sono a due a due non isomorfi. La superficie $K$ ha la matrice $(2, 0)$ e la stessa abelianizzazione di $N_2$. Gruppi isomorfi hanno abelianizzazioni isomorfe. Un'equivalenza omotopica induce un isomorfismo di gruppi (@thm:fgrp-homotopy-invariance), e un omeomorfismo è un'equivalenza omotopica.
:::

L'abelianizzazione non vede tutto. Il gruppo di $M_g$ per $g \ge 2$ non è abeliano, poiché ha un omomorfismo suriettivo su $F_2$ (@exr:svk-genus-onto-free), ma la sua abelianizzazione lo è. L'esempio seguente dà un gruppo con abelianizzazione $\mathbb{Z}$ che non è $\mathbb{Z}$: il gruppo del nodo trifoglio della @fig:svk-trefoil.

## Due curve nello spazio

::: figure fig:svk-trefoil {fig=g5-svk-trefoil width=0.95}
Il trifoglio su un toro. (a) Il toro visto dall'alto, con il trifoglio disegnato sopra. Il nodo gira due volte attorno all'asse e tre volte attorno alla circonferenza centrale $C_2$, disegnata tratteggiata. L'anello in ombra è il toro pieno $T_2$ attorno a $C_2$, e il resto di $S^3$, con l'asse $C_1$ chiuso attraverso $\infty$, è l'altro toro pieno $T_1$. (b) Il toro come quadrato: il nodo $k$ è la retta di pendenza $3/2$, e la retta tratteggiata $k'$ le corre accanto senza toccarla.
:::

Pensa a $S^3$ come alla sfera unitaria in $\mathbb{C}^2$, i punti $(z, w)$ con $|z|^2 + |w|^2 = 1$. Sia $p_\infty = (0, i)$. La proiezione stereografica da $p_\infty$,
$$ \sigma(x_1, x_2, x_3, x_4) = \frac{(x_1, x_2, x_3)}{1 - x_4}, \qquad z = x_1 + i x_2, \quad w = x_3 + i x_4 , $$
è un omeomorfismo da $S^3 \setminus \{ p_\infty \}$ su $\mathbb{R}^3$. La dimostrazione è quella della @prop:tmap-stereographic, con l'inversa $y \mapsto (2y, |y|^2 - 1) / (|y|^2 + 1)$. Le circonferenze $C_1 = \{ z = 0 \}$ e $C_2 = \{ w = 0 \}$ dividono $S^3$ in due tori pieni, $T_1 = \{ |z| \le |w| \}$ attorno a $C_1$ e $T_2 = \{ |z| \ge |w| \}$ attorno a $C_2$. Si incontrano nel toro $T = \{ |z| = |w| = 1/\sqrt{2} \}$. L'applicazione $\sigma$ manda $C_2$ sulla circonferenza unitaria nel piano $x_3 = 0$, e $C_1$, che passa per $p_\infty$, sull'asse $x_3$.

Rimuovere un punto non cambia il gruppo di questi complementari. Sia $O$ un sottoinsieme aperto connesso per archi di $S^3$ e $p \in O$. Una piccola palla aperta $B$ attorno a $p$ in $O$ è omeomorfa a una palla aperta in $\mathbb{R}^3$. Quindi $B \setminus \{ p \}$ è connesso per archi, ha il tipo omotopico di $S^2$ ed è semplicemente connesso (@prop:htpy-punctured-space, @prop:fgrp-sphere). L'insieme $O \setminus \{ p \}$ è anch'esso connesso per archi. Prendi un cammino in $O$ tra due punti di $O \setminus \{ p \}$. I tempi in cui incontra $p$ formano un insieme compatto, coperto da un numero finito di componenti della controimmagine di $B$. In ognuna di queste componenti, prendi un intervallo chiuso che contenga questi tempi e i cui estremi vengano mandati in $B \setminus \{ p \}$. Su questo intervallo sostituisci il cammino con un cammino in $B \setminus \{ p \}$ con gli stessi estremi. Ora applica il @thm:svk-van-kampen a $O \setminus \{ p \}$ e $B$, con il punto base in $B \setminus \{ p \}$. Sia $\pi_1(B)$ che $\pi_1(B \setminus \{ p \})$ sono banali, quindi $\pi_1(O \setminus \{ p \}) \cong \pi_1(O)$.

::: proposition prop:svk-circle-complement (Il complementare di una circonferenza) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Il complementare di una circonferenza in $\mathbb{R}^3$ ha il gruppo $\mathbb{Z}$.
:::

::: proof
Una similitudine di $\mathbb{R}^3$ porta la circonferenza in $\sigma(C_2)$, quindi il complementare è omeomorfo a $S^3 \setminus (C_2 \cup \{ p_\infty \})$. Per l'osservazione qui sopra ha il gruppo di $S^3 \setminus C_2$, i punti con $w \neq 0$. L'omotopia $H_t(z, w) = ((1 - t) z, w) / |((1 - t) z, w)|$ mantiene $w \neq 0$, fissa $C_1$, e termina su $C_1$. Quindi è una retrazione per deformazione di $S^3 \setminus C_2$ sulla circonferenza $C_1$, e il gruppo è $\mathbb{Z}$ (@thm:fgrp-circle).
:::

Un generatore è un piccolo laccio che gira una volta attorno alla circonferenza, come un anello attorno a un dito. L'@exr:svk-two-lines rimuove due rette invece di una circonferenza. Ora sia $k$ la curva $\theta \mapsto (e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$ su $T$. La sua immagine $\sigma(k)$ in $\mathbb{R}^3$ è il nodo trifoglio della @fig:svk-trefoil.

::: proposition prop:svk-trefoil (Il gruppo del trifoglio) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Il complementare del trifoglio $k$ in $S^3$, e quello di $\sigma(k)$ in $\mathbb{R}^3$, hanno il gruppo $\langle x, y \mid x^2 = y^3 \rangle$.
:::

::: proof
Il punto $p_\infty$ non sta su $k$, quindi per l'osservazione qui sopra i due complementari hanno lo stesso gruppo. Scrivi $\rho = |z|^2$, così che $T$ sia l'insieme $\rho = \frac12$. Per un punto con $z \neq 0$ e $w \neq 0$ sia $\operatorname{pr}(z, w) = (z / |z|, w / |w|) / \sqrt{2}$ la sua proiezione su $T$, che mantiene gli angoli di $z$ e $w$. Sia
$$ W = \{ |\rho - \tfrac12| < \tfrac14, \ \operatorname{pr}(z, w) \notin k \}, \quad U = \{ \rho < \tfrac12 \} \cup W, \quad V = \{ \rho > \tfrac12 \} \cup W . $$
Questi insiemi sono aperti, $U \cup V = S^3 \setminus k$ e $U \cap V = W$.

L'omotopia $H_t$ della dimostrazione precedente riduce $z$ e mantiene gli angoli di $z$ e $w$. Un punto di $W$ con $\rho > \frac12$ attraversa $T$ nella sua proiezione, che non sta su $k$, quindi $H_t$ manda $U$ in $U$. Quindi è una retrazione per deformazione di $U$ su $C_1$. Allo stesso modo, riducendo $w$ si retrae $V$ su $C_2$. Portare $\rho$ a $\frac12$ lungo la proiezione retrae $W$ su $T \setminus k$. Negli angoli $(\theta_1, \theta_2)$ di $z$ e $w$, il toro $T$ è $\mathbb{R}^2 / (2 \pi \mathbb{Z})^2$. L'applicazione lineare $(u, v) \mapsto (2u + v, 3u + 2v)$, con la matrice $\left(\begin{smallmatrix} 2 & 1 \\ 3 & 2 \end{smallmatrix}\right)$ di determinante $1$, dà un omeomorfismo di $T$ che manda la retta $v = 0$ su $k$. Quindi $T \setminus k$ è una corona circolare aperta, con la circonferenza centrale $k'$, l'immagine della retta $v = \pi$: la curva $\theta \mapsto (-e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$. Quindi $U$, $V$ e $W$ sono connessi per archi, con i gruppi $\mathbb{Z}$, generati dalle circonferenze $x = C_1$, $y = C_2$ e dal laccio $k'$.

Prendi il punto base su $k'$. La retrazione di $U$ manda $k'$ nel laccio $\theta \mapsto (0, e^{3 i \theta})$, che percorre tre volte $C_1$. Quindi $k'$ è $x^3$ in $\pi_1(U)$, dopo il cambio di punto base lungo la traccia del punto base. Allo stesso modo $k'$ è $y^2$ in $\pi_1(V)$. Per il @thm:svk-van-kampen e la @prop:svk-amalgam-presentation, il gruppo è $\langle x, y \mid x^3 = y^2 \rangle$. Scambia i nomi $x$ e $y$.
:::

Per l'@ex:svk-amalgam-23 questo gruppo ha un omomorfismo suriettivo su $S_3$, quindi non è abeliano e in particolare non è $\mathbb{Z}$. Quindi nessun omeomorfismo di $\mathbb{R}^3$ trasforma il nodo trifoglio in una circonferenza: il nodo trifoglio è annodato. La sua abelianizzazione è $\mathbb{Z}$, poiché la matrice degli esponenti $(2, -3)$ ha forma di Smith $(1, 0)$. Quindi l'abelianizzazione da sola non riesce a distinguere il nodo.

::: check chk:svk-surfaces
1. Tutti i vertici dell'esagono con la parola $a b c a^{-1} b^{-1} c^{-1}$ ricadono in una sola classe? Trova il gruppo dell'esagono incollato e la sua abelianizzazione.
2. Quale superficie nell'elenco della @prop:svk-surfaces ha abelianizzazione $\mathbb{Z}^3 \oplus \mathbb{Z}/2$?
3. Perché la proiezione $\operatorname{pr}$ non porta un punto di $W$ su $k$?
:::
