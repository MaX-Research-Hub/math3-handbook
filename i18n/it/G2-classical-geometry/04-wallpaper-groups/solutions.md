---
title: Soluzioni
source: content/G2-classical-geometry/04-wallpaper-groups/solutions.md
source_hash: "67169021"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wpg-discrete
1. No. Le immagini $(t, 0)$ di $O$ riempiono l'asse $x$, quindi in ogni disco attorno a $O$ ne stanno infinite.
2. Per la @prop:ipl-conjugation è $\tau_{-(2, 0)} = \tau_{(-2, 0)}$.
3. Sì a entrambe. La mezzo giro manda la piastrella $[m, m + 1] \times [n, n + 1]$ in $[-m - 1, -m] \times [-n - 1, -n]$, e $(-m - 1) + (-n - 1)$ ha la parità di $m + n$. Il vettore $(2, 0)$ ha somma pari.
:::

::: answer chk:wpg-frieze
1. Il salto p11m. La lettera D ha uno specchio orizzontale e nessuna altra simmetria.
2. Il saltello con giravolta p2. La lettera N ha un mezzo giro e nessuno specchio.
3. No. Il suo quadrato è $\tau_{(2/3, 0)}$ e $(2/3, 0) \notin \mathbb{Z}(1, 0)$.
:::

::: answer chk:wpg-lattices
1. No, poiché $\lVert (1, 2) \rVert < \lVert (3, 0) \rVert$. L'@alg:wpg-lattice-reduce dà $(1, 2)$, $(2, -2)$, con $\mathbf{u} \cdot \mathbf{v} = -2$. Poi $0 < 4 < 5$, e il reticolo è obliquo.
2. $\lvert 2 \cdot 3 - 1 \cdot 1 \rvert = 5$.
3. No. Per il @thm:wpg-five-lattices, $H(\Lambda) = D_6$, che non ha rotazioni d'ordine $4$.
:::

::: answer chk:wpg-wallpaper
1. No. Per il @thm:wpg-ten-point-groups sarebbe $C_{10}$ o $D_5$, con una rotazione di ordine $10$ o $5$.
2. Quadrato, per il @thm:wpg-ten-point-groups.
3. Sì. Il punto $O$ è fissato dall'identità e dal mezzo giro, un elemento per ciascuna delle due matrici di $G_0$.
:::

::: answer chk:wpg-seventeen
1. p1, p2, p3, p4 e p6.
2. cm. La dimostrazione del @thm:wpg-seventeen dà solo cm per $D_1$ e $\Lambda_c$.
3. Una. Gli elementi con l'altra matrice di riflessione sono glissoriflessioni.
:::

::: answer chk:wpg-recognize
1. No. I gruppi con $n = 3$ sono p3, che non ha glissoriflessioni, e p3m1 e p31m, che hanno specchi.
2. La cella di $\Lambda_6$ ha area $\sqrt{3}/2$, e $\lvert D_6 \rvert = 12$, quindi l'area è $\sqrt{3}/24$.
3. $\frac{1}{2} + 1 + \frac{1}{4} + \frac{1}{4} = 2$.
:::

::: answer chk:wpg-compute
1. Il passo 2 dà $k = 7$ e $\mathbf{v} = (0, 1)$, e il passo 3 restituisce $(1, 0)$, $(0, 1)$.
2. $R_{\pi/2}(1, 0) = (0, 1)$ non appartiene a $\Lambda_6$, quindi il generatore non lascia invariato il reticolo.
:::

## Esercizi

::: solution exr:wpg-frieze-letters
1. Il saltello p1: L non ha simmetrie.
2. Il passo di lato p1m1: una retta verticale tra b e d è uno specchio, e le traslazioni spostano di due lettere.
3. Il salto con giravolta p2mm: H ha uno specchio verticale, uno specchio orizzontale e una mezzo giro.
4. Il passo p11g: la riflessione rispetto alla linea mediana manda p su b nello stesso punto, quindi la riflessione seguita dallo scorrimento di una lettera manda il fregio su sé stesso. Non ci sono specchi né mezzi giri.
:::

::: solution exr:wpg-lattice-type
1. Ridotta è $(0, 2)$, $(3, 0)$ con $\mathbf{u} \cdot \mathbf{v} = 0$ e lunghezze diverse: rettangolare.
2. $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert = 2$ e $2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$: esagonale.
3. Lunghezze uguali e $\mathbf{u} \cdot \mathbf{v} = 0$: quadrato.
4. L'@alg:wpg-lattice-reduce dà la base ridotta $(-1, 1)$, $(1, 2)$. Poi $\lVert \mathbf{u} \rVert^2 = 2 < 5$ e $2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$: rettangolare centrato.
:::

::: solution exr:wpg-hex-orders
Per $n = 2$, $3$ e $6$. Per il @thm:wpg-five-lattices, $H(\Lambda_6) = D_6$, le cui rotazioni hanno ordini $1$, $2$, $3$ e $6$. L'ordine $4$ è escluso dalla tabella e l'ordine $5$ dal @thm:wpg-crystallographic.
:::

::: solution exr:wpg-reduce-hand
Qui $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 63/37$, quindi $k = 2$ e $\mathbf{v} - 2\mathbf{u} = (-2, 1)$, che è più corto. Si scambiano: $\mathbf{u} = (-2, 1)$, $\mathbf{v} = (6, 1)$. Ora il rapporto è $-11/5$, $k = -2$ e $\mathbf{v} + 2\mathbf{u} = (2, 3)$, con $13 \ge 5$. La base ridotta è $(-2, 1)$, $(2, 3)$. Poiché $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ e $2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$ non è né $0$ né $5$, il reticolo è obliquo. La sua area è $\lvert 6 \cdot 3 - 1 \cdot 10 \rvert = 8$.
:::

::: solution exr:wpg-p4g-point-group
$G_0 = D_4 = \{I, R_{\pi/2}, R_\pi, R_{3\pi/2}, S_0, S_{\pi/4}, S_{\pi/2}, S_{3\pi/4}\}$. Per la dimostrazione del @thm:wpg-seventeen, gli elementi con le matrici $S_0$ e $S_{\pi/2}$ sono glissoriflessioni con scorrimento non nullo, mentre quelli con $S_{\pi/4}$ e $S_{3\pi/4}$ comprendono le riflessioni rispetto alle rette $y = x + 1/2 + k$ e $x + y = k + 1/2$. Quindi la risposta è $S_{\pi/4}$ e $S_{3\pi/4}$.
:::

::: solution exr:wpg-frieze-generators
Sia $\tau = \tau_{(1, 0)}$ e $g = (S_0, (1/2, 0))$, con la tabella del @thm:wpg-seven-friezes. Il saltello è $\langle \tau \rangle$, il passo $\langle g \rangle$ (poiché $g^2 = \tau$), il passo di lato $\langle \tau, S_{\pi/2} \rangle$, il saltello con giravolta $\langle \tau, -I \rangle$, il salto $\langle \tau, S_0 \rangle$, il passo di lato con giravolta $\langle g, S_{\pi/2} \rangle$ e il salto con giravolta $\langle \tau, S_0, S_{\pi/2} \rangle$. Un gruppo con un generatore è ciclico. Il salto contiene l'elemento $S_0$ di ordine $2$, mentre un gruppo ciclico infinito non ne ha alcuno. Negli altri quattro, una riflessione o un mezzo giro trasforma $\tau$ in $\tau^{-1}$ per coniugio, quindi non sono abeliani. Solo al saltello e al passo basta un generatore.
:::

::: solution exr:wpg-symmorphic-four
Nelle altre tredici righe ogni generatore fissa $O$, quindi $O$ è fissato da un elemento con ciascuna matrice di $G_0$. Per pg vedi l'@ex:wpg-symmorphic. In pmg e pgg gli elementi con matrice $S_0$ sono $(x, y) \mapsto (x + 1/2 + m, -y + c)$ per un certo $c$, con scorrimento non nullo, quindi nessuno ha un punto fisso. In p4g vale lo stesso per $S_0$ per la dimostrazione del @thm:wpg-seventeen. Il coniugio con una biiezione affine manda i punti fissi in punti fissi, quindi la risposta non dipende dalle coordinate.
:::

::: solution exr:wpg-brick-wall
Le traslazioni di vettore $(2, 0)$ e $(1, 1)$ mandano il muro su sé stesso, quindi $\Lambda = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 1)$. Gli specchi sono le rette verticali $x = m$ e le rette orizzontali $y = k + 1/2$ per i centri delle file. Le linee tra le file non sono specchi, poiché le fughe sopra e sotto sono sfalsate. Quindi $n = 2$ con specchi in due direzioni, e il mezzo giro attorno a $(3/2, 1)$ non ha il centro su uno specchio. Dallo schema il gruppo è cmm. La funzione `Identify` dà la stessa risposta.
:::

::: hint exr:wpg-no-translations
L'applicazione $p$ è iniettiva su $G$, quindi basta mostrare che $G_0$ è finito. Se non lo è, $G$ ha infinite rotazioni. Se hanno tutte lo stesso centro, le immagini di un punto diverso dal centro stanno su una circonferenza e sono infinite. Altrimenti il commutatore di due rotazioni con centri diversi è una traslazione diversa dall'identità.
:::

::: hint exr:wpg-crystallographic-cyclotomic
Il polinomio è $x^2 - 2\cos(2\pi/n)\, x + 1$, e ha per radice $e^{2\pi i/n}$. Il grado di $e^{2\pi i/n}$ su $\mathbb{Q}$ è $\varphi(n)$, e $\varphi(n) \le 2$ solo per $n = 1, 2, 3, 4, 6$.
:::

::: hint exr:wpg-forced-lattice
Prendi $\mathbf{u} \ne 0$ in $\Lambda$. Allora $R\mathbf{u} \in \Lambda$ per la @prop:wpg-point-group-acts, e non sta sulla retta $\mathbb{R}\mathbf{u}$.
:::

::: hint exr:wpg-pm-pg
Gli elementi di pg sono traslazioni e glissoriflessioni con scorrimento non nullo, quindi pg non ha elementi d'ordine $2$. Le riflessioni di pm hanno ordine $2$.
:::

::: hint exr:wpg-domain-p4g
Nelle coordinate del @thm:wpg-seventeen, gli specchi $x + y = 1/2$, $x - y = 1/2$ e le loro immagini delimitano un quadrato con centro $O$. Prendi un quarto di esso, il triangolo con vertici $O$, $(1/2, 0)$ e $(0, 1/2)$. La sua area è $1/8$.
:::

::: hint exr:wpg-compute-name
Le risposte sono p4g con la base ridotta $(-1, 0)$, $(0, 1)$ di un reticolo quadrato, e p31m con la base ridotta $(1, 0)$, $(-1/2, \sqrt{3}/2)$ di un reticolo esagonale. Nell'ultimo caso $(S_0, (0, 1/2))$ coniuga $R_{\pi/2}$ in una rotazione attorno a $(0, 1/2)$, e il prodotto di $R_{\pi/2}$ per questa rotazione è la traslazione di vettore $(-1/2, -1/2)$, che non appartiene a $\mathbb{Z}^2$.
:::

::: hint exr:wpg-fedorov
L'articolo è in russo. [@schattschneider1978] dà la storia e una tabella dei nomi in diverse notazioni.
:::

::: hint exr:wpg-polya-motif
I punti con stabilizzatore non banale stanno su un numero finito di specchi e centri di rotazione in ogni cella, quindi la maggior parte dei punti ha stabilizzatore banale. Una simmetria del disegno manda il motivo in $P$ in un motivo $g(\text{motif})$, e il motivo non ha simmetrie.
:::

::: hint exr:wpg-full-symbols
Il simbolo completo di pmg è p2mg. Ogni posizione dopo la cifra corrisponde a una direzione della cella.
:::

::: hint exr:wpg-cost-list
Una stella costa $1$ e ogni cifra almeno $1/4$, quindi una parola ha al massimo due stelle e croci insieme, oppure un $\mathrm{o}$. Poi elenca le cifre che possono completare il costo fino a $2$: per la parola senza stelle, i costi $(n - 1)/n$ devono sommare a $2$.
:::
