---
title: sottovettri e sottogruppi connessi
source: content/G12-lie-groups/04-lie-correspondence/02-lcor-subgroups.md
source_hash: "51bfcd63"
translator: agent
reviewed_by: ""
---

Un sottogruppo di Lie di $G$ (@def:gsub-lie-subgroup) è un sottogruppo $H$ con la propria topologia e struttura liscia, tale che $H$ sia un gruppo di Lie e l'inclusione $H \to G$ sia un'[[immersione|immersione]]. La sua algebra di Lie è una sottovettra di $\mathfrak{g}$. La retta densa sul toro mostra perché $H$ debba avere la propria topologia. In questa sezione passiamo dall'algebra al gruppo.

Sia $\mathfrak{h}$ una sottovettra di $\mathfrak{g}$ di dimensione $k \ge 1$. Per ogni $x \in G$ sia
$$ \mathcal{D}^{\mathfrak{h}}_x = \{ (v^L)_x : v \in \mathfrak{h} \} \subseteq T_xG , $$ {#eq:lcor-distribution}
dove $v^L$ è il campo invariante a sinistra con valore $v$ in $e$. Questa è una [[distribution-on-manifold|distribuzione]] liscia di rango $k$, poiché i campi $v^L$ per una base di $\mathfrak{h}$ formano un riferimento. È [[involutive-distribution|involitiva]]: si ha $[v^L, w^L] = [v, w]^L$ per il @thm:lgp-lie-algebra, e ogni campo in $\mathcal{D}^{\mathfrak{h}}$ è una combinazione di un riferimento con coefficienti lisci. Un sottogruppo $H$ con algebra $\mathfrak{h}$ è una varietà integrale di $\mathcal{D}^{\mathfrak{h}}$ (@def:frb-integral-manifold). Infatti la traslazione a sinistra per $x \in H$ manda $H$ in sé e porta $T_eH = \mathfrak{h}$ in $T_xH$.

## Applicazioni in una varietà integrale

Una varietà integrale può tornare vicino a un punto ancora e ancora, come la retta densa (@fig:lcor-leaf). Quindi un'applicazione liscia in $G$ con valori in $H$ potrebbe presentare salti, rispetto alla topologia di $H$. Il lemma seguente afferma che questo non accade.

::: figure fig:lcor-leaf {fig=g12-lcor-leaf width=1.0}
(a) Una carta in cui le varietà integrali sono orizzontali. L'insieme $S \cap U$ consta di infiniti pezzi numerabili a quote diverse. Una curva continua a valori in $S$ resta in un unico pezzo, perché la sua quota assume solo un numero numerabile di valori. (b) La figura a otto è una retta immersa, ma non una varietà integrale di una distribuzione: i due rami nell'incrocio hanno tangenti diverse. Il cammino tratteggiato è liscio nel piano. Sulla retta esce dal capo destro, è in $0$ per un istante, e rientra dal capo sinistro.
:::

::: lemma lem:lcor-leaf (Applicazioni in una varietà integrale) {lean="none: Mathlib has no integral manifolds of a distribution"}
Sia $M$ una varietà, $\mathcal{D}$ una distribuzione involitiva su $M$, e $S$ una varietà integrale di $\mathcal{D}$. Sia $f \colon P \to M$ un'applicazione liscia da una varietà $P$ con $f(P) \subseteq S$. Allora $f$ è liscia come applicazione da $P$ a $S$.
:::

::: proof
Sia $n = \dim M$ e sia $k$ il rango di $\mathcal{D}$. Sia $p \in P$. Per il @thm:frb-frobenius esiste una carta $(U, (x^1, \dots, x^n))$ in $f(p)$ in cui $\mathcal{D}$ è generata da $\partial/\partial x^1, \dots, \partial/\partial x^k$. Una fetta è l'insieme dei punti di $U$ in cui $x^{k+1}, \dots, x^n$ assumono valori prefissati. La @fig:lcor-leaf mostra i due passaggi.

*Passo 1: $S \cap U$ è contenuto in un numero numerabile di fette.* Su $S \cap U$, che è aperto in $S$, i differenziali di $x^{k+1}, \dots, x^n$ si annullano, poiché $T_qS = \mathcal{D}_q$. Quindi queste funzioni sono costanti su ogni componente di $S \cap U$. Le componenti sono aperte in $S$ e disgiunte. La varietà $S$ ha una base numerabile, quindi le componenti sono al più numerabili. Quindi $(x^{k+1}, \dots, x^n)$ assume al più un numero numerabile di valori su $S \cap U$.

*Passo 2: $f$ resta in una fetta.* Sia $W$ un intorno connesso di $p$ con $f(W) \subseteq U$. Per $j > k$ la funzione $x^j \circ f$ è continua su $W$ e assume al più un numero numerabile di valori. La sua immagine è un intervallo, quindi è un punto. Quindi $f(W)$ è contenuto in una fetta $\Sigma$.

*Passo 3: $S$ e $\Sigma$ coincidono.* L'insieme $S \cap \Sigma$ è unione di componenti di $S \cap U$, quindi è aperto in $S$. L'inclusione $S \cap \Sigma \to \Sigma$ è liscia, iniettiva, e il suo differenziale in ogni $q$ è l'identità di $\mathcal{D}_q$. Quindi è un diffeomorfismo da $S \cap \Sigma$, con la struttura di $S$, su un sottoinsieme aperto di $\Sigma$. L'applicazione $f \colon W \to \Sigma$ è liscia, poiché le sue coordinate $x^1 \circ f, \dots, x^k \circ f$ lo sono. Quindi $f \colon W \to S$ è liscia.
:::

Il lemma è falso in generale per le sottovarietà immerse. La @fig:lcor-leaf (b) mostra un esempio.

## Il sottogruppo di una sottovettra

::: theorem thm:lcor-subgroup (Sottovettre e sottogruppi di Lie connessi) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
Sia $G$ un gruppo di Lie con algebra di Lie $\mathfrak{g}$, sia $\mathfrak{h} \subseteq \mathfrak{g}$ una sottovettra, e sia $H$ il sottogruppo di $G$ generato da $\exp \mathfrak{h}$.

1. $H$ ha una topologia e una struttura liscia per cui è un sottogruppo di Lie connesso di $G$ con algebra di Lie $\mathfrak{h}$.
2. Ogni sottogruppo di Lie connesso di $G$ con algebra di Lie $\mathfrak{h}$ è $H$, con la stessa topologia e struttura liscia.
3. $\mathfrak{h} = \{ X \in \mathfrak{g} : \exp tX \in H \text{ per ogni } t \in \mathbb{R} \}$.

Quindi $\mathfrak{h} \mapsto H$ è una biiezione dalle sottovettre di $\mathfrak{g}$ ai sottogruppi di Lie connessi di $G$.
:::

Il piano è usare $\exp$ su una palla piccola di $\mathfrak{h}$ come carta, e spostare questa carta per traslazioni a sinistra. Il prodotto $X * Y$ del Capitolo 2 fornisce le funzioni di transizione. È una serie di parentesi di Lie, quindi non esce da $\mathfrak{h}$.

::: proof
*Passo 1: palle piccole.* Scegli una norma su $\mathfrak{g}$ e sia $B_r$ la palla aperta di centro $0$ e raggio $r$. Per il @thm:gexp-bch-integral e il teorema della funzione inversa esiste un $r > 0$ tale che $\exp$ sia un diffeomorfismo da $B_r$ su un sottoinsieme aperto di $G$, e $X * Y$ sia definita, liscia e soddisfi $\exp(X * Y) = \exp X \exp Y$ su $B_r \times B_r$. Per $X, Y \in \mathfrak{h}$ l'elemento $X * Y$ è la somma della serie convergente @eq:gexp-dynkin di parentesi di Lie di $X$ e $Y$. Ogni termine appartiene a $\mathfrak{h}$, e il sottospazio $\mathfrak{h}$ è chiuso, quindi $X * Y \in \mathfrak{h}$. Sia $V_s = \mathfrak{h} \cap B_s$ per $0 < s \le r$.

*Passo 2: carte.* Per $a \in H$ e $0 < s \le r$ l'applicazione $X \mapsto a \exp X$ è iniettiva da $V_s$ su un sottoinsieme $a \exp V_s$ di $H$. Prendi le inverse di tutte queste applicazioni come carte e verifichiamo le condizioni del @thm:smf-chart-lemma. Sia $a \exp X_0 = b \exp Y_0$ con $X_0 \in V_s$ e $Y_0 \in V_{s'}$. Allora $b^{-1}a = \exp Y_0 \exp(-X_0)$, e per $X \in \mathfrak{h}$ vicino a $X_0$
$$ a \exp X = b \exp Y_0 \exp(-X_0) \exp X = b \exp\big( Y_0 * ((-X_0) * X) \big) . $$ {#eq:lcor-transition}
Qui $(-X_0) * X$ è vicino a $0$, poiché vale $0$ in $X = X_0$. Quindi $Y = Y_0 * ((-X_0) * X)$ è definita, appartiene a $\mathfrak{h}$, dipende in modo liscio da $X$, e vale $Y_0$ in $X_0$. Quindi vicino a $X_0$ i punti $a \exp X$ appartengono a $b \exp V_{s'}$, e la funzione di transizione è $X \mapsto Y$. Ciò fornisce le condizioni 1, 2 e 3 del lemma.

Per la condizione 5 siano $x \ne y$ in $H$. Poiché $G$ è di Hausdorff e $\exp$ è continua, esiste un $s$ tale che $x \exp V_s$ e $y \exp V_s$ siano disgiunti.

*Passo 3: un numero numerabile di carte è sufficiente.* Sia $Q$ un sottoinsieme denso numerabile di $V_r$ e sia $E$ il sottogruppo generato da $\exp Q$. È numerabile. Mostriamo che per ogni $h \in H$ e ogni $\varepsilon > 0$ esistono $d \in E$ e $X \in V_\varepsilon$ con $h = d \exp X$. Allora gli insiemi $d \exp V_r$ con $d \in E$ coprono $H$, il che è la condizione 4. L'elemento $h$ è un prodotto di $m$ elementi $\exp Z_i$ con $Z_i \in V_r$, poiché $\exp Z = (\exp(Z/j))^j$ per ogni intero $j \ge 1$. Procediamo per induzione su $m$. Per $m = 0$ prendi $d = e$ e $X = 0$. Sia $h = h' \exp Z$, dove $h' = d' \exp X'$ con $d' \in E$ e $X'$ piccolo a piacere. Per $q \in Q$ si ha
$$ h = d' \exp q \cdot \exp(-q) \exp X' \exp Z = d' \exp q \, \exp\big( (-q) * (X' * Z) \big) . $$
Per $X' \to 0$ e $q \to Z$ l'argomento dell'ultima exponenziale tende a $(-Z) * Z = 0$. Quindi appartiene a $V_\varepsilon$ per una scelta opportuna di $X'$ e $q$, e $d' \exp q \in E$.

Quindi $H$ è una varietà di dimensione $\dim \mathfrak{h}$.

*Passo 4: $H$ è un sottogruppo di Lie connesso.* Nelle carte l'inclusione $H \to G$ è $X \mapsto a \exp X$ su $V_s$. È un'immersione, con differenziale $\mathfrak{h} \subseteq \mathfrak{g}$ in $e$. Per $Z \in \mathfrak{h}$ si ha $\operatorname{Ad}(\exp Z) = e^{\operatorname{ad} Z}$ per il @thm:gliea-ad, e questo applicazione $\mathfrak{h}$ in sé. Quindi $\operatorname{Ad}(b)\mathfrak{h} = \mathfrak{h}$ per ogni $b \in H$. Per $X, Y \in \mathfrak{h}$ piccoli questo dà
$$ a \exp X \cdot b \exp Y = ab \exp\big( (\operatorname{Ad}(b^{-1})X) * Y \big) , \qquad (a \exp X)^{-1} = a^{-1} \exp(-\operatorname{Ad}(a)X) . $$
Quindi il prodotto e l'inverso sono lisci su $H$, vicino a ogni coppia $(a, b)$ e vicino a ogni $a$. Per $Z \in \mathfrak{h}$ la curva $t \mapsto \exp tZ$ è continua in $H$: vicino a $t_0$ essa vale $\exp(t_0Z)\exp((t - t_0)Z)$, che è una retta in una carta. Quindi $t \mapsto \exp tZ_1 \cdots \exp tZ_m$ è un cammino in $H$ da $e$ a $\exp Z_1 \cdots \exp Z_m$, e $H$ è connesso.

*Passo 5: parte 2.* Sia $H'$ un sottogruppo di Lie connesso con algebra $\mathfrak{h}$. L'inclusione $H' \to G$ è un omomorfismo con differenziale $\mathfrak{h} \subseteq \mathfrak{g}$, quindi l'applicazione esponenziale di $H'$ è la restrizione di $\exp$ a $\mathfrak{h}$ (@thm:lgp-homomorphism). La sua immagine genera $H'$, poiché $H'$ è connesso (@lem:lgp-generated). Quindi $H' = H$ come gruppi. Vicino a $0$ l'applicazione $\exp$ è una carta in $e$ per tutte e due le strutture. Quindi l'applicazione identità $H \to H'$ e la sua inversa sono lisce vicino a $e$. Essendo omomorfismi, sono lisci dappertutto.

*Passo 6: parte 3.* Se $X \in \mathfrak{h}$, allora $\exp tX \in H$ per ogni $t$. Viceversa sia $\exp tX \in H$ per ogni $t$. Se $\mathfrak{h} = 0$, allora $H = \{e\}$ e $X = 0$. Se $\mathfrak{h} \ne 0$, allora $H$ è una varietà integrale di $\mathcal{D}^{\mathfrak{h}}$. Per il @lem:lcor-leaf la curva $t \mapsto \exp tX$ è liscia come applicazione in $H$. Quindi la sua velocità in $0$, che è $X$, appartiene a $T_eH = \mathfrak{h}$.

Per la parte 1 l'applicazione $\mathfrak{h} \mapsto H$ è definita, per la parte 2 è suriettiva, e per la parte 3 è iniettiva.
:::

La dimostrazione non richiede le foglie di $\mathcal{D}^{\mathfrak{h}}$, ma le trova. Le classi laterali $xH$ sono varietà integrali connesse, e riempiono $G$. Sia $S$ un'altra varietà integrale connessa e sia $q \in S \cap xH$. Per il passo 3 della dimostrazione del @lem:lcor-leaf, vicino a $q$ sia $S$ sia $xH$ sono sottoinsiemi aperti della stessa fetta. Quindi $S \cap xH$ è aperto in $S$ per ogni $x$. Questi insiemi sono disgiunti e $S$ è connesso, quindi $S$ è contenuto in una sola classe laterale. Quindi $H$ è la foglia per $e$.

::: example ex:lcor-subgroups (Tre sottogruppi)
1\. Nel toro $\mathbb{R}^2/\mathbb{Z}^2$ le sottovettre di dimensione $1$ sono le rette per l'origine in $\mathbb{R}^2$. La retta $\mathbb{R}(1, a)$ dà il sottogruppo $\{(t, at)\}$. Per $a$ razionale è una circonferenza. Per $a$ irrazionale è denso e, con la propria topologia, è isomorfo a $\mathbb{R}$.

2\. In $SO(3)$ gli elementi di $\mathfrak{so}(3)$ sono vettori in $\mathbb{R}^3$ con il prodotto vettoriale (@prop:lgp-so3-cross). Un piano non è una sottovettra: il prodotto vettoriale di due vettori che lo generano è normale a esso. Quindi $SO(3)$ non ha sottogruppi di Lie di dimensione $2$. I suoi sottogruppi di Lie connessi sono $\{I\}$, le rotazioni attorno a un asse, e $SO(3)$.

3\. In $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ le coppie $(X, X)$ formano una sottovettra. Il suo gruppo è $\{(q, q)\}$ in $SU(2) \times SU(2)$.
:::

::: pitfall pit:lcor-closed (Il sottogruppo non è necessariamente chiuso)
Il teorema fornisce un sottogruppo per ogni sottovettra, ma può essere denso. Nessun criterio su $\mathfrak{h}$ come algebra di Lie può decidere se $H$ è chiuso, poiché tutte le rette in $\mathbb{R}^2$ sono isomorfe. Se $H$ non è chiuso, gli insiemi aperti di $H$ non sono gli insiemi $H \cap O$ con $O$ aperto in $G$.
:::

::: check chk:lcor-subgroups
1. Quale sottogruppo di Lie connesso di $GL(n, \mathbb{R})$ corrisponde alla sottovettra $\mathfrak{sl}(n, \mathbb{R})$?
2. Siano $\mathfrak{h}_1 \subseteq \mathfrak{h}_2$ sottovettre di $\mathfrak{g}$. Confronta i gruppi $H_1$ e $H_2$.
3. Dove nella dimostrazione del @thm:lcor-subgroup si usa che $\mathfrak{h}$ è chiusa rispetto alla parentesi di Lie?
:::
