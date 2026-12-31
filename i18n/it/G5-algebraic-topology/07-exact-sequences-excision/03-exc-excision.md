---
title: Escissione
source: content/G5-algebraic-topology/07-exact-sequences-excision/03-exc-excision.md
source_hash: "ccb59689"
translator: agent
reviewed_by: ""
---

L'omologia relativa non vede quello che accade in profondità nel sottospazio. Puoi togliere sia da $X$ sia da $A$ un insieme che sta ben dentro $A$, e $H_n(X, A)$ non cambia. Questo è lo strumento che calcola l'omologia a pezzi. La sua dimostrazione taglia i simplessi singolari in pezzi piccoli, e così colma la prima lacuna della Sezione 7.1.

## Il teorema

::: theorem thm:exc-excision (Escissione) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Siano $Z \subseteq A \subseteq X$, con la chiusura di $Z$ dentro l'interno di $A$. Allora l'inclusione $(X \setminus Z, A \setminus Z) \to (X, A)$ induce isomorfismi $H_n(X \setminus Z, A \setminus Z) \to H_n(X, A)$ per ogni $n$. Equivalentemente, se $A, B \subseteq X$ e gli interni di $A$ e $B$ ricoprono $X$, allora l'inclusione $(B, A \cap B) \to (X, A)$ induce isomorfismi su tutti gli $H_n$.
:::

Questo è il **teorema di escissione** (@fig:exc-excision). Le due forme sono la stessa cosa con $B = X \setminus Z$. L'interno di $X \setminus Z$ è il complementare della chiusura di $Z$, quindi gli interni di $A$ e $B$ ricoprono $X$ esattamente quando la chiusura di $Z$ sta nell'interno di $A$. Inoltre $A \cap B = A \setminus Z$. La dimostrazione è alla fine della parte sulle catene piccole.

::: figure fig:exc-excision {fig=g5-exc-excision width=0.7}
Escissione. Lo spazio $X$ è la regione grande, il sottospazio $A$ è la regione ombreggiata e $Z$ è l'insieme scuro dentro $A$. La chiusura di $Z$ sta nell'interno di $A$, quindi puoi togliere $Z$ sia da $X$ sia da $A$ senza cambiare l'omologia relativa.
:::

## Suddivisione baricentrica

Un *simplesso* $[v_0, \dots, v_n]$ in $\mathbb{R}^N$ è l'involucro convesso di $n + 1$ punti affinemente indipendenti. Il suo *baricentro* è $b = \frac{1}{n + 1} (v_0 + \dots + v_n)$ e le sue facce sono i simplessi generati da sottoinsiemi non vuoti dei vertici.

::: definition def:exc-subdivision (Suddivisione baricentrica) {lean="none: Mathlib has no barycentric subdivision of singular chains"}
La **suddivisione baricentrica** di un simplesso $\Delta = [v_0, \dots, v_n]$ è l'insieme dei simplessi $[b(F_0), b(F_1), \dots, b(F_k)]$, dove $F_0 \subsetneq F_1 \subsetneq \dots \subsetneq F_k$ è una catena di facce di $\Delta$ e $b(F)$ è il baricentro di $F$. La suddivisione baricentrica di un complesso simpliciale è l'unione di quelle dei suoi simplessi.
:::

I $n$-simplessi della suddivisione di $\Delta$ sono le catene con $F_n = \Delta$ e $F_i$ di dimensione $i$, quindi ce ne sono $(n + 1)!$, uno per ogni ordine dei vertici. Ricoprono $\Delta$, e due che si incontrano hanno in comune una faccia. La suddivisione di un triangolo ha $7$ vertici, $12$ lati e $6$ triangoli, e la seconda suddivisione ne ha $25$, $60$ e $36$ (@fig:exc-subdivision). Il baricentro di $\Delta$ è il vertice $b(\Delta)$ di ogni $n$-simplesso. Gli altri vertici di quel simplesso generano un $(n - 1)$-simplesso della suddivisione di una faccia. Quindi la suddivisione di $\Delta$ è il cono da $b$ sulla suddivisione del suo bordo.

::: figure fig:exc-subdivision {fig=g5-exc-subdivision width=0.95}
Le suddivisioni baricentriche di un triangolo ai livelli $1$, $2$ e $3$. Il livello $1$ ha $7$ vertici, $12$ lati e $6$ triangoli, il livello $2$ ne ha $25$, $60$ e $36$, e il livello $3$ ne ha $121$, $336$ e $216$. Ogni conteggio dà $V - E + F = 1$. I triangoli si fanno più sottili, ma ogni diametro è al più $\frac{2}{3}$ del precedente.
:::

::: lemma lem:exc-diameter (Simplessi piccoli) {lean="none: the statement uses barycentric subdivision, which Mathlib does not have"}
Ogni simplesso della suddivisione baricentrica di un $n$-simplesso $\Delta$ ha diametro al massimo $\frac{n}{n + 1}$ volte il diametro di $\Delta$.
:::

::: proof
Per un punto $x$, la distanza da $x$ a un punto di un simplesso è una funzione convessa, quindi è massima in un vertice. Quindi il diametro di un simplesso è la massima distanza fra due suoi vertici. Due vertici di un simplesso della suddivisione sono baricentri $b(F)$ e $b(G)$ con $F \subseteq G$, e $b(F)$ sta in $G$. Quindi $|b(G) - b(F)| \le |b(G) - v|$ per un opportuno vertice $v$ di $G$. Se $G$ ha gli $m + 1$ vertici $w_0 = v, w_1, \dots, w_m$, allora
$$ |b(G) - v| = \Big| \frac{1}{m + 1} \sum_{i = 1}^{m} (w_i - v) \Big| \le \frac{m}{m + 1} \operatorname{diam} G \le \frac{n}{n + 1} \operatorname{diam} \Delta . $$
:::

Dopo $m$ suddivisioni, i simplessi hanno diametro al massimo $(\frac{n}{n + 1})^m \operatorname{diam} \Delta$, che tende a $0$.

## Catene piccole

Sia $\mathcal{U}$ una famiglia di sottospazi di $X$ i cui interni ricoprono $X$. Sia $C_n^{\mathcal{U}}(X)$ il sottogruppo di $C_n(X)$ generato dai simplessi singolari la cui immagine sta in un elemento di $\mathcal{U}$. Il bordo di una catena piccola è piccolo, quindi queste catene formano un sottocomplesso, con omologia $H_n^{\mathcal{U}}(X)$. La suddivisione taglia un simplesso in simplessi piccoli (@fig:exc-small-simplices).

::: proposition prop:exc-small-chains (Bastano le catene piccole) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
L'inclusione $\iota \colon C_\bullet^{\mathcal{U}}(X) \to C_\bullet(X)$ induce isomorfismi $H_n^{\mathcal{U}}(X) \to H_n(X)$. Esistono un'applicazione di catene $\rho \colon C_\bullet(X) \to C_\bullet^{\mathcal{U}}(X)$ e applicazioni $D \colon C_n(X) \to C_{n+1}(X)$ tali che $\rho \iota = \mathrm{id}$ e $\partial D + D \partial = \mathrm{id} - \iota \rho$. Sia $\rho$ sia $D$ mandano le catene di ogni sottospazio di $X$ in catene dello stesso sottospazio.
:::

::: proof
Il piano ha tre passi: suddividere i simplessi lineari, portare la suddivisione ai simplessi singolari e suddividere ogni simplesso finché i suoi pezzi sono piccoli.

1. Sia $Y \subseteq \mathbb{R}^N$ convesso. Un simplesso singolare $\lambda \colon \Delta^n \to Y$ è *lineare* se $\lambda(\sum t_i e_i) = \sum t_i w_i$ per punti $w_i$, e scriviamo $\lambda = [w_0, \dots, w_n]$. Le catene lineari formano un sottocomplesso, che completiamo con $\mathbb{Z}$ in grado $-1$, generato da $[\varnothing]$ con $\partial [w_0] = [\varnothing]$. Per $b \in Y$ il cono $b [w_0, \dots, w_n] = [b, w_0, \dots, w_n]$, esteso linearmente con $b [\varnothing] = [b]$, soddisfa $\partial (b \alpha) = \alpha - b \, \partial \alpha$. Sia $b_\lambda$ l'immagine del baricentro di $\Delta^n$. Definiamo $\operatorname{Sd}$ e $T$ sulle catene lineari per induzione su $n$:
$$ \operatorname{Sd} [\varnothing] = [\varnothing], \quad \operatorname{Sd} \lambda = b_\lambda (\operatorname{Sd} \partial \lambda), \qquad T [\varnothing] = 0, \quad T \lambda = b_\lambda (\lambda - T \partial \lambda) . $$
Per l'identità di $\Delta^n$, $\operatorname{Sd}$ dà gli $n$-simplessi della suddivisione baricentrica con i segni. Per induzione, $\partial \operatorname{Sd} \lambda = \operatorname{Sd} \partial \lambda - b_\lambda (\operatorname{Sd} \partial \partial \lambda) = \operatorname{Sd} \partial \lambda$. Inoltre $\partial (\lambda - T \partial \lambda) = \operatorname{Sd} \partial \lambda$ per induzione, quindi $\partial T \lambda = \lambda - T \partial \lambda - \operatorname{Sd} \lambda$. Così $\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$.
2. Per un simplesso singolare $\sigma \colon \Delta^n \to X$, poni $\operatorname{Sd} \sigma = \sigma_\# \operatorname{Sd}(\mathrm{id}_{\Delta^n})$ e $T \sigma = \sigma_\# T(\mathrm{id}_{\Delta^n})$. Un'applicazione lineare manda i baricentri nei baricentri, quindi queste formule coincidono con il passo 1 sui simplessi lineari, e commutano con $f_\#$ per ogni applicazione $f$. Quindi $\partial \operatorname{Sd} = \operatorname{Sd} \partial$ e $\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$ su $C_\bullet(X)$. I simplessi di $\operatorname{Sd}^m \sigma$ e di $T \sigma$ hanno immagine in quella di $\sigma$. Sia $D_m = \sum_{0 \le i < m} T \operatorname{Sd}^i$. Allora $\partial D_m + D_m \partial = \sum_{i < m} (\operatorname{Sd}^i - \operatorname{Sd}^{i+1}) = \mathrm{id} - \operatorname{Sd}^m$.
3. Sia $\sigma \colon \Delta^n \to X$. Gli insiemi $\sigma^{-1}(\operatorname{int} U)$, $U \in \mathcal{U}$, formano un ricoprimento aperto di $\Delta^n$, che ha un numero di Lebesgue (@thm:cpt-lebesgue-number). Per il @lem:exc-diameter, esiste un numero minimo $m(\sigma)$ tale che $\sigma$ manda ogni simplesso della suddivisione di $\Delta^n$ di livello $m(\sigma)$ in un elemento di $\mathcal{U}$. Allora $\operatorname{Sd}^m \sigma$ sta in $C^{\mathcal{U}}_n(X)$ per $m \ge m(\sigma)$. La suddivisione di una faccia è una faccia della suddivisione, quindi $m(\tau) \le m(\sigma)$ per ogni faccia $\tau$ di $\sigma$. Poni $D \sigma = D_{m(\sigma)} \sigma$ e $\rho = \mathrm{id} - \partial D - D \partial$. Allora $\rho$ è un'applicazione di catene, e
$$ \rho \sigma = \operatorname{Sd}^{m(\sigma)} \sigma + D_{m(\sigma)} \partial \sigma - D \partial \sigma . $$
Per ogni faccia $\tau$ in $\partial \sigma$, il termine $D_{m(\sigma)} \tau - D_{m(\tau)} \tau$ è la somma dei $T \operatorname{Sd}^i \tau$ con $m(\tau) \le i < m(\sigma)$. Questi sono piccoli, poiché $\operatorname{Sd}^i \tau$ è piccolo e $T$ non esce dalle immagini. Quindi $\rho \sigma$ è piccola. Se $\sigma$ è piccola, allora $m(\sigma) = 0$ e $m(\tau) = 0$ per le sue facce, quindi $\rho \sigma = \sigma$.

Così $\rho \iota = \mathrm{id}$, e $\iota \rho$ è omotopo a $\mathrm{id}$ come applicazione di catene. Per la @prop:shom-chain-homotopy, $\iota_*$ e $\rho_*$ sono isomorfismi inversi. Tutte le catene costruite da $\sigma$ hanno i loro simplessi dentro l'immagine di $\sigma$, e questo dà l'ultima affermazione.
:::

::: figure fig:exc-small-simplices {fig=g5-exc-small-simplices width=0.9}
Catene piccole. (a) Un $2$-simplesso singolare la cui immagine incontra tutti e due gli insiemi $U$ e $V$ di un ricoprimento aperto. (b) Dopo due suddivisioni baricentriche, ogni triangolino sta in $U$ oppure in $V$. La catena $\operatorname{Sd}^2 \sigma$ è una somma di questi triangolini con i segni.
:::

::: proof
Dimostriamo il @thm:exc-excision. Usa la seconda forma, e sia $\mathcal{U} = \{ A, B \}$. Allora $C^{\mathcal{U}}_n(X) = C_n(A) + C_n(B)$. L'inclusione induce un isomorfismo
$$ C_n(B) / C_n(A \cap B) \to (C_n(A) + C_n(B)) / C_n(A) , $$
poiché tutti e due i gruppi sono liberi sui simplessi che stanno in $B$ ma non in $A$. Quindi $H_n(B, A \cap B)$ è l'omologia di $C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$. Resta da vedere che l'inclusione di $C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$ in $C_\bullet(X) / C_\bullet(A)$ induce isomorfismi. Le inclusioni mandano la successione esatta breve $0 \to C_\bullet(A) \to C^{\mathcal{U}}_\bullet(X) \to C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to 0$ nella successione della coppia $(X, A)$. Per la parte 2 del @thm:exc-long-exact, ottieni un'applicazione fra le successioni esatte lunghe. Su $H_n(A)$ è l'identità, e su $H^{\mathcal{U}}_n(X)$ è un isomorfismo per la @prop:exc-small-chains. Il lemma dei cinque (@prop:exc-five-lemma) completa la dimostrazione.
:::

## Coppie buone

::: definition def:exc-good-pair (Coppia buona)
Una coppia $(X, A)$ è una **coppia buona** se $A$ è un sottospazio chiuso non vuoto di $X$ e un retratto per deformazione di un insieme chiuso $V$ il cui interno contiene $A$.
:::

Per esempio, $(D^n, S^{n-1})$ è una coppia buona, con $V = \{ x : \frac{1}{2} \le |x| \le 1 \}$. Un punto $x$ con un intorno chiuso omeomorfo a un disco chiuso dà una coppia buona $(X, \{ x \})$.

::: proposition prop:exc-good-pair-quotient (Coppie buone e quozienti) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Per una coppia buona $(X, A)$, l'applicazione quoziente $q \colon (X, A) \to (X / A, A / A)$ induce isomorfismi $H_n(X, A) \to H_n(X / A, A / A) \cong \tilde{H}_n(X / A)$ per ogni $n$.
:::

::: proof
Scrivi $\bar{Y}$ per l'immagine $q(Y)$ di un insieme $Y$, quindi $\bar{A}$ è un punto. Le applicazioni indotte dalle inclusioni e da $q$ formano un diagramma commutativo:
$$ \begin{array}{ccccc} H_n(X, A) & \to & H_n(X, V) & \leftarrow & H_n(X \setminus A, V \setminus A) \\ \downarrow & & \downarrow & & \downarrow \\ H_n(\bar{X}, \bar{A}) & \to & H_n(\bar{X}, \bar{V}) & \leftarrow & H_n(\bar{X} \setminus \bar{A}, \bar{V} \setminus \bar{A}) \end{array} $$
L'inclusione $A \to V$ è un'equivalenza omotopica, quindi $H_n(V, A) = 0$ per il caso 2 della Sezione 7.2. Allora la successione della terna $(X, V, A)$ mostra che l'applicazione in alto a sinistra è un isomorfismo. L'insieme $V$ è chiuso e saturo, quindi $q$ si restringe a un'applicazione quoziente $V \to \bar{V}$. La retrazione per deformazione di $V$ fissa $A$, quindi passa a $\bar{V}$ per il @cor:htpy-quotient-homotopy, e anche l'applicazione in basso a sinistra è un isomorfismo. Le due applicazioni a destra sono isomorfismi per escissione, di $A$ e di $\bar{A}$. Infine $q$ è un omeomorfismo dall'insieme saturo aperto $X \setminus A$ su $\bar{X} \setminus \bar{A}$, quindi l'applicazione verticale a destra è un isomorfismo. Quindi lo è anche quella a sinistra. Infine $H_n(\bar{X}, \bar{A}) \cong \tilde{H}_n(\bar{X})$ per il caso 1 della Sezione 7.2.
:::

## Omologia simpliciale e singolare

La Sezione 6.7 ha enunciato che l'omologia simpliciale e quella singolare coincidono, nel @thm:shom-simplicial-singular. Il primo passo della dimostrazione è la coppia di un simplesso e del suo bordo. Sia $\mathrm{id}_k$ l'applicazione identità di $\Delta^k$, un $k$-simplesso singolare. È un ciclo relativo di $(\Delta^k, \partial \Delta^k)$.

::: lemma lem:exc-simplex-pair (Un simplesso e il suo bordo) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Il gruppo $H_n(\Delta^k, \partial \Delta^k)$ è ciclico infinito, generato da $[\mathrm{id}_k]$, per $n = k$, ed è $0$ per $n \ne k$.
:::

::: proof
Per induzione su $k$. Per $k = 0$ la coppia è un punto e l'insieme vuoto, quindi questo è il @thm:shom-point. Per $k = 1$ è $(I, \partial I)$, caso 3 dell'elenco dopo la @prop:exc-pair-sequence. Sia $k \ge 2$. Sia $F$ la faccia di $\Delta^k$ opposta a $e_0$, e sia $\Lambda$ l'unione delle altre facce. Gli insiemi $\Delta^k$ e $\Lambda$ sono stellati rispetto a $e_0$, quindi sono contraibili e $H_n(\Delta^k, \Lambda) = 0$. La successione della terna $(\Delta^k, \partial \Delta^k, \Lambda)$ dà allora un isomorfismo $\partial \colon H_n(\Delta^k, \partial \Delta^k) \to H_{n-1}(\partial \Delta^k, \Lambda)$.

L'inclusione $(F, \partial F) \to (\partial \Delta^k, \Lambda)$ è un'applicazione di coppie buone: la proiezione radiale dal baricentro di $F$ dà la retrazione per deformazione. Induce un omeomorfismo $F / \partial F \to \partial \Delta^k / \Lambda$, una biiezione continua da uno spazio compatto su uno spazio di Hausdorff. Quindi induce isomorfismi in omologia, per la @prop:exc-good-pair-quotient. Infine, $(F, \partial F)$ è $(\Delta^{k-1}, \partial \Delta^{k-1})$ per un'applicazione lineare, e questo dà i gruppi.

Per il generatore, $\partial \, \mathrm{id}_k$ è la somma delle facce di $\Delta^k$ con i segni, e tutte tranne $F$ stanno in $\Lambda$. Quindi $\partial [\mathrm{id}_k]$ è la classe di $F$, che è l'immagine di $[\mathrm{id}_{k-1}]$.
:::

Ora dimostriamo il @thm:shom-simplicial-singular. Sia $X$ un complesso Delta, e sia $X^k$ l'unione dei simplessi di dimensione al più $k$ in $|X|$. È il $k$-scheletro del complesso CW $|X|$, ed è lo spazio del complesso Delta dei simplessi di dimensione al più $k$.

::: proof (Dimostrazione del @thm:shom-simplicial-singular)
Innanzitutto, $(X^k, X^{k-1})$ è una coppia buona per $k \ge 1$. Togli da $X^k$ una piccola palla aperta intorno al baricentro di ogni $k$-simplesso. La proiezione radiale dai baricentri retrae per deformazione il resto su $X^{k-1}$. È continua per il @cor:htpy-quotient-homotopy, poiché fissa il bordo di ogni simplesso. Le applicazioni caratteristiche danno un'applicazione di coppie $\Phi$ dall'unione disgiunta delle coppie $(\Delta^k_x, \partial \Delta^k_x)$, una per ogni $x \in X_k$, a $(X^k, X^{k-1})$.

Tutti e due i quozienti sono l'unione disgiunta dei $\Delta^k_x$ con tutti i bordi contratti in un punto. Quindi $\Phi_*$ è un isomorfismo per la @prop:exc-good-pair-quotient. Le catene singolari di un'unione disgiunta sono la somma diretta di quelle dei pezzi, poiché $\Delta^n$ è connesso. Per il @lem:exc-simplex-pair, $H_n(X^k, X^{k-1})$ è libero sulle classi $[\sigma_x]$ per $x \in X_k$ quando $n = k$, ed è $0$ per $n \ne k$. Il complesso delle catene simpliciali della coppia è libero su $X_k$ in grado $k$ e $0$ altrove. Quindi $\theta_*$ manda una base in una base, ed è un isomorfismo su queste coppie.

In secondo luogo, $\theta_*$ è un isomorfismo su ogni $X^k$, per induzione su $k$. Su $X^0$, un insieme discreto di punti, tutte e due le omologie sono libere sui punti in grado $0$ e $0$ altrove (@thm:shom-h0, @thm:shom-point). L'applicazione $\theta$ commuta con le inclusioni e con le applicazioni quoziente. Per la parte 2 del @thm:exc-long-exact manda la successione della coppia $(X^k, X^{k-1})$ per l'omologia simpliciale in quella per l'omologia singolare. In
$$ H_{n+1}(X^k, X^{k-1}) \to H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) \to H_{n-1}(X^{k-1}) , $$
le quattro applicazioni esterne sono isomorfismi, quindi quella centrale è un isomorfismo per la @prop:exc-five-lemma.

In terzo luogo, sia $X$ di dimensione qualsiasi. Per $k > n + 1$, le successioni delle coppie $(X^k, X^{k-1})$ mostrano che $H_n(X^{n+1}) \to H_n(X^k)$ è un isomorfismo, per tutte e due le teorie. Una catena singolare è una somma finita di simplessi con immagini compatte, quindi sta in qualche scheletro $X^k$ per il @thm:cw-compact-finite. Quindi ogni classe di $H_n(|X|)$ proviene da qualche $H_n(X^k)$, e un ciclo di $X^{n+1}$ che è bordo in $|X|$ è bordo in qualche $X^k$. Quindi $H_n(X^{n+1}) \to H_n(|X|)$ è un isomorfismo. Lo stesso vale per le catene simpliciali, e $\theta_*$ commuta con queste applicazioni.
:::

Un sottocomplesso $A$ di un complesso Delta $X$ è una famiglia di sottoinsiemi $A_n \subseteq X_n$ che le applicazioni faccia mandano l'uno nell'altro. Il suo spazio $|A|$ è un sottospazio chiuso di $|X|$, unione di celle chiuse. Le catene simpliciali di $A$ formano un sottocomplesso di quelle di $X$, e il quoziente dà l'omologia simpliciale $H^\Delta_n(X, A)$ della coppia.

::: proposition prop:exc-simplicial-singular (Il confronto per le coppie) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $A$ un sottocomplesso di un complesso Delta $X$. Allora $\theta$ induce isomorfismi $H^\Delta_n(X, A) \to H_n(|X|, |A|)$ per ogni $n$. Commutano con le applicazioni delle successioni della coppia.
:::

::: proof
L'applicazione $\theta$ manda le catene simpliciali di $A$ nelle catene singolari di $|A|$. Quindi manda la successione esatta breve delle catene simpliciali della coppia in quella singolare, e la parte 2 del @thm:exc-long-exact manda le successioni esatte lunghe. In ogni blocco di cinque termini, le applicazioni sulle omologie di $A$ e di $X$ sono isomorfismi per il @thm:shom-simplicial-singular. Quindi l'applicazione sul termine centrale $H_n(X, A)$ è un isomorfismo per la @prop:exc-five-lemma.
:::

Quindi i numeri di Betti di un complesso Delta finito, calcolati dalle sue matrici di bordo nel Capitolo 6, sono i ranghi dei suoi gruppi di omologia singolare. Dipendono solo dallo spazio, non dal complesso Delta.

::: check chk:exc-excision
1. Sia $X = S^1$, $A$ la semicirconferenza superiore chiusa e $Z$ il polo nord. Si applica il @thm:exc-excision? Che cosa è $(X \setminus Z, A \setminus Z)$?
2. Quanti simplessi di dimensione $3$ ha la suddivisione baricentrica di un tetraedro?
3. È $(\mathbb{R}, \mathbb{Q})$ una coppia buona?
:::
