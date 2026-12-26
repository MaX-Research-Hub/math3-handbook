---
title: Componenti isotipiche e soccolo
source: content/A6-modules/10-semisimple-modules/06-ssm-isotypic.md
source_hash: "ab78c59a"
translator: agent
reviewed_by: ""
---

## Raggruppare gli addendi semplici

Un modulo semisemplice può essere una somma diretta di moduli semplici in molti modi. In $k^2$ su un campo $k$, ogni coppia di rette distinte ne fornisce una. Ciò che non dipende dalla scelta è il numero di addendi di ogni tipo. Raggruppiamo gli addendi per la loro classe di isomorfismo.

::: definition def:ssm-isotypic (Componente isotipica)
Sia $M$ un modulo sinistro su $R$ e $S$ un modulo sinistro semplice su $R$. La **componente isotipica** $M_S$ di $M$ di tipo $S$ è la somma di tutti i sottomoduli di $M$ isomorfi a $S$.
:::

::: lean def:ssm-isotypic
:::

::: proposition prop:ssm-isotypic (Scomposizione isotipica)
Sia $M = \bigoplus_{i \in I} S_i$ con sottomoduli semplici $S_i$, e sia $S$ semplice. Allora
$$ M_S = \bigoplus_{i \,:\, S_i \cong S} S_i , $$ {#eq:ssm-isotypic}
e $M = \bigoplus_S M_S$, con un $S$ per ogni classe di isomorfismo.
:::

::: proof
Sia $T \subseteq M$ un sottomodulo con $T \cong S$, e siano $\pi_i : M \to S_i$ le proiezioni della somma diretta. Per il @thm:ssm-schur, $\pi_i$ ristretta a $T$ è $0$ a meno che $S_i \cong T \cong S$. Ogni $t \in T$ è la somma delle sue componenti $\pi_i(t)$, quindi $T \subseteq \bigoplus_{S_i \cong S} S_i$. Questo dà un'inclusione nell'@eq:ssm-isotypic, e l'altra è chiara. Ogni $S_i$ appartiene a esattamente un $M_S$, quindi $M = \bigoplus_S M_S$.
:::

::: lean prop:ssm-isotypic
:::

Quindi le componenti isotipiche non dipendono dalla scomposizione. Quando $M$ è una somma diretta finita, nemmeno il numero $n_S$ di indici $i$ con $S_i \cong S$ dipende da essa. Una somma diretta $S_1 \oplus \dots \oplus S_r$ di moduli semplici ha la serie di composizione $S_1 \oplus \dots \oplus S_r \supset S_2 \oplus \dots \oplus S_r \supset \dots \supset 0$, con fattori $S_1, \dots, S_r$. Per il teorema di Jordan-Hölder (@thm:flen-jordan-holder), $n_S$ è il numero di fattori di composizione di $M$ isomorfi a $S$. È la *molteplicità* di $S$ in $M$, e $M_S \cong S^{n_S}$.

La molteplicità si può determinare senza una scomposizione. Sia $D = \operatorname{End}_R(S)$. Le applicazioni $S \to M$ formano uno spazio vettoriale destro $\operatorname{Hom}_R(S, M)$ su $D$, con $\varphi \cdot d = \varphi \circ d$.

::: proposition prop:ssm-multiplicity (Molteplicità come dimensione) {lean="none: the proof needs Hom out of a direct sum and Schur's lemma over a division ring, a long argument that is not in Lean yet"}
Sia $M = S_1 \oplus \dots \oplus S_r$ con $S_i$ semplici, e $S$ semplice con $D = \operatorname{End}_R(S)$. Allora $n_S = \dim_D \operatorname{Hom}_R(S, M)$.
:::

::: proof
Un'applicazione in una somma diretta finita è la famiglia delle sue componenti, quindi $\operatorname{Hom}_R(S, M) \cong \bigoplus_i \operatorname{Hom}_R(S, S_i)$ come spazi destri su $D$. Per il @thm:ssm-schur, $\operatorname{Hom}_R(S, S_i) = 0$ quando $S_i \not\cong S$. Quando $\alpha : S \to S_i$ è un isomorfismo, ogni applicazione $S \to S_i$ è $\alpha \circ d$ per un $d \in D$. Quindi quell'addendo ha dimensione $1$, e le dimensioni si sommano dando $n_S$.
:::

Per un operatore $A$ su $V$ e $S = k[x]/(x - \lambda)$, un'applicazione $S \to V_A$ è determinata dall'immagine $v$ di $1$, e $v$ può essere qualsiasi vettore con $Av = \lambda v$. Quindi $\operatorname{Hom}(S, V_A)$ è l'autospazio di $\lambda$, e per un $A$ diagonalizzabile la molteplicità è la sua dimensione. Per $M = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ e $S = \mathbb{Z}/2$, le applicazioni $S \to M$ sono date dagli elementi $v$ con $2v = 0$. Formano $(\mathbb{Z}/2)^2$, quindi $n_S = 2$.

Per un operatore $A$ su $\mathbb{C}^n$ diagonalizzabile, gli addendi semplici di $V_A$ sono le rette $\mathbb{C}[x]/(x - \lambda)$, un tipo per ogni autovalore $\lambda$. Le componenti isotipiche sono gli autospazi, e le molteplicità sono le loro dimensioni. Per $\mathbb{Q}[C_6]$ come modulo su se stesso, i quattro addendi dell'@eq:ssm-x6 hanno quattro tipi, quindi ogni componente isotipica è un solo addendo, con molteplicità $1$.

## Gli endomorfismi

::: theorem thm:ssm-end-isotypic (Endomorfismi di un modulo semisemplice)
Siano $S_1, \dots, S_r$ moduli sinistri semplici su $R$, nessuno isomorfo a un altro, con $D_i = \operatorname{End}_R(S_i)$, e sia $M = S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$. Allora
$$ \operatorname{End}_R(M) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) . $$ {#eq:ssm-end-isotypic}
:::

::: proof
Scriviamo $M = T_1 \oplus \dots \oplus T_N$ con $N = n_1 + \dots + n_r$, dove ogni $T_a$ è una copia di qualche $S_i$. Siano $\iota_a : T_a \to M$ e $\pi_a : M \to T_a$ le inclusioni e le proiezioni, in modo che $\sum_a \iota_a \pi_a = \mathrm{id}_M$. Un endomorfismo $f$ dà la matrice delle applicazioni $f_{ab} = \pi_a f \iota_b : T_b \to T_a$, e $f = \sum_{a, b} \iota_a f_{ab} \pi_b$. Allora
$$ (fg)_{ac} = \pi_a f \Bigl(\sum_b \iota_b \pi_b\Bigr) g \iota_c = \sum_b f_{ab} \, g_{bc} , $$
quindi la composizione è il prodotto tra matrici. Così $f \mapsto (f_{ab})$ è un isomorfismo di anelli da $\operatorname{End}_R(M)$ sulle matrici con $f_{ab} \in \operatorname{Hom}_R(T_b, T_a)$.

Per il @thm:ssm-schur, $f_{ab} = 0$ quando $T_a$ e $T_b$ sono copie di $S_i$ diversi. Quindi la matrice ha blocchi diagonali, uno per ogni $i$, come nella @fig:ssm-isotypic. Il blocco di $S_i$ è una matrice $n_i \times n_i$ con elementi in $\operatorname{Hom}_R(S_i, S_i) = D_i$, e il prodotto tra blocchi è il prodotto di matrici su $D_i$. Questo dà l'@eq:ssm-end-isotypic.
:::

::: lean thm:ssm-end-isotypic
:::

::: figure fig:ssm-isotypic {fig=a6-ssm-isotypic width=0.85}
Il modulo $M = S_1^2 \oplus S_2$, con $S_1 \not\cong S_2$, e la matrice di un endomorfismo. Gli elementi tra le due copie di $S_1$ stanno in $D_1 = \operatorname{End}(S_1)$, l'elemento di $S_2$ sta in $D_2$, e gli elementi tra $S_1$ e $S_2$ sono $0$ per il lemma di Schur. Quindi $\operatorname{End}(M) \cong M_2(D_1) \times D_2$.
:::

La @fig:ssm-isotypic mostra la forma delle matrici. Per esempio, sia $A = \operatorname{diag}(2, 2, 3)$ su $\mathbb{Q}$. Allora $V_A \cong S_1^2 \oplus S_2$ con $S_1 = \mathbb{Q}[x]/(x - 2)$ e $S_2 = \mathbb{Q}[x]/(x - 3)$, e $D_1 = D_2 = \mathbb{Q}$. Il teorema dice che le matrici che commutano con $A$ formano $M_2(\mathbb{Q}) \times \mathbb{Q}$, di dimensione $5$. Queste sono le matrici a blocchi diagonali con un blocco arbitrario $2 \times 2$ e un blocco $1 \times 1$, come un calcolo diretto conferma.

## Il soccolo

Un modulo che non è semisemplice ha comunque un più grande sottomodulo semisemplice.

::: definition def:ssm-socle (Soccolo)
Il **soccolo** $\operatorname{soc}(M)$ di un $R$-modulo sinistro $M$ è la somma di tutti i sottomoduli semplici di $M$, e $0$ quando non ce ne sono.
:::

::: lean def:ssm-socle
:::

Il soccolo è semisemplice per definizione, e ogni sottomodulo semisemplice vi è contenuto. Quindi $M$ è semisemplice esattamente quando $\operatorname{soc}(M) = M$. Un'applicazione $R$-lineare $f : M \to N$ manda ogni sottomodulo semplice in $0$ o in un sottomodulo semplice, quindi $f(\operatorname{soc} M) \subseteq \operatorname{soc} N$.

::: proposition prop:ssm-socle-zn (Il soccolo di un gruppo ciclico) {lean="none: the proof needs the simple subgroups of a finite cyclic group, a long argument that is not in Lean yet"}
Sia $n \geq 2$, e sia $r$ il prodotto dei primi distinti che dividono $n$. Allora $\operatorname{soc}(\mathbb{Z}/n)$ è il sottogruppo generato da $n/r$, ed è ciclico di ordine $r$. Quindi $\mathbb{Z}/n$ è semisemplice esattamente quando $n$ non ha fattori quadrati. Allo stesso modo, per un campo $k$ e $f \in k[x]$ non costante, $\operatorname{soc}(k[x]/(f)) = (f/r)/(f)$, dove $r$ è il prodotto dei fattori irriducibili monici distinti di $f$.
:::

::: proof
Un sottomodulo semplice di $\mathbb{Z}/n$ è un sottogruppo di ordine primo $p$, con $p \mid n$. Il gruppo ciclico $\mathbb{Z}/n$ ha un sottogruppo per ogni ordine che divide $n$, e quello di ordine $p$ è generato da $n/p$. Quindi il soccolo è il sottogruppo generato dagli $n/p$ con $p \mid n$, che è generato dal loro MCD. Se $q^e$ è la massima potenza del primo $q$ che divide $n$, allora $q^{e-1}$ è la più piccola potenza di $q$ tra gli $n/p$. Quindi l'MCD è $n/r$, e il sottogruppo che genera ha ordine $r$. È tutto $\mathbb{Z}/n$ esattamente quando $r = n$. La dimostrazione per $k[x]/(f)$ è la stessa, con i sottomoduli $(g)/(f)$ per i divisori monici $g$ di $f$, e $\dim k[x]/(h) = \deg h$ per un $h$ irriducibile monico al posto dell'ordine.
:::

Per $n = 72 = 2^3 \cdot 3^2$ si ottiene $r = 6$, e $\operatorname{soc}(\mathbb{Z}/72)$ è il sottogruppo generato da $12$, di ordine $6$ (@fig:ssm-socle). I suoi due sottogruppi semplici sono generati da $36$ e da $24$, di ordini $2$ e $3$. Per $f = x^n$ si ottiene $r = x$, e il soccolo di $k[x]/(x^n)$ è la retta generata da $x^{n-1}$. Nel linguaggio degli operatori, è il nucleo del blocco di Jordan nilpotente, una retta, mentre il modulo ha dimensione $n$.

::: figure fig:ssm-socle {fig=a6-ssm-socle width=0.9}
I dodici sottogruppi di $\mathbb{Z}/72$, con $(d)$ il sottogruppo generato da $d$, ordinati per inclusione. I due sottogruppi semplici $(36)$ e $(24)$, di ordini $2$ e $3$, sono nel colore in evidenza, insieme alla loro somma, il soccolo $(12)$ di ordine $6$.
:::

::: check chk:ssm-isotypic
1. Trova le componenti isotipiche di $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ e il suo anello degli endomorfismi.
2. Trova $\operatorname{soc}(\mathbb{Z}/100)$ e $\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2)$.
3. Qual è la dimensione dello spazio delle matrici che commutano con $\operatorname{diag}(1, 1, 1, 2)$?
:::
