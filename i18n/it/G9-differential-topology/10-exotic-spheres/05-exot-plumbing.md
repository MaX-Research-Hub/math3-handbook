---
title: Plumbing
source: content/G9-differential-topology/10-exotic-spheres/05-exot-plumbing.md
source_hash: "8d87e8a9"
translator: agent
reviewed_by: ""
---

I fibrati di Milnor hanno $H^4(W) = \mathbb{Z}$, quindi la segnatura di $W$ è solo $\pm 1$. La dimostrazione aveva bisogno della classe $p_1$ per arrivare a un numero diverso da $0$ modulo $7$. In questa sezione costruiamo una varietà $W$ con $p_1 = 0$ e segnatura $8$. Allora l'equazione dice $45 \cdot 8 = 360 = 7p_2$, e $7$ non divide $360$.

Per questo cerchiamo una forma unimodulare con segnatura $8$ e numeri pari sulla diagonale. Il suo rango è almeno $8$. Conosciamo una forma così di rango $8$: la matrice $E_8$ dell'@ex:hndl-e8. Lì un diagramma di otto nodi diede una 4-varietà con questa forma. Qui facciamo lo stesso con 4-sfere.

## Due fibrati e un quadrato

Siano $E_1$ ed $E_2$ i fibrati in dischi di due fibrati vettoriali orientati di rango $m$ su $S^m$, con $m \geq 2$. La fibra è $D^m$. Scegli un disco in ogni base e coordinate su di esso che conservino le orientazioni della base e della fibra e la lunghezza nella fibra. Così $E_i$ contiene un quadrato $D^m \times D^m$ con punti $(x, y)$, dove $x$ sta nella base e $y$ nella fibra.

::: definition def:exot-plumbing (Plumbing) {lean="none: Mathlib has no gluing of manifolds with boundary"}
Il **plumbing** di $E_1$ ed $E_2$ è lo spazio $E_1 \cup E_2$ in cui i due quadrati sono identificati da
$$ (x, y) \in E_1 \quad \sim \quad (y, x) \in E_2 . $$ {#eq:exot-plumbing}
Per un albero con un fibrato in dischi su $S^m$ in ogni vertice facciamo questo per ogni arco. I dischi in una base che appartengono ad archi diversi sono disgiunti.
:::

Così le direzioni di base di un fibrato sono le direzioni di fibra dell'altro, come nella @fig:exot-plumbing. Le due sezioni nulle si incontrano in un punto, il centro del quadrato, e lo fanno in modo trasversale.

::: figure fig:exot-plumbing {fig=g9-exot-plumbing width=1.0}
Plumbing nella dimensione più bassa, con intervalli al posto dei $m$-dischi. (a) Due fibrati in dischi, ognuno con un quadrato sopra un disco della sua base. (b) I quadrati sono identificati dopo uno scambio dei due fattori. Le sezioni nulle $S_1$ e $S_2$ si incontrano in un punto. (c) Il secondo fibrato fuori dal quadrato è un manico sul primo fibrato. La sua sfera di attaccamento è il bordo di una fibra.
:::

*La struttura liscia.* Lo spazio ha uno spigolo dove i bordi si incontrano. Non serve lisciare di nuovo, poiché il secondo fibrato è un manico. La sua base è $S^m = D_- \cup D_+$, dove $D_-$ è il disco del quadrato. Allora $E_2$ è $D_- \times D^m$ e $D_+ \times D^m$, incollati con $(s, z) \sim (s, c(s)z)$ per $s \in S^{m-1}$, con un'applicazione $c \colon S^{m-1} \to SO(m)$. La prima parte è il quadrato, e sta già in $E_1$. Quindi
$$ E_1 \cup E_2 = E_1 \cup_\varphi (D_+ \times D^m) , \qquad \varphi(s, c(s)z) = (x, y) = (z, s) . $$ {#eq:exot-plumbing-handle}
L'immagine di $\varphi$ è $D^m \times S^{m-1}$, una parte del bordo di $E_1$. Quindi il plumbing è $E_1$ con un $m$-manico, e il @lem:hndl-side dà la struttura liscia. Prendi il collare in $E_1$ lungo i raggi delle sue fibre, e il collare nel manico lungo i raggi di $D_+$. La sezione nulla di $E_2$ consta della fibra di $E_1$ sopra il centro del disco e dell'anima del manico. Con questi collari è una sfera liscia nel plumbing, e il suo fibrato normale è $E_2$ privato del bordo. La sfera di attaccamento è il bordo della fibra sopra il centro del disco.

*Orientazione.* Sia $m$ pari. L'applicazione $(x, y) \mapsto (y, x)$ di $\mathbb{R}^m \times \mathbb{R}^m$ scambia $m$ coppie di coordinate, quindi il suo determinante è $(-1)^m = 1$. Così se $E_1$ ed $E_2$ sono orientati con base e fibra, il plumbing ha un'orientazione che si accorda con tutte e due.

*Alberi.* Ordina i vertici di un albero in modo che ogni nuovo vertice sia unito esattamente a uno precedente. Il primo fibrato è $D_- \times D^m$ con un $m$-manico. Ogni fibrato successivo è un $m$-manico in più. Per l'@ex:tubn-disc-product un plumbing lungo un albero con $r$ vertici è un disco $D^{2m}$ con $r$ manici di indice $m$.

## La varietà con la forma $E_8$

Ora facciamo il plumbing lungo il grafo $E_8$ della @fig:exot-e8. Il fibrato in ogni vertice è il fibrato tangente di $S^4$. Ha numero di Eulero $\chi(S^4) = 2$. Non è banale, ma $TS^4 \oplus \varepsilon^1$ lo è.

::: proposition prop:exot-e8-plumbing (Il plumbing $E_8$) {lean="none: Mathlib has the determinant of the matrix but no plumbing of bundles"}
Sia $W$ il plumbing di otto copie del fibrato in dischi unitari di $TS^4$ lungo il grafo $E_8$, con l'orientazione di sopra. Sia $\Sigma_E = \partial W$.

1. $W$ è una 8-varietà compatta semplicemente connessa. Le otto sezioni nulle formano una base di $H_4(W)$. In questa base la forma di intersezione ha matrice $E_8$, e $\sigma(W) = 8$.
2. $p_1(TW) = 0$.
3. $\Sigma_E$ è una sfera di omotopia di dimensione $7$.
4. $\ell(\Sigma_E) = 6$. Quindi $\Sigma_E$ è una sfera esotica.
:::

::: proof
*Parte 1.* $W$ è $D^8$ con otto manici di indice $4$. Per il @lem:hndl-core è semplicemente connessa, e $H_k(W) = 0$ per $k \neq 0, 4$. Sia $W_i$ il plumbing dei primi $i$ fibrati. Poiché $H_3(W_{i-1}) = 0$, si ha $H_4(W_i)/H_4(W_{i-1}) \cong H_4(W_i, W_{i-1}) \cong \mathbb{Z}$, e l'anima del nuovo manico è un generatore. La sezione nulla $S_i$ incontra questo manico esattamente nell'anima. Quindi la classe di $S_i$ è un generatore del quoziente. Per induzione $[S_1], \dots, [S_8]$ formano una base di $H_4(W)$.

Per il @lem:hndl-form-count la forma conta le intersezioni. Uno spostamento di $S_i$ lungo una sezione di $TS^4$ dà $S_i \cdot S_i = \chi(S^4) = 2$, per l'@eq:oint-euler-zeros e il @thm:oint-poincare-hopf. Per un arco tra $i$ e $j$ le sfere si incontrano una volta, nel centro di un quadrato. Lì $S_i$ è il piano $x$, $S_j$ è il piano $y$, e $W$ ha l'orientazione di $(x, y)$. Quindi $S_i \cdot S_j = 1$. Senza un arco le sfere sono disgiunte. Questa è la matrice dell'@ex:hndl-e8. Il suo determinante è $1$, tutti i suoi pivot sono positivi, e la segnatura è $8$.

*Parte 2.* Poiché $H_3(W) = 0$, si ha $H^4(W) = \operatorname{Hom}(H_4(W), \mathbb{Z})$. Quindi una classe di grado $4$ è $0$ se la sua restrizione a ogni $S_i$ è $0$. Lungo $S_i$ il fibrato $TW$ è la somma di $TS_i$ e del fibrato normale, e tutti e due sono $TS^4$. Per l'@exr:vbd-tsn-sum $TS^4$ è banale dopo aver aggiunto un fibrato in rette banale. Quindi $p_1(TS^4 \oplus TS^4) = 0$.

*Parte 3, l'omologia.* Per dualità $H^k(W, \partial W) \cong H_{8-k}(W)$. Questo è $0$ tranne che per $k = 4$ e $k = 8$. I gruppi $H^k(W)$ sono $0$ tranne che per $k = 0$ e $k = 4$. Per la @prop:hndl-radical l'applicazione $J \colon H^4(W, \partial W) \to H^4(W)$ ha la matrice della forma in basi duali. Il determinante è $1$, quindi $J$ è un isomorfismo. La successione della coppia dà ora $H^k(\Sigma_E) = 0$ per $0 < k < 7$ e $H^7(\Sigma_E) \cong H^8(W, \partial W) = \mathbb{Z}$. Con $H^0(\Sigma_E) = \mathbb{Z}$, la dualità in $\Sigma_E$ mostra che ha l'omologia di $S^7$.

*Parte 3, il gruppo fondamentale.* Capovolgi la decomposizione. Per la @prop:hndl-dual $W$ si ottiene da $\Sigma_E \times [0, 1]$ con otto manici di indice $4$ e un manico di indice $8$. Per il @lem:hndl-core e il @thm:svk-van-kampen un manico di indice almeno $3$ non cambia il gruppo fondamentale. Quindi $\pi_1(\Sigma_E) \cong \pi_1(W) = 1$.

*Parte 4.* Per le parti 1 e 2, $\ell(\Sigma_E) = 2 \cdot 0 - 8 \equiv 6$ modulo $7$. Quindi $\Sigma_E$ non è diffeomorfa a $S^7$, con nessuna delle due orientazioni. Per il @thm:hcob-poincare è omeomorfa a $S^7$.
:::

::: figure fig:exot-e8 {fig=g9-exot-e8 width=0.9}
Il plumbing $E_8$. (a) Il grafo: un vertice centrale e tre bracci di lunghezze $1$, $2$ e $4$. Il numero in ogni vertice è il numero di Eulero del fibrato. (b) Le otto sezioni nulle. Due di esse si incontrano in un punto se i loro vertici sono uniti da un arco.
:::

La @fig:exot-e8 mostra il grafo e le otto sfere. Possiamo anche ragionare senza il numero $\ell$. Supponi che $\Sigma_E$ sia diffeomorfa a $S^7$. Allora un disco $D^8$ chiude $W$ in una varietà liscia $N$ con $\sigma(N) = 8$. Per il @lem:exot-signature-gluing $p_1^2[N] = 0$. Il teorema della segnatura dice $360 = 45 \cdot 8 = 7p_2[N]$. Ma $360 = 7 \cdot 51 + 3$.

*Lo stesso grafo un passo più in basso.* Con $TS^2$ al posto di $TS^4$ la costruzione dà la 4-varietà dell'@ex:hndl-e8. Il suo bordo ha l'omologia di $S^3$, ma non è semplicemente connesso. L'ultima parte della dimostrazione non funziona, poiché un manico di indice $2$ cambia il gruppo fondamentale.

*Quale delle due è?* Abbiamo quindi due costruzioni, e ci si può chiedere se $\Sigma_E$ è uno dei fibrati di Milnor. I numeri $\ell$ non lo escludono: $\ell(M_{4,-3}) = 48 \equiv 6$, con $k = 7$. Nella @sec:exot-table un numero più fine risponde alla domanda.

::: check chk:exot-plumbing
1. Fai il plumbing di due copie del fibrato in dischi di $TS^4$ lungo il grafo con un arco. Qual è la matrice della forma, e qual è $H_3$ del bordo?
2. Perché il plumbing lungo un grafo con un ciclo non è semplicemente connessa?
3. Perché la @prop:exot-e8-plumbing non vale per i fibrati in dischi di $\varepsilon^4$ al posto di $TS^4$? Quali parti non funzionano?
:::
