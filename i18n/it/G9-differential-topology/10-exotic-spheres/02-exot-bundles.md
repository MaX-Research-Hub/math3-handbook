---
title: Fibrati sulla 4-sfera
source: content/G9-differential-topology/10-exotic-spheres/02-exot-bundles.md
source_hash: "29cbd48a"
translator: agent
reviewed_by: ""
---

Le circonferenze massime della forma $\{(e^{i\theta}z_1, e^{i\theta}z_2)\}$ ricoprono $S^3$, e lo spazio di queste circonferenze è $S^2$. Questa è l'applicazione di Hopf $S^3 \to S^2$. Con i quaternioni al posto dei numeri complessi si ottiene un'applicazione $S^7 \to S^4$ le cui fibre sono 3-sfere. Le varietà di Milnor sono altri fibrati con la stessa fibra e la stessa base.

## I quaternioni come applicazioni di incollaggio

Scrivi $\mathbb{H}$ per i quaternioni dell'@eq:lgp-hamilton, $S^3$ per il gruppo dei [[unit-quaternion-group|quaternioni unitari]] e $\bar{x}$ per il coniugato di $x$. Il prodotto è associativo e non commutativo, e $|xy| = |x||y|$. Per $x \neq 0$ l'inverso è $x^{-1} = \bar{x}/|x|^2$. La parte reale soddisfa $\operatorname{Re}(xy) = \operatorname{Re}(yx)$. Quindi $\operatorname{Re}(xyx^{-1}) = \operatorname{Re}(y)$.

La sfera $S^4$ è formata da due copie di $\mathbb{H} = \mathbb{R}^4$, con coordinate $u$ e $u'$. Per $u \neq 0$ sono incollate con $u' = u/|u|^2$. Per interi $h$ e $j$ sia
$$ (u, v) \sim (u', v') = \left( \frac{u}{|u|^2} , \ \frac{u^h v u^j}{|u|^{h+j}} \right) \qquad (u \neq 0) . $$ {#eq:exot-gluing}
Le potenze di $u$ stanno su tutti e due i lati di $v$. Questa è la fonte di tutti gli esempi: l'ordine conta.

::: definition def:exot-milnor-bundle (Fibrati in sfere di Milnor) {lean="none: Mathlib has fibre bundles from cocycles but not these bundles over the 4-sphere"}
Siano $h$ e $j$ interi. Incolla due copie di $\mathbb{H} \times \mathbb{H}$ con l'@eq:exot-gluing. Il risultato è un fibrato vettoriale $E_{h,j} \to S^4$ di rango $4$. Il suo *fibrato in dischi* $W_{h,j}$ è l'insieme di tutti i vettori con $|v| \leq 1$. Il bordo
$$ M_{h,j} = \partial W_{h,j} = \{ |v| = 1 \} $$ {#eq:exot-milnor-manifold}
è il **fibrato in sfere di Milnor** con i numeri $h$ e $j$.
:::

Dobbiamo verificare quattro cose.

*È un fibrato vettoriale.* Per $u \neq 0$ l'applicazione $v \mapsto u^hvu^j/|u|^{h+j}$ è lineare, è invertibile e dipende in modo liscio da $u$. Ci sono solo due carte, quindi la condizione di cociclo è vuota, e il @thm:vbd-cocycle dà il fibrato. In particolare $E_{h,j}$ è uno spazio di Hausdorff.

*La norma è ben definita.* Poiché $|v'| = |v|$, la funzione $|v|^2$ è liscia su $E_{h,j}$. Il numero $1$ è un valore regolare. Quindi $W_{h,j}$ è una varietà di dimensione 8 con bordo $M_{h,j}$.

*È compatta.* $W_{h,j}$ è l'unione dei due compatti $|u| \leq 1$ e $|u'| \leq 1$.

*È orientabile.* Per quaternioni unitari $a$ e $b$ l'applicazione $v \mapsto avb$ di $\mathbb{R}^4$ ha determinante $\pm 1$. Questo segno è una funzione continua sullo spazio connesso $S^3 \times S^3$, e per $a = b = 1$ vale $1$. Quindi le fibre hanno un'unica orientazione in tutte e due le carte. La base $S^4$ è orientabile, e così anche la varietà $E_{h,j}$.

La @fig:exot-bundle mostra le due metà di $M_{h,j}$. Per $h + j = 0$ abbiamo incontrato la varietà nella Sezione 6.7. In questo capitolo il caso importante è $h + j = 1$.

::: figure fig:exot-bundle {fig=g9-exot-bundle width=1.0}
La varietà $M_{h,j}$ da due pezzi $D^4 \times S^3$. Ogni disco $D^4$ è una metà di $S^4$. Sopra il punto $u$ del bordo comune la fibra della prima metà è incollata alla fibra della seconda metà con $v \mapsto u^hvu^j$. Nella figura la base e la fibra hanno tutte e due dimensione $1$, al posto di $4$ e $3$.
:::

*Orientazioni.* Non fissiamo ora un'orientazione di $M_{h,j}$. Se $M$ è il bordo di una varietà orientata $W$, allora $M$ ha l'orientazione indotta dal bordo, e $-W$ ha bordo $-M$. Nella @sec:exot-invariant scegliamo l'orientazione di $W_{h,j}$ con la sua segnatura.

## L'esempio con il nome di Hopf

::: example ex:exot-hopf ($M_{1,0}$ è $S^7$)
Sia $S^7$ l'insieme di tutti gli $(a, b) \in \mathbb{H}^2$ con $|a|^2 + |b|^2 = 1$. Dove $b \neq 0$, sia $u = ab^{-1}$ e $v = b/|b|$. Dove $a \neq 0$, sia $u' = \overline{ba^{-1}}$ e $v' = a/|a|$. Se tutti e due sono diversi da $0$, allora $u^{-1} = ba^{-1}$. Quindi
$$ u' = \overline{u^{-1}} = \frac{u}{|u|^2} , \qquad v' = \frac{a}{|a|} = \frac{ab^{-1}}{|ab^{-1}|} \cdot \frac{b}{|b|} = \frac{uv}{|u|} . $$
Questa è l'@eq:exot-gluing per $h = 1$ e $j = 0$. Quindi abbiamo un'applicazione $S^7 \to M_{1,0}$. È un diffeomorfismo, poiché tutti e due i pezzi hanno un inverso liscio:
$$ (u, v) \mapsto \frac{(uv, \, v)}{\sqrt{1 + |u|^2}} , \qquad (u', v') \mapsto \frac{(v', \, \overline{u'}v')}{\sqrt{1 + |u'|^2}} . $$ {#eq:exot-hopf-inverse}
La proiezione $(a, b) \mapsto ab^{-1}$ su $S^4 = \mathbb{H} \cup \{\infty\}$ è l'applicazione di Hopf dei quaternioni. Due punti hanno la stessa immagine esattamente quando differiscono per un fattore a destra, $(aq, bq)$ con $q \in S^3$. Quindi ogni fibra è una 3-sfera.

*Il fibrato vettoriale.* L'insieme di tutti gli $(a\lambda, b\lambda)$ con $\lambda \in \mathbb{H}$ è una retta quaternionica in $\mathbb{H}^2$. Ognuna di queste rette è uno spazio vettoriale reale di dimensione $4$, e $S^4$ è lo spazio di tutte le rette. Le stesse formule, con $v = |(a, b)|\, b/|b|$ e $v' = |(a, b)|\, a/|a|$, mostrano che $E_{1,0}$ è il fibrato tautologico: la fibra sopra un punto è la retta stessa.
:::

## Omologia

Quali delle varietà $M_{h,j}$ hanno l'omologia di $S^7$? Per questo ci serve il grado di un'applicazione potenza.

::: lemma lem:exot-degree (Gradi di prodotti) {lean="none: Mathlib has no degree of maps between spheres"}
Siano $f, g \colon S^3 \to S^3$ continue, e sia $fg$ il prodotto $u \mapsto f(u)g(u)$ di quaternioni unitari. Allora $\deg(fg) = \deg f + \deg g$. Per ogni intero $m$ l'applicazione $u \mapsto u^m$ ha grado $m$.
:::

::: proof
Per il @thm:cup-kunneth e il @thm:coh-uct il gruppo $H_3(S^3 \times S^3)$ è $\mathbb{Z}^2$. Le due proiezioni $\mathrm{pr}_1$ e $\mathrm{pr}_2$ su $S^3$ danno le coordinate di una classe. Siano $\alpha$ e $\beta$ le classi di $S^3 \times 1$ e $1 \times S^3$. Allora $\alpha$ ha coordinate $(1, 0)$ e $\beta$ ha $(0, 1)$, quindi formano una base. L'applicazione $(f, g) \colon S^3 \to S^3 \times S^3$ manda $[S^3]$ in $\deg f \cdot \alpha + \deg g \cdot \beta$. La moltiplicazione $S^3 \times S^3 \to S^3$ è l'identità su $S^3 \times 1$ e su $1 \times S^3$. Quindi manda $\alpha$ e $\beta$ in $[S^3]$. Il prodotto $fg$ è la composizione delle due applicazioni, e questo dimostra la formula.

L'identità ha grado $1$. Per induzione $u^m$ ha grado $m$ per $m \geq 1$. Per $m = 0$ l'applicazione è costante. Per esponenti negativi usa $u^m \cdot u^{-m} = 1$. Il secondo membro ha grado $0$, quindi $u^{-m}$ ha grado $-m$.
:::

::: proposition prop:exot-homology-sphere (L'omologia di $M_{h,j}$) {lean="none: Mathlib has no computation of the homology of a sphere bundle"}
$M_{h,j}$ è una 7-varietà chiusa semplicemente connessa con
$$ H_3(M_{h,j}) \cong \mathbb{Z}/(h + j) , \qquad H_4(M_{h,j}) \cong \begin{cases} \mathbb{Z} & \text{per } h + j = 0 , \\ 0 & \text{altrimenti} , \end{cases} $$ {#eq:exot-homology}
$H_0 \cong H_7 \cong \mathbb{Z}$ e nessuna altra omologia. Quindi $M_{h,j}$ è una [[homotopy-sphere|sfera di omotopia]] esattamente quando $h + j = \pm 1$.
:::

::: proof
Sia $A$ la parte $|u| \leq 1$ di $M = M_{h,j}$ e $A'$ la parte $|u'| \leq 1$. Tutte e due sono $D^4 \times S^3$, e $A \cap A'$ è $S^3 \times S^3$ con coordinate $(u, v)$. In aperti leggermente più grandi questi tre sono retratti per deformazione.

*Il gruppo fondamentale.* $A$ e $A'$ sono semplicemente connessi, e $A \cap A'$ è connesso per archi. Per il @thm:svk-van-kampen $M$ è semplicemente connessa.

*I gradi 3 e 4.* Usa la successione del @thm:exc-mayer-vietoris. Contiene
$$ 0 \to H_4(M) \to H_3(A \cap A') \xrightarrow{\ \Phi\ } H_3(A) \oplus H_3(A') \to H_3(M) \to 0 . $$
Prendi la base $\alpha$, $\beta$ di $H_3(S^3 \times S^3)$ come sopra. La coordinata $v$ dà $H_3(A) \cong \mathbb{Z}$, e manda $\alpha$ in $0$ e $\beta$ in $1$. La coordinata $v' = u^hvu^j$ dà $H_3(A') \cong \mathbb{Z}$. Su $S^3 \times 1$ è l'applicazione $u \mapsto u^{h+j}$, di grado $h + j$ per il @lem:exot-degree. Su $1 \times S^3$ è l'identità. Quindi a meno del segno di una riga
$$ \Phi = \begin{pmatrix} 0 & 1 \\ h + j & 1 \end{pmatrix} , \qquad \det \Phi = -(h + j) . $$ {#eq:exot-mv-matrix}
Il conucleo è $\mathbb{Z}/(h+j)$. Il nucleo è $0$ per $h + j \neq 0$, e altrimenti è generato da $\alpha$.

*Gli altri gradi.* I gruppi di $A \cap A'$ sono $0$ nei gradi $1$, $2$, $4$ e $5$, e quelli di $A$ e $A'$ in tutti i gradi tranne $0$ e $3$. Quindi $H_k(M) = 0$ per $k = 1, 2, 5, 6$, e $H_7(M) \cong H_6(S^3 \times S^3) \cong \mathbb{Z}$.
:::

Il numero $h + j$ è a meno del segno il numero di Eulero di $E_{h,j}$, cioè il [[euler-number-of-bundle|numero di Eulero]]. Lo dimostri nell'@exr:exot-euler-number con una sezione che ha solo zeri isolati. Per l'omologia non ci serve.

D'ora in poi $h + j = 1$, e scriviamo
$$ k = h - j = 2h - 1 , \qquad h = \frac{1 + k}{2} , \qquad j = \frac{1 - k}{2} . $$ {#eq:exot-k}
Quindi $k$ è un intero dispari, e ogni intero dispari compare. Il caso $h + j = -1$ non dà varietà nuove, vedi l'@exr:exot-mirror-bundle.

::: check chk:exot-bundles
1. Scrivi l'@eq:exot-gluing per $M_{0,1}$ e trova un diffeomorfismo da $M_{0,1}$ a $S^7$.
2. Per quali $h$ e $j$ il gruppo $H_3(M_{h,j})$ ha due elementi?
3. Dove nella dimostrazione della @prop:exot-homology-sphere si usa che $u$ e $v$ hanno norma $1$?
4. Supponi che che i quaternioni siano commutativi. Perché ci sarebbe un solo fibrato per ogni valore di $h + j$?
:::
