---
title: Dischi e sfere
source: content/G9-differential-topology/09-h-cobordism-theorem/07-hcob-spheres.md
source_hash: "ebb9cd6e"
translator: agent
reviewed_by: ""
---

Come si riconosce un disco? Ogni varietà compatta con un singolo 0-manico e nessun altro manico è un disco. Ma chi ci dà una decomposizione di questo tipo? Il teorema dell'h-cobordismo la trova a partire dall'omologia.

## Dischi

::: theorem thm:hcob-disc (Riconoscere un disco) {lean="none: Mathlib has no handle decompositions"}
Sia $M$ una varietà compatta di dimensione $n \geq 6$ con bordo. Siano $M$ e $\partial M$ semplicemente connesse, e abbia $M$ l'omologia di un punto. Allora $M$ è diffeomorfa a $D^n$.
:::

::: proof
Sia $B$ un disco chiuso nell'interno di $M$, e sia $W = M \setminus \operatorname{int} B$. Questo è un cobordismo da $V = \partial B \cong S^{n-1}$ a $V' = \partial M$. Tutti e due gli estremi sono semplicemente connessi. La varietà $W$ è un retratto per deformazione di $M$ privata del centro di $B$. Un punto ha codimensione $n \geq 3$, quindi $\pi_1(W) \cong \pi_1(M) = 1$ per la @prop:trnv-complement nell'interno di $M$. Per escissione (@thm:exc-excision, con un disco leggermente più grande) $H_*(W, V) \cong H_*(M, B)$, e questo è $0$, poiché $M$ e $B$ hanno l'omologia di un punto. Quindi il @thm:hcob-h-cobordism dà un diffeomorfismo da $W$ a $S^{n-1} \times [0, 1]$ che è l'identità su $V$. Quindi $M$ è $B$ con un collare esterno, e questo è un disco.
:::

La condizione su $\partial M$ è necessaria e non è conseguenza delle altre. Per $n \geq 3$ il bordo di un disco è semplicemente connesso. In dimensione $4$ esistono varietà compatte contraibili il cui bordo non è semplicemente connesso (@exr:hcob-mazur), quindi queste non sono dischi. L'esempio successivo mostra che cosa fa un fattore $[0, 1]$ a una varietà di questo tipo.

::: example ex:hcob-contractible-product (Una varietà contraibile per un intervallo)
Sia $M$ una varietà compatta contraibile di dimensione $m \geq 5$. Rendi lisci gli spigoli di $M \times [0, 1]$ (@prop:tubn-corners). Il risultato è contraibile. Il suo bordo è fatto di $M \times 0$, $M \times 1$ e del collare $\partial M \times [0, 1]$ fra essi, quindi è formato da due copie di $M$ incollate lungo $\partial M$. Per l'@exr:hcob-contractible il bordo $\partial M$ ha l'omologia di $S^{m-1}$, quindi è connesso. Per il teorema di van Kampen (@thm:svk-van-kampen) il gruppo dell'unione è generato dai gruppi delle due copie di $M$, e questi sono banali. Quindi il bordo è semplicemente connesso, qualunque sia il gruppo di $\partial M$. La dimensione $m + 1$ è almeno $6$, e per il @thm:hcob-disc
$$ M \times [0, 1] \cong D^{m+1} . $$ {#eq:hcob-times-interval}
Quindi $M$ sta in $S^m = \partial D^{m+1}$. Se $\partial M$ non è semplicemente connesso, allora $M$ non è un disco, ma $M \times [0, 1]$ lo è.
:::

## Sfere

::: definition def:hcob-homotopy-sphere (Sfera di omotopia) {lean="none: Mathlib states the conjecture for manifolds that are homotopy equivalent to a sphere and has no name for them"}
Sia $n \geq 2$. Una **sfera di omotopia** di dimensione $n$ è una $n$-varietà chiusa, semplicemente connessa, con i gruppi di omologia di $S^n$.
:::

Il nome ha una motivazione che enunciamo senza dimostrazione. Per i teoremi di Hurewicz e Whitehead una varietà di questo tipo è omotopicamente equivalente a $S^n$ [@hatcher2002, Sezione 4.2]. La questione se sia anche omeomorfa a $S^n$ è la **congettura generalizzata di Poincaré**. Per $n = 3$ essa risale a Poincaré [@poincare1904].

Il teorema successivo si ottiene ritagliando due dischi, come nella @fig:hcob-two-discs.

::: theorem thm:hcob-poincare (Smale) {lean="none: Mathlib has the statement of the conjecture as a wanted result, without a proof"}
Sia $\Sigma$ una sfera di omotopia di dimensione $n \geq 6$.

1. Per ogni embedding liscio $f \colon D^n \to \Sigma$ il complementare $\Sigma \setminus f(\operatorname{int} D^n)$ è diffeomorfo a $D^n$.
2. Esiste un diffeomorfismo $\varphi$ di $S^{n-1}$ tale che $\Sigma \cong D^n \cup_\varphi D^n$.
3. $\Sigma$ è omeomorfa a $S^n$.
:::

::: proof
*Parte 1.* Il complementare $M$ è una varietà compatta con bordo $S^{n-1}$, che è semplicemente connesso. Per l'@exr:hcob-minus-disc $M$ è semplicemente connessa e ha l'omologia di un punto. Quindi si applica il @thm:hcob-disc.

*Parte 2.* Per il @cor:tubn-cut $\Sigma$ si ottiene incollando $f(D^n)$ e $M$ lungo i loro bordi. Tutti e due sono dischi. Per la parte 2 della @prop:tubn-isotopic-gluing i diffeomorfismi a $D^n$ trasformano l'applicazione di incollaggio in un diffeomorfismo $\varphi$ di $S^{n-1}$.

*Parte 3.* La sfera $S^n$ è $D^n \cup_{\mathrm{id}} D^n$, due emisfere. Definiamo
$$ D^n \cup_\varphi D^n \to D^n \cup_{\mathrm{id}} D^n , \qquad x \mapsto x \ \text{ sul primo disco,} \qquad \rho u \mapsto \rho \, \varphi^{-1}(u) \ \text{ sul secondo,} $$ {#eq:hcob-cone}
dove $0 \leq \rho \leq 1$ e $u \in S^{n-1}$. Un punto $u$ del primo disco è incollato a $\varphi(u)$ del secondo, e tutti e due vanno in $u$. Quindi l'applicazione è ben definita. È continua e biiettiva, e gli spazi sono compatti di Hausdorff. Quindi è un omeomorfismo.
:::

::: figure fig:hcob-two-discs {fig=g9-hcob-two-discs width=1.0}
Una sfera di omotopia. (a) Due dischi piccoli $B_1$ e $B_2$ e il cobordismo $W$ fra i loro bordi. (b) $W$ è un cilindro, quindi la sfera è un disco in basso, un cilindro e un disco in alto. (c) Il cilindro viene aggiunto a un disco. I due dischi sono incollati con un diffeomorfismo $\varphi$ della sfera $S^{n-1}$.
:::

L'omeomorfismo @eq:hcob-cone manda raggi in raggi. Al centro del secondo disco è liscio solo se $\varphi^{-1}$ è la restrizione di un'applicazione lineare. Infatti la derivata in $\mathbf{0}$ sarebbe un'applicazione lineare che coincide con $\varphi^{-1}$ sulla sfera unitaria. Potremmo cercare un'altra applicazione che sia liscia. Ma il diffeomorfismo $\varphi$ potrebbe essere di un tipo che non si prolunga affatto a un diffeomorfismo del disco. Il Capitolo 10 mostra che ciò accade per $n = 7$. Quindi «omeomorfa» è la parola giusta nella parte 3.

*Dimensione 5.* La dimostrazione non funziona per $n = 5$, poiché $W$ ha dimensione $5$. Il risultato è comunque valido, e anche di più: ogni sfera di omotopia di dimensione $5$ è diffeomorfa a $S^5$. Enunciamo ciò senza una dimostrazione completa. Kervaire e Milnor dimostrano che una $\Sigma$ di questo tipo è il bordo di una 6-varietà compatta contraibile [@kervairemilnor1963]. Per il @thm:hcob-disc quella varietà è $D^6$, quindi $\Sigma \cong S^5$. Il passo mancante è il teorema sul bordo, e richiede la chirurgia insieme a fatti sui gruppi di omotopia delle sfere.

## H-cobordanti e diffeomorfi

::: corollary cor:hcob-diffeomorphic (Classi di varietà) {lean="none: Mathlib has no cobordism relation"}
Siano $V$ e $V'$ varietà chiuse, semplicemente connesse, della stessa dimensione, almeno $5$.

1. $V$ e $V'$ sono h-cobordanti esattamente quando sono diffeomorfe.
2. Siano tutte e due orientate. Esiste un h-cobordismo orientato $W$ con $\partial W = V' - V$ esattamente quando esiste un diffeomorfismo $V \to V'$ che conserva l'orientazione.
:::

::: proof
*Parte 1.* Se $W$ è un h-cobordismo, allora $\pi_1(W) \cong \pi_1(V) = 1$, e $H_*(W, V) = 0$. La dimensione di $W$ è almeno $6$. Quindi $V \cong V'$ per il @thm:hcob-h-cobordism. Sia ora $g \colon V \to V'$ un diffeomorfismo. Il cilindro $[0, 1] \times V$ è un h-cobordismo con estremi $0 \times V$ e $1 \times V$, e $(1, x) \mapsto g(x)$ identifica il secondo estremo con $V'$.

*Parte 2.* Dotiamo $[0, 1] \times V$ dell'orientazione prodotto. In $1 \times V$ la direzione esterna è il primo vettore di base, quindi questo estremo ha l'orientazione di $V$. L'altro estremo ha quella opposta. Quindi per un diffeomorfismo $g$ che conserva l'orientazione il cilindro è un h-cobordismo orientato. Viceversa sia $W$ un h-cobordismo di questo tipo. Il diffeomorfismo $\Psi \colon W \to [0, 1] \times V$ è $x \mapsto (0, x)$ su $V$. Tutte e due le orientazioni danno $-V$ lì, e $W$ è connessa, quindi $\Psi$ conserva l'orientazione. Allora la conserva anche sull'altro estremo, e manda $V'$ in $1 \times V$.
:::

Ecco a che cosa serve un h-cobordismo. Un diffeomorfismo è difficile da costruire, ma un h-cobordismo si può costruire con la chirurgia e verificare con l'omologia. Nel Capitolo 10 le sfere di omotopia di una data dimensione formano un gruppo, con l'h-cobordismo come relazione di equivalenza. Per questo corollario il gruppo le classifica a meno di diffeomorfismo a partire dalla dimensione $5$.

## Perché è necessario il gruppo fondamentale

::: example ex:hcob-homology-sphere (Una sfera di omologia senza due dischi)
*Una 3-varietà.* Le rotazioni dell'icosaedro formano il gruppo $A_5$ con $60$ elementi. I quaternioni unitari $S^3$ si mandano sulle rotazioni di $\mathbb{R}^3$, due a uno, e la controimmagine di questo gruppo è un gruppo $\Gamma$ con $120$ elementi. Affermiamo che $\Gamma$ è uguale al suo gruppo commutatore $[\Gamma, \Gamma]$. Il gruppo $A_5$ è semplice e non commutativo, quindi $[\Gamma, \Gamma]$ si manda in modo suriettivo su $A_5$. Tre rotazioni di metà giro attorno ad assi ortogonali appartengono ad $A_5$, e le loro controimmagini $\pm\mathbf{i}$, $\pm\mathbf{j}$, $\pm\mathbf{k}$ stanno in $\Gamma$. Il commutatore di $\mathbf{i}$ e $\mathbf{j}$ è $-1$. Quindi $[\Gamma, \Gamma]$ contiene tutte e due le controimmagini di ogni elemento, ed è $\Gamma$. (Facciamo ruotare l'icosaedro in modo che questi assi siano gli assi coordinati.)

Le moltiplicazioni a sinistra per $\Gamma$ su $S^3$ non hanno punti fissi e conservano l'orientazione. Quindi $P = S^3/\Gamma$ è una 3-varietà chiusa e orientata con $\pi_1(P) \cong \Gamma$ (@thm:covr-orbit). Allora $H_1(P) = \Gamma/[\Gamma, \Gamma] = 0$, e $H_2(P) \cong H^1(P) = 0$. Quindi $P$ ha l'omologia di $S^3$ e non è una sfera. È la varietà di Poincaré.

*Dimensioni superiori.* Sia $P^\circ$ la varietà $P$ privata di una palla aperta, e sia $k \geq 3$. Rendi lisci gli spigoli di $P^\circ \times D^k$ e prendi il bordo
$$ \Sigma = P^\circ \times S^{k-1} \ \cup \ S^2 \times D^k , \qquad \dim \Sigma = k + 2 . $$ {#eq:hcob-thick-poincare}
La varietà $P^\circ$ ha l'omologia di un punto, per la successione esatta della coppia $(P, P^\circ)$. Quindi ce l'ha anche $P^\circ \times D^k$, e per l'@exr:hcob-contractible $\Sigma$ ha l'omologia di una sfera. Il suo gruppo fondamentale deriva dal teorema di van Kampen. I pezzi $S^2 \times D^k$ e $S^2 \times S^{k-1}$ sono semplicemente connessi, e $\pi_1(P^\circ \times S^{k-1}) \cong \pi_1(P^\circ) \cong \pi_1(P) = \Gamma$. Quindi $\pi_1(\Sigma) \cong \Gamma$.

*Il cobordismo.* Togli due dischi aperti disgiunti da $\Sigma$. Il resto $W$ è un cobordismo da $S^{k+1}$ a $S^{k+1}$. Per $k \geq 4$ la dimensione è almeno $6$, gli estremi sono semplicemente connessi, e $H_*(W, V) = 0$, come nella dimostrazione del @thm:hcob-disc. Una sola ipotesi del @thm:hcob-h-cobordism non è verificata: $\pi_1(W) \cong \Gamma$. E $W$ non è un cilindro, poiché un cilindro su una sfera è semplicemente connesso. Quindi $\Sigma$ è una sfera di omologia che non è formata da due dischi.
:::

::: check chk:hcob-spheres
1. Sia $M$ una 6-varietà compatta, semplicemente connessa, con $\partial M = S^5$ e $H_3(M) = \mathbb{Z}^2$. Quale passo della dimostrazione del @thm:hcob-disc non funziona?
2. Sia $\varphi$ la restrizione di un'applicazione lineare. Perché l'@eq:hcob-cone è liscia sul secondo disco?
3. Dove il @cor:hcob-diffeomorphic usa la dimensione $5$?
4. Nell'@ex:hcob-homology-sphere, perché si prende $k \geq 3$ nel calcolo di $\pi_1(\Sigma)$?
:::
