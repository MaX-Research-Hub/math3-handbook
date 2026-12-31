---
title: Rango e piatti massimali
source: content/G8-riemannian-geometry/11-symmetric-spaces/08-rsym-rank.md
source_hash: "f501b7d9"
translator: agent
reviewed_by: ""
---

In $\mathcal{P}_n$ le matrici diagonali si comportano come $\mathbb{R}^n$: $\operatorname{diag}(e^{x_1}, \dots, e^{x_n})$ e $\operatorname{diag}(e^{y_1}, \dots, e^{y_n})$ hanno distanza $|x - y|$. Quanto grande può essere una parte così piatta?

::: definition def:rsym-rank (Piatti e rango)
Sia $M$ uno spazio simmetrico. Un *piatto* di dimensione $k$ è un'immersione isometrica $f \colon \mathbb{R}^k \to M$ che trasforma rette in geodetiche. Chiamiamo piatto anche la sua immagine. È un **piatto massimale** se non esiste un piatto $f' \colon \mathbb{R}^m \to M$ con $m > k$ e $f = f'|_{\mathbb{R}^k}$. Il **rango di uno spazio simmetrico** è la massima dimensione di un piatto.
:::

Ogni geodetica è un piatto, quindi il rango è almeno $1$ se $\dim M \ge 1$. Scrivi $M = G/K$ con una coppia simmetrica effettiva, e questo è sempre possibile per la @prop:rsym-converse. Un sottospazio $\mathfrak{a} \subseteq \mathfrak{p}$ è *abeliano* se $[X, Y] = 0$ per ogni $X, Y \in \mathfrak{a}$.

::: lemma lem:rsym-flats (I piatti sono sottospazi abeliani)
Per ogni $\mathfrak{a} \subseteq \mathfrak{p}$ abeliano l'applicazione $\mathfrak{a} \to M$, $X \mapsto \exp(X)o$, è un piatto. Ogni piatti $f$ con $f(0) = o$ ha questa forma, con $\mathfrak{a} = df_0(\mathbb{R}^k)$.
:::

::: proof
Sia $\mathfrak{a}$ abeliano e siano $X, Y \in \mathfrak{a}$. Allora $\exp(X + tY)o = \exp(X)\exp(tY)o$. Questa è una geodetica con velocità $d(\exp X)Y$ in $t = 0$. Quindi le rette vanno in geodetiche, e la derivata dell'applicazione in $X$ è l'applicazione isometrica $d(\exp X)$ su $\mathfrak{a}$.

Viceversa, sia $f$ un piatto con $f(0) = o$ e $\mathfrak{a} = df_0(\mathbb{R}^k)$. Le rette per $0$ vanno nelle geodetiche $\exp(tX)o$ con $X \in \mathfrak{a}$, quindi $f$ è $X \mapsto \exp(X)o$ dopo l'identificazione $df_0$. Intorno a $0$ l'immagine è una sottovarietà totalmente geodetica con curvatura $0$. Per il @thm:rcur-gauss-codazzi si ha $R(X, Y)Z = 0$ per $X, Y, Z \in \mathfrak{a}$. Sia $U = [X, Y]$. Allora $[Y, U] = -[U, Y] = R(X, Y)Y = 0$, e $B(U, U) = B(X, [Y, U]) = 0$. Quindi $U = 0$ per il @lem:rsym-killing.
:::

Quindi il rango è la massima dimensione di un sottospazio abeliano di $\mathfrak{p}$, e i piatti massimali per $o$ corrispondono a sottospazi abeliani massimali.

::: pitfall pit:rsym-zero-curvature (Un piano con curvatura nulla)
In $S^2 \times \mathbb{H}^2$ siano $X = X_1 + X_2$ e $Y = Y_1 + Y_2$, dove $X_1, Y_1$ e $X_2, Y_2$ sono ortonormali nei fattori. Le curvature $1$ e $-1$ si cancellano, e $K(X, Y) = 0$. Ma $[X, Y] \ne 0$, e nessun piatto ha questo piano tangente. Per il tipo compatto e quello non compatto $K(X, Y) = 0$ basta (@thm:rsym-types).
:::

## Tutti i piatti massimali sono uguali

::: lemma lem:rsym-regular (Elementi regolari)
Sia $\mathfrak{a}$ un sottospazio abeliano massimale di $\mathfrak{p}$. Esiste un $H \in \mathfrak{a}$ tale che ogni $X \in \mathfrak{p}$ con $[H, X] = 0$ appartiene a $\mathfrak{a}$.
:::

::: proof
Per $A \in \mathfrak{a}$, l'applicazione $(\operatorname{ad} A)^2 X = -R(X, A)A$ su $\mathfrak{p}$ è simmetrica, per le simmetrie di $R$. Queste applicazioni commutano tra loro, perché $\mathfrak{a}$ è abeliano. Quindi $\mathfrak{p}$ ha una base $e_1, \dots, e_m$ con $(\operatorname{ad} A)^2 e_j = q_j(A)e_j$ per ogni $A \in \mathfrak{a}$, dove $q_j$ è una forma quadratica su $\mathfrak{a}$.

Se $q_j = 0$, allora $e_j \in \mathfrak{a}$. Infatti sia $A \in \mathfrak{a}$ e $U = [e_j, A] \in \mathfrak{k}$. Allora $[A, U] = -(\operatorname{ad} A)^2 e_j = 0$ e $B(U, U) = B(e_j, [A, U]) = 0$, quindi $U = 0$. Quindi $\mathfrak{a} + \mathbb{R}e_j$ è abeliano, ed è $\mathfrak{a}$ per massimalità.

Gli zeri delle altre forme $q_j$ non coprono $\mathfrak{a}$. Scegli $H$ con $q_j(H) \ne 0$ ogni volta che $q_j \ne 0$. Se $X = \sum x_j e_j$ e $[H, X] = 0$, allora $q_j(H)x_j = 0$ per ogni $j$. Quindi $X$ è una combinazione degli $e_j$ con $q_j = 0$.
:::

::: theorem thm:rsym-maximal-flats (Piatti massimali)
Sia $M = G/K$ con una coppia simmetrica effettiva, e sia $K_0$ la componente di $e$ in $K$.

1. Se $\mathfrak{a}$ e $\mathfrak{a}'$ sono sottospazi abeliani massimali di $\mathfrak{p}$, esiste un $k \in K_0$ tale che $\mathrm{Ad}(k)\mathfrak{a} = \mathfrak{a}'$.
2. Ogni geodetica di $M$ sta in un piatto massimale, e ogni piatto massimale ha la dimensione del rango. Per due piatti massimali e un punto su ognuno esiste un elemento di $G$ che trasforma un piatto e il punto nell'altro.
:::

*Piano:* seguiamo Hunt [@hunt1956b] e ruotiamo $\mathfrak{a}$ finché un elemento regolare si avvicina il più possibile a un elemento regolare di $\mathfrak{a}'$.

::: proof
*Parte 1.* Sia $H \in \mathfrak{a}$ e $H' \in \mathfrak{a}'$ regolari come nel @lem:rsym-regular. La funzione $\varphi(k) = B(\mathrm{Ad}(k)H, H')$ sul gruppo compatto $K_0$ ha un massimo in un certo $k$. Sia $X = \mathrm{Ad}(k)H$. Per $U \in \mathfrak{k}$ la derivata di $t \mapsto \varphi(\exp(tU)k)$ in $0$ si annulla: $0 = B([U, X], H') = B(U, [X, H'])$. Qui $[X, H'] \in \mathfrak{k}$, e $B$ è definita negativa su $\mathfrak{k}$. Quindi $[X, H'] = 0$, e $X \in \mathfrak{a}'$ perché $H'$ è regolare. Ora $\mathfrak{a}'$ è abeliano, quindi tutti i suoi elementi commutano con $X = \mathrm{Ad}(k)H$. Gli elementi di $\mathfrak{p}$ che commutano con $\mathrm{Ad}(k)H$ appartengono ad $\mathrm{Ad}(k)\mathfrak{a}$. Quindi $\mathfrak{a}' \subseteq \mathrm{Ad}(k)\mathfrak{a}$, e tutti e due sono massimali. Quindi sono uguali.

*Parte 2.* Una geodetica è $g\exp(tX)o$ per un qualche $g \in G$ e $X \in \mathfrak{p}$. Un sottospazio abeliano massimale che contiene $X$ dà il piatto. Per la parte 1 tutti i sottospazi abeliani massimali hanno una sola dimensione. Porta i due punti a $o$ con elementi di $G$, e poi porta i piatti con un elemento di $K_0$.
:::

Quindi per un $\mathfrak{a}$ fissato ogni $X \in \mathfrak{p}$ sta in un qualche $\mathrm{Ad}(k)\mathfrak{a}$.

::: example ex:rsym-spectral (Due teoremi sulle matrici)
Per $\mathcal{P}_n^1$ sia $\mathfrak{a}$ l'insieme delle matrici diagonali di traccia $0$. Una matrice che commuta con una matrice diagonale a $n$ elementi distinti è diagonale. Quindi $\mathfrak{a}$ è abeliano massimale, e il rango è $n - 1$. Il teorema dice che ogni matrice simmetrica è $kDk^{\mathsf{T}}$ con $k \in \mathrm{SO}(n)$ e $D$ diagonale: il teorema spettrale. La @fig:rsym-flats mostra due dei piatti per $n = 3$.

Per la grassmanniana dei $p$-piani orientati con $p \le q$, lo spazio $\mathfrak{p}$ è formato dalle matrici $\begin{pmatrix} 0 & -C^{\mathsf{T}} \\ C & 0 \end{pmatrix}$ con una matrice $C$ di tipo $q \times p$. Quelle con $C_{ij} = 0$ per $i \ne j$ formano un sottospazio abeliano $\mathfrak{a}$ di dimensione $p$. Sia $C \in \mathfrak{a}$ con gli elementi $c_1 > \dots > c_p > 0$, e sia $D$ un elemento che commuta con essa. Questo significa che $C^{\mathsf{T}}D$ e $CD^{\mathsf{T}}$ sono simmetriche. Quindi $c_iD_{ij} = c_jD_{ji}$ e $c_iD_{ji} = c_jD_{ij}$ per $i, j \le p$, e $D_{ij} = 0$ per $i > p$. Se $i \ne j$, allora $(c_i^2 - c_j^2)D_{ij} = 0$, quindi $D_{ij} = 0$. Quindi $D \in \mathfrak{a}$, e il rango è $\min(p, q)$. Il teorema dice che ogni $C$ è $lDm^{\mathsf{T}}$ con rotazioni $l$, $m$ e una diagonale $D$: la decomposizione ai valori singolari.
:::

::: figure fig:rsym-flats {fig=g8-rsym-flats width=0.85}
Due piatti massimali di $\mathcal{P}_3^1$ per $1$, nello spazio delle matrici $V = \log A$. Gli assi sono $\operatorname{diag}(1, -1, 0)/\sqrt{2}$, $\operatorname{diag}(1, 1, -2)/\sqrt{6}$ e $S$ con gli elementi $\frac{1}{\sqrt{2}}$ in $(1, 2)$ e $(2, 1)$. Un piatto è $\mathfrak{a}$, le matrici diagonali. L'altro è $\mathrm{Ad}(k)\mathfrak{a}$ per la rotazione $k$ di $30°$ nelle prime due coordinate. Si incontrano in una retta con angolo $60°$. Sulle linee spesse due autovalori sono uguali, e dividono ogni piano in sei settori.
:::

L'elemento $H$ del lemma sta fuori dalle linee spesse.

## Gruppi compatti

Sia $U$ un gruppo compatto connesso di matrici con una metrica biinvariante, e $M = (U \times U)/U$ come nell'@ex:rsym-group-pair. I sottospazi abeliani di $\mathfrak{p} = \{(X, -X)\}$ corrispondono ai sottospazi abeliani $\mathfrak{t}$ dell'algebra di Lie $\mathfrak{u}$. Se $\mathfrak{t}$ è massimale, sia $T$ la chiusura di $\exp \mathfrak{t}$. È un gruppo abeliano compatto e connesso, e un gruppo di Lie per il @thm:lgp-closed-subgroup. La sua algebra di Lie è abeliana e contiene $\mathfrak{t}$, quindi è $\mathfrak{t}$, e $T = \exp\mathfrak{t}$ è un toro. Nessun toro più grande di $U$ lo contiene. Quindi il rango dello spazio simmetrico $U$ è la dimensione di un toro massimale, e i piatti massimali per $1$ sono i tori massimali. Sono tutti coniugati. Se la coppia è effettiva, questo è il @thm:rsym-maximal-flats. In generale l'@exr:rsym-tori ripete la dimostrazione con la metrica al posto di $B$. Per $\mathrm{SU}(n)$ le matrici diagonali danno il rango $n - 1$. La @fig:rsym-table confronta questo con altri spazi.

::: figure fig:rsym-table {fig=g8-rsym-table width=0.95}
Rango e dimensione degli spazi simmetrici della tabella nella Sezione 11.7 fino a dimensione $24$. I punti con lo stesso rango sono spostati un po' in verticale. Lo spazio duale ha lo stesso rango e la stessa dimensione.
:::

::: check chk:rsym-rank
1. Qual è il rango di $S^2 \times \mathbb{H}^2$, e del toro piatto $T^2$?
2. Quali $H$ nello spazio diagonale $\mathfrak{a}$ per $\mathcal{P}_3^1$ non sono regolari?
3. Il rango di $\mathcal{P}_n$ è $n$. Quale fattore della @prop:rsym-spd-one fa la differenza rispetto a $\mathcal{P}_n^1$?
:::
