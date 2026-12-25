---
title: Gruppi finiti di rotazioni
source: content/G2-classical-geometry/03-space-isometries/05-isp-finite-subgroups.md
source_hash: "6f311827"
translator: agent
reviewed_by: ""
---

I gruppi $\mathcal{T}$, $\mathcal{O}$ e $\mathcal{I}$ sono gruppi finiti di rotazioni dello spazio. Se ne trovano facilmente altri due tipi. Le rotazioni di multipli di $2\pi/n$ attorno a un asse formano un gruppo ciclico $C_n$ di ordine $n$. Aggiungiamo le $n$ rotazioni di $180°$ attorno alle rette del piano perpendicolare all'asse che formano angoli $k\pi/n$ con una retta fissa. Il risultato è il gruppo di rotazioni $D_n$ di un $n$-gono regolare in quel piano, un gruppo diedrale di ordine $2n$. In questa sezione dimostriamo che non esistono altri gruppi finiti di rotazioni. Felix Klein trovò l'elenco e lo usò per studiare l'equazione di quinto grado [@klein1884].

La dimostrazione conta i punti fissati dalle rotazioni sulla sfera unitaria $S^2$.

::: definition def:isp-pole (Polo)
Sia $G$ un sottogruppo finito di $SO(3)$. Un **polo** di $G$ è un versore $p$ tale che $gp = p$ per un certo $g \ne I$ in $G$.
:::

::: lean def:isp-pole
:::

Per il @thm:isp-euler, ogni $g \ne I$ in $G$ ha esattamente due poli, i due versori sul suo asse. Per un polo $p$, lo stabilizzatore $G_p$ è formato dalle rotazioni in $G$ attorno all'asse per $p$, insieme a $I$. Esso agisce fedelmente sul piano $p^\perp$ tramite rotazioni, quindi è ciclico per il @thm:ipl-leonardo. Sia $n_p = |G_p| \ge 2$. Una rotazione $g$ in $G$ manda poli in poli: se $hp = p$ allora $(ghg^{-1})(gp) = gp$. Quindi $G$ agisce sull'insieme dei poli, e $n_p$ è lo stesso per i poli nella stessa orbita.

::: proposition prop:isp-pole-counting (L'equazione dei poli) {lean="none: the proof is long and is left to a later pass"}
Sia $G \ne \{I\}$ un sottogruppo finito di $SO(3)$ di ordine $N$, e siano i suoi poli divisi in $k$ orbite, con ordini dello stabilizzatore $n_1, \ldots, n_k$. Allora
$$2 \Bigl( 1 - \frac{1}{N} \Bigr) = \sum_{i = 1}^{k} \Bigl( 1 - \frac{1}{n_i} \Bigr).$$
:::

::: proof
Contiamo le coppie $(g, p)$ con $g \ne I$ in $G$ e $p$ polo di $g$. Ciascuno degli $N - 1$ elementi $g \ne I$ ha due poli, quindi ci sono $2(N - 1)$ coppie. Ciascun polo $p$ è polo degli $n_p - 1$ elementi di $G_p$ diversi da $I$. Per il @thm:act-orbit-stabilizer l'orbita di un polo con ordine dello stabilizzatore $n_i$ ha $N / n_i$ poli. Quindi
$$2(N - 1) = \sum_{i = 1}^{k} \frac{N}{n_i} (n_i - 1).$$
Dividiamo per $N$.
:::

## Risolvere l'equazione dei poli

Il membro di sinistra dell'equazione è almeno $1$, poiché $N \ge 2$, ed è minore di $2$. Ciascun termine a destra è almeno $1/2$ e minore di $1$. Quindi $k = 2$ oppure $k = 3$.

Se $k = 2$, l'equazione è $2/N = 1/n_1 + 1/n_2$. Poiché $n_i \le N$, ciò impone $n_1 = n_2 = N$. Ciascuna delle due orbite è formata da un solo polo, e tutto $G$ lo fissa.

Se $k = 3$, ordiniamo gli ordini degli stabilizzatori in modo che $n_1 \le n_2 \le n_3$. L'equazione diventa
$$\frac{1}{n_1} + \frac{1}{n_2} + \frac{1}{n_3} = 1 + \frac{2}{N} > 1.$$
Se $n_1 \ge 3$, il membro di sinistra è al massimo $1$. Quindi $n_1 = 2$ e $1/n_2 + 1/n_3 > 1/2$. Se $n_2 = 2$, allora $n_3$ può essere ogni $n \ge 2$ e $N = 2n$. Se $n_2 = 3$, allora $n_3$ è $3$, $4$ o $5$, con $N = 12$, $24$ o $60$. Se $n_2 \ge 4$, allora $1/n_2 + 1/n_3 \le 1/2$.

| $(n_1, n_2, n_3)$ | $N$ | dimensioni delle orbite | gruppo |
|---|---|---|---|
| $(2, 2, n)$ | $2n$ | $n$, $n$, $2$ | $D_n$ |
| $(2, 3, 3)$ | $12$ | $6$, $4$, $4$ | $\mathcal{T}$ |
| $(2, 3, 4)$ | $24$ | $12$, $8$, $6$ | $\mathcal{O}$ |
| $(2, 3, 5)$ | $60$ | $30$, $20$, $12$ | $\mathcal{I}$ |

Per $\mathcal{I}$ le tre orbite sono i $30$ punti sopra i punti medi degli spigoli dell'icosaedro, i $20$ punti sopra i centri delle facce e i $12$ vertici. La @fig:isp-poles li mostra.

::: figure fig:isp-poles {fig=g2-isp-poles width=0.6}
I $62$ poli del gruppo icosaedrico sulla sfera unitaria, con l'icosaedro disegnato sulla sfera. I $12$ punti grandi sono i poli delle rotazioni di ordine $5$, i $20$ punti medi quelli di ordine $3$ e i $30$ punti piccoli quelli di ordine $2$.
:::

## La classificazione

::: theorem thm:isp-finite-so3 (Sottogruppi finiti di SO(3)) {lean="none: the proof needs the pole equation, which this library has not stated yet"}
Un sottogruppo finito $G$ di $SO(3)$ è un gruppo ciclico $C_n$ di rotazioni attorno a un asse oppure un gruppo diedrale $D_n$ di ordine $2n$. Altrimenti è il gruppo di rotazioni di un tetraedro, ottaedro o icosaedro regolare con centro $0$.
:::

::: proof
Se $G = \{I\}$, è $C_1$. Altrimenti passiamo in rassegna le righe dell'equazione dei poli.

Due orbite. Tutto $G$ fissa un polo $p$, quindi $G = G_p$, e $G_p$ è un gruppo ciclico di rotazioni attorno a un asse.

$(2, 2, n)$. Sia $p$ un elemento dell'orbita di dimensione $2$, con $n_p = n$. Allora $G_p$ ha indice $2$, quindi è normale in $G$ (@prop:hom-index-two). Sia $q$ l'altro polo dell'orbita, quindi $q = gp$ per un certo $g$. Allora $G_q = gG_pg^{-1} = G_p$. Una rotazione $r \ne I$ in $G_p$ fissa $q$, e $q \ne p$, quindi $q = -p$. Ogni elemento $g$ di $G \setminus G_p$ manda $p$ in $-p$. La componente di $p$ lungo l'asse di $g$ non cambia, quindi $p$ è perpendicolare all'asse e l'angolo di $g$ è $\pi$. Quindi $g$ è un mezzo giro attorno a una retta in $p^\perp$. Restringendo al piano $p^\perp$, gli elementi di $G_p$ agiscono come $n$ rotazioni e questi mezzi giri agiscono come $n$ riflessioni rispetto a rette. Solo $I$ fissa ogni punto di $p^\perp$, quindi questa restrizione è iniettiva. Per il @thm:ipl-leonardo l'immagine è un gruppo diedrale di ordine $2n$ e i suoi assi di riflessione sono gli assi di simmetria di un $n$-gono regolare. Quindi $G = D_n$.

$(2, 3, 3)$. Sia $\Omega$ un'orbita di $4$ poli, $p$ in $\Omega$ e $r$ una rotazione di ordine $3$ attorno a $p$. Allora $r$ fissa solo $\pm p$ sulla sfera. Se $-p$ fosse in $\Omega$, allora $r$ permuterebbe gli altri $2$ punti di $\Omega$ senza punti fissi, cosa che una permutazione di ordine $3$ non può fare. Quindi $r$ permuta ciclicamente i $3$ punti di $\Omega \setminus \{p\}$, ed essi hanno la stessa distanza da $p$. Ciò vale per ogni $p$ in $\Omega$, quindi tutte le sei distanze in $\Omega$ sono uguali, e $\Omega$ è l'insieme dei vertici di un tetraedro regolare. $G$ manda $\Omega$ in sé stesso, quindi è un sottogruppo del gruppo di rotazioni del tetraedro. Entrambi hanno ordine $12$, quindi sono uguali.

$(2, 3, 4)$. Sia $\Omega$ l'orbita di $6$ poli, $p$ in $\Omega$ e $r$ una rotazione di ordine $4$ attorno a $p$. Il mezzo giro $r^2$ fissa solo $\pm p$, quindi ogni punto di $\Omega$ diverso da $\pm p$ ha $4$ immagini mediante le potenze di $r$. Poiché $6 = 1 + 1 + 4$, il punto $-p$ appartiene a $\Omega$ e gli altri $4$ punti formano un unico ciclo di $r$. Hanno la stessa distanza da $p$ e da $-p$, quindi stanno nel piano $p^\perp$, nei vertici di un quadrato. Quindi $\Omega$ è l'insieme dei vertici di un ottaedro regolare e come prima $G$ è il suo gruppo delle rotazioni.

$(2, 3, 5)$. Sia $\Omega$ l'orbita di $12$ poli. Lo stesso metodo mostra che $\Omega$ è l'insieme dei vertici di un icosaedro regolare e che $G$ è il suo gruppo di rotazioni. L'@exr:isp-pole-icosahedron chiede i dettagli.
:::

Due tetraedri regolari con centro $0$ e vertici sulla sfera unitaria differiscono per una matrice $g$ in $O(3)$. Se $\det g = -1$, sostituiamo $g$ con $g\sigma$, dove $\sigma$ è una riflessione che manda il primo tetraedro in sé stesso. Lo stesso vale per l'ottaedro e l'icosaedro. Quindi ogni sottogruppo finito di $SO(3)$ è coniugato in $SO(3)$ a $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$ o $\mathcal{I}$. I gruppi $D_2$, $\mathcal{T}$, $\mathcal{O}$ e $\mathcal{I}$ sono i gruppi di rotazioni di un parallelepipedo rettangolo con tre spigoli diversi, del tetraedro, del cubo e dell'icosaedro.

::: check chk:isp-finite-subgroups
1. Verifica l'equazione dei poli per $\mathcal{T}$, con $N = 12$ e $(n_1, n_2, n_3) = (2, 3, 3)$.
2. Quanti poli ha il gruppo ottaedrico?
3. Qual è il gruppo $D_1$?
:::
