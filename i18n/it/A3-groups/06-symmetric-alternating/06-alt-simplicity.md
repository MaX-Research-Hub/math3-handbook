---
title: Semplicità
source: content/A3-groups/06-symmetric-alternating/06-alt-simplicity.md
source_hash: "25f984ee"
translator: agent
reviewed_by: ""
---

Un sottogruppo normale $N$ di $G$ scompone $G$ nei gruppi più piccoli $N$ e $G/N$. I gruppi che non ammettono una scomposizione del genere sono i mattoni fondamentali di tutti i gruppi finiti, nel senso che il Capitolo 9 rende preciso. Questa sezione dimostra che $A_n$ è uno di essi per $n \geq 5$.

::: definition def:alt-simple-group (Gruppo semplice)
Un gruppo $G \neq \{e\}$ è **semplice** se i suoi unici sottogruppi normali sono $\{e\}$ e $G$.
:::

Un gruppo di ordine primo è semplice, poiché per il teorema di Lagrange i suoi unici sottogruppi sono $\{e\}$ e l'intero gruppo. Viceversa, in un gruppo abeliano ogni sottogruppo è normale. Quindi un gruppo abeliano semplice non ha altri sottogruppi oltre a $\{e\}$ e sé stesso, ed è ciclico di ordine primo. I gruppi $A_2 = \{e\}$, $A_3$ e $A_4$ non sono controesempi al teorema seguente: $A_2$ è banale, $A_3$ è ciclico di ordine 3 e semplice, e $A_4$ ha il sottogruppo normale $V$ di ordine 4 (@ex:alt-classes-a4).

## Il gruppo $A_5$

Un sottogruppo normale è unione di classi di coniugio: se $x \in N$, allora $gxg^{-1} \in N$ per ogni $g$. Questo fornisce una dimostrazione rapida per $A_5$.

::: theorem thm:alt-a5-simple ($A_5$ è semplice)
Il gruppo alternato $A_5$ di ordine 60 è semplice.
:::

::: proof
Sia $N$ un sottogruppo normale di $A_5$. È unione di classi di $A_5$ e contiene la classe $\{e\}$. Per l'@eq:alt-a5-classes, $|N|$ è 1 più una somma di alcuni tra i numeri $15$, $20$, $12$, $12$. Le somme possibili sono
$$ 1,\ 13,\ 16,\ 21,\ 25,\ 28,\ 33,\ 36,\ 40,\ 45,\ 48,\ 60 . $$
Per il teorema di Lagrange $|N|$ divide 60. I divisori di 60 sono $1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30, 60$. I due elenchi hanno in comune solo $1$ e $60$ (@fig:alt-a5-class-sums). Quindi $N = \{e\}$ oppure $N = A_5$.
:::

::: figure fig:alt-a5-class-sums {fig=a3-alt-a5-class-sums width=1.0}
L'ordine di un sottogruppo normale di $A_5$. Sopra la linea: i divisori di 60. Sotto la linea: le somme di $1$ con alcune delle dimensioni delle classi $15, 20, 12, 12$. Solo $1$ e $60$ compaiono in entrambe le righe.
:::

Il gruppo di rotazioni $I$ dell'icosaedro regolare è semplice con lo stesso conteggio. L'icosaedro ha 12 vertici, 30 spigoli e 20 facce, e $I$ manda ogni vertice in ogni vertice. Lo stabilizzatore di un vertice è il gruppo di 5 rotazioni attorno all'asse passante per esso, quindi $|I| = 12 \cdot 5 = 60$ per il @thm:act-orbit-stabilizer. La @fig:alt-icosahedron-classes classifica le 59 rotazioni diverse dall'identità secondo i loro assi. Ci sono 6 assi per vertici opposti, 10 per centri di facce opposte e 15 per punti medi di spigoli opposti.

::: figure fig:alt-icosahedron-classes {fig=a3-alt-icosahedron-classes width=1.0}
Le rotazioni dell'icosaedro. A sinistra: un asse per ogni tipo, passante per due vertici opposti (ordine 5), per i centri di due facce opposte (ordine 3) e per i punti medi di due spigoli opposti (ordine 2). A destra: le 60 rotazioni per tipo, $1 + 15 + 20 + 12 + 12 = 60$.
:::

Se $r$ è la rotazione di angolo $\theta$ attorno a un asse, e $g \in I$, allora $grg^{-1}$ è la rotazione di angolo $\theta$ attorno all'immagine dell'asse mediante $g$, con il verso trasportato da $g$. Come matrice, $grg^{-1}$ è simile a $r$, quindi ha la stessa traccia $1 + 2\cos\theta$. Le classi di $I$ sono dunque le seguenti.

1. L'identità.
2. I 15 mezzi giri attorno agli assi per gli spigoli. $I$ manda ogni spigolo in ogni spigolo, quindi sono coniugati.
3. Le 20 rotazioni di un terzo di giro attorno agli assi per le facce. La rotazione di $2\pi/3$ in un verso dell'asse è la rotazione di $-2\pi/3$ nell'altro verso. $I$ manda ogni faccia in ogni faccia, quindi queste 20 rotazioni sono coniugate.
4. Le 12 rotazioni di $\pm 2\pi/5$ attorno agli assi per i vertici, coniugate con lo stesso ragionamento sui vertici.
5. Le 12 rotazioni di $\pm 4\pi/5$. La loro traccia $1 + 2\cos(4\pi/5)$ differisce dalla traccia $1 + 2\cos(2\pi/5)$ della classe precedente, quindi le due classi sono distinte.

Le dimensioni sono $1, 15, 20, 12, 12$, cioè le dimensioni dell'@eq:alt-a5-classes, e la dimostrazione del @thm:alt-a5-simple si applica alla lettera. Infatti $I \cong A_5$ (@exr:alt-icosahedron-a5).

## I gruppi $A_n$ per $n \geq 5$

Per $n$ più grande le dimensioni delle classi sono meno utili, e ragioniamo invece con i 3-cicli. Il primo passo è dimostrare che tutti i 3-cicli sono coniugati in $A_n$.

::: lemma lem:alt-three-cycles-conjugate (I 3-cicli sono coniugati)
Sia $n \geq 5$. Due 3-cicli qualsiasi sono coniugati in $A_n$.
:::

::: proof
Siano $\tau$ e $\rho$ dei 3-cicli. Per il @thm:alt-conjugacy esiste $\sigma \in S_n$ tale che $\sigma\tau\sigma^{-1} = \rho$. Se $\sigma$ è pari, abbiamo finito. Se $\sigma$ è dispari, scegliamo due punti $d, e$ fuori dal supporto di $\tau$; ciò è possibile perché $n \geq 5$. La trasposizione $(d\ e)$ commuta con $\tau$, quindi $\sigma' = \sigma(d\ e)$ è pari e $\sigma'\tau\sigma'^{-1} = \sigma\tau\sigma^{-1} = \rho$.
:::

::: theorem thm:alt-an-simple ($A_n$ è semplice)
Per $n \geq 5$, il gruppo alternato $A_n$ è semplice.
:::

::: proof
Sia $N \neq \{e\}$ un sottogruppo normale di $A_n$. Mostriamo che $N$ contiene un 3-ciclo. Allora $N$ contiene tutti i 3-cicli per il @lem:alt-three-cycles-conjugate, e $N = A_n$ per la @prop:alt-three-cycles-generate.

Usiamo un solo strumento. Se $\sigma \in N$ e $\rho \in A_n$, allora $\rho\sigma\rho^{-1} \in N$, quindi il commutatore $\rho\sigma\rho^{-1}\sigma^{-1}$ appartiene a $N$. Scegliamo $\sigma \neq e$ in $N$ e numeriamo i punti in modo che i cicli di $\sigma$ inizino con $1, 2, 3, \dots$, partendo dal ciclo più lungo. Ogni caso seguente segue i punti da destra a sinistra.

1. *Un ciclo di lunghezza almeno 4.* Allora $\sigma = (1\ 2\ 3\ 4\ \dots)\cdots$. Con $\rho = (1\ 2\ 3)$, il commutatore è $\rho\sigma\rho^{-1}\sigma^{-1} = (1\ 2\ 4)$, un 3-ciclo.
2. *Almeno due cicli di lunghezza 3 e nessuno più lungo.* Allora $\sigma = (1\ 2\ 3)(4\ 5\ 6)\cdots$. Con $\rho = (1\ 2\ 4)$, il commutatore è il 5-ciclo $(1\ 2\ 5\ 3\ 4)$. Appartiene a $N$, e il caso 1 applicato a lui dà un 3-ciclo.
3. *Un ciclo di lunghezza 3 e gli altri di lunghezza al più 2.* Allora $\sigma = (1\ 2\ 3)\tau$, dove $\tau$ è un prodotto di trasposizioni disgiunte che commuta con $(1\ 2\ 3)$. Poiché $\tau^2 = e$, si ha $\sigma^2 = (1\ 2\ 3)^2 = (1\ 3\ 2)$, un 3-ciclo.
4. *Solo cicli di lunghezza 2.* Poiché $\sigma$ è pari, ne ha almeno due: $\sigma = (1\ 2)(3\ 4)\cdots$. Con $\rho = (1\ 2\ 3)$, il commutatore è $\xi = (1\ 3)(2\ 4)$. Con $\eta = (1\ 3\ 5)$, che richiede $n \geq 5$, il commutatore $\eta\xi\eta^{-1}\xi^{-1}$ è $(1\ 5\ 3)$.

In tutti i casi $N$ contiene un 3-ciclo.
:::

I casi 1 e 4 sono calcoli brevi. Nel caso 1, scriviamo $\sigma = (1\ 2\ 3\ 4\ a_5 \dots a_k)\tau$, dove gli altri cicli $\tau$ non toccano i punti $1, 2, 3, 4$. Allora $\rho\sigma\rho^{-1} = (2\ 3\ 1\ 4\ a_5 \dots a_k)\tau$ per l'@eq:alt-relabel, e il prodotto con $\sigma^{-1}$ fissa ogni punto tranne $1, 2, 4$. L'@exr:alt-compute ti chiede di verificare tutti e quattro i casi con un programma.

Il teorema fornisce anche i sottogruppi normali di $S_n$.

::: corollary cor:alt-normal-sn (Sottogruppi normali di $S_n$)
Per $n \geq 5$, gli unici sottogruppi normali di $S_n$ sono $\{e\}$, $A_n$ e $S_n$.
:::

::: proof
Sia $N$ normale in $S_n$. Allora $N \cap A_n$ è normale in $A_n$, quindi è $\{e\}$ oppure $A_n$. Se $N \cap A_n = A_n$, allora $A_n \subseteq N$, e poiché $A_n$ ha indice 2, $N = A_n$ oppure $N = S_n$.

Se $N \cap A_n = \{e\}$, il segno è iniettivo su $N$, quindi $|N| \leq 2$. Supponiamo $N = \{e, t\}$. Allora la classe di $t$ è $\{t\}$, quindi $t$ appartiene al centro di $S_n$. Ma il centro di $S_n$ è banale per $n \geq 3$. Se $\sigma \neq e$, scegliamo $a$ con $b = \sigma(a) \neq a$, e un terzo punto $c \neq a, b$. Allora $(b\ c)\sigma(b\ c)^{-1}$ manda $a$ in $c$, per l'@eq:alt-relabel, quindi non è $\sigma$. Quindi $N = \{e\}$.
:::

::: check chk:alt-simplicity
1. Perché un sottogruppo normale di $A_5$ di ordine 20 è impossibile?
2. Sia $N$ un sottogruppo normale di $A_6$ che contiene $(1\ 2)(3\ 4)$. Quale 3-ciclo produce il caso 4 della dimostrazione?
3. $S_4$ è un controesempio al @cor:alt-normal-sn? Indica un sottogruppo normale di $S_4$ diverso da $\{e\}$, $A_4$ e $S_4$.
:::
