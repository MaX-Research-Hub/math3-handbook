---
title: Fasci sullo spazio proiettivo
source: content/G13-schemes/08-quasi-coherent-sheaves/08-qcoh-proj.md
source_hash: "80da7728"
translator: agent
reviewed_by: ""
---

## Il fascio di un modulo graduato

Su $\operatorname{Spec} A$ un modulo determina un fascio. Sullo spazio proiettivo lo fa un modulo graduato. Sia $A$ un anello qualsiasi, $n \ge 0$, e $S = A[x_0, \dots, x_n]$ con la graduazione per grado. Scrivi $\mathbb{P} = \mathbb{P}^n_A$. Per la @def:schm-projective-space si ottiene incollando gli schemi affini $U_i = \operatorname{Spec} A_i$, dove $A_i = A[x_0/x_i, \dots, x_n/x_i]$ è l'anello degli elementi di grado $0$ in $S_{x_i}$.

In A7 un modulo graduato ha gradi $n \ge 0$ (@def:hsam-graded-module). Qui ammettiamo gradi negativi. Un *$S$-modulo graduato* è un $S$-modulo con una scomposizione $M = \bigoplus_{d \in \mathbb{Z}} M_d$ in sottogruppi tale che $S_e M_d \subseteq M_{d + e}$. I moduli di A7 sono quelli con $M_d = 0$ per $d < 0$. Per $e \in \mathbb{Z}$ il *modulo traslato* $M(e)$ è $M$ con i nuovi gradi $M(e)_d = M_{d + e}$.

Per un elemento omogeneo $f \in S$ di grado $e \geq 1$ il modulo $M_f$ è graduato su $S_f$: la frazione $m/f^r$ con $m \in M_d$ ha grado $d - re$. Scrivi $M_{(f)}$ per la sua parte di grado $0$. Quindi $S_{(x_i)} = A_i$, e $M_{(x_i)}$ è un modulo su $A_i$.

::: lemma lem:qcoh-graded-pieces (Sull'intersezione) {lean="none: the proof is long and is left to a later pass"}
Sia $M$ un $S$-modulo graduato. Il modulo $M_{(x_ix_j)}$ è la localizzazione dell'$A_i$-modulo $M_{(x_i)}$ nell'elemento $x_j/x_i$ di $A_i$.
:::

::: proof
In $S_{x_i}$ gli elementi $x_j$ e $x_j/x_i$ differiscono per un'unità. Quindi $M_{x_ix_j}$ è la localizzazione di $M_{x_i}$ in $x_j/x_i$. Questo elemento ha grado $0$. Quindi la localizzazione si può fare in ogni grado, e in grado $0$ è la tesi.
:::

Sull'intersezione $U_i \cap U_j$, nell'aperto $D(x_j/x_i)$ di $U_i$, il fascio di $M_{(x_i)}$ è il fascio di $M_{(x_ix_j)}$. Il fascio di $M_{(x_j)}$ si restringe allo stesso fascio. Quindi i fasci sugli $U_i$ si incollano, con l'identità di $M_{(x_ix_j)}$ come applicazioni di incollamento. La condizione di cociclo su $U_i \cap U_j \cap U_l$ è soddisfatta, poiché tutte le applicazioni lì sono l'identità di $M_{(x_ix_jx_l)}$. Per il @thm:lrs-glue-sheaves ottieni un unico fascio.

::: definition def:qcoh-graded (Fascio di un modulo graduato) {lean="none: the definition is left to a later pass, with the results that use it"}
Il *fascio di un modulo graduato* $M$ è il fascio quasicoerente $\widetilde{M}$ su $\mathbb{P}^n_A$ con $\Gamma(U_i, \widetilde{M}) = M_{(x_i)}$ e con l'incollamento appena descritto. Il **fascio twistante** è $\mathcal{O}(1) = \widetilde{S(1)}$, e poni $\mathcal{O}(d) = \widetilde{S(d)}$ per ogni $d \in \mathbb{Z}$. Per un $\mathcal{O}_{\mathbb{P}}$-modulo $\mathcal{F}$ scrivi $\mathcal{F}(d) = \mathcal{F} \otimes \mathcal{O}(d)$.
:::

Il funtore $M \mapsto \widetilde{M}$ è esatto, perché su ogni $U_i$ è una localizzazione e la parte di grado $0$. Commuta con le somme dirette.

Che cos'è $\mathcal{O}(d)$ su $U_i$? Un elemento di grado $d$ in $S_{x_i}$ è $x_i^d$ volte un elemento di grado $0$. Quindi
$$ \Gamma(U_i, \mathcal{O}(d)) = x_i^d A_i , $$ {#eq:qcoh-twist-basis}
e $\mathcal{O}(d)$ è localmente libero di rango $1$ con base $x_i^d$ su $U_i$.

Se una sezione è $s_i x_i^d$ su $U_i$ e $s_j x_j^d$ su $U_j$, allora $s_i = (x_j/x_i)^d s_j$. Su un campo queste sono le funzioni di transizione del fibrato in rette $\mathcal{O}(d)$ di G7 (@def:vspc-twist, @eq:vspc-section).

::: proposition prop:qcoh-twist (Twist) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
Per un $S$-modulo graduato $M$ e $d \in \mathbb{Z}$ si ha $\widetilde{M} \otimes \mathcal{O}(d) \cong \widetilde{M(d)}$. In particolare $\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$, e $\mathcal{F}(d)(e) \cong \mathcal{F}(d + e)$ per ogni $\mathcal{O}_{\mathbb{P}}$-modulo $\mathcal{F}$.
:::

::: proof
Su $U_i$ l'applicazione $M_{(x_i)} \otimes_{A_i} x_i^d A_i \to M(d)_{(x_i)}$, $m \otimes x_i^d \mapsto x_i^d m$, è un isomorfismo, perché $x_i$ è un'unità in $S_{x_i}$. È la moltiplicazione in $M_{x_i}$, quindi queste applicazioni coincidono sulle intersezioni. La seconda affermazione è il caso $M = S(d)$, con $e$ al posto di $d$. La terza affermazione segue dalla seconda.
:::

## Le sezioni sono le forme

::: theorem thm:qcoh-sections (Sezioni di $\mathcal{O}(d)$) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
Sia $A$ un anello, $n \ge 1$ e $d \in \mathbb{Z}$. L'applicazione
$$ S_d \to \Gamma(\mathbb{P}^n_A, \mathcal{O}(d)) , $$ {#eq:qcoh-sections}
che manda una forma $F$ nella sezione con valore $F \in x_i^d A_i$ su ogni $U_i$, è un isomorfismo di $A$-moduli. Per $d < 0$ entrambi i membri sono $0$.
:::

::: proof
Sia $L = S_{x_0 \cdots x_n} = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$. Ha come base su $A$ l'insieme di tutti i monomi $x^a = x_0^{a_0} \cdots x_n^{a_n}$ con $a \in \mathbb{Z}^{n + 1}$. Tutti i moduli $x_i^dA_i$ e tutte le sezioni sulle intersezioni sono sottomoduli di $L$, e la restrizione è l'inclusione. Quindi una sezione su $\mathbb{P}^n_A$ è un elemento $s$ di $L$ che appartiene a ogni $x_i^d A_i$.

Il modulo $x_i^d A_i$ è generato dai monomi $x^a$ con $a_0 + \dots + a_n = d$ e $a_j \ge 0$ per ogni $j \ne i$. Poiché $n \ge 1$ ci sono due indici distinti $i$. Insieme essi danno $a_j \ge 0$ per ogni $j$. Quindi l'intersezione è generata dai monomi di grado $d$ in $S$, cioè è $S_d$.
:::

Il caso $n = 0$ è diverso. Allora c'è un solo pezzo e una sola condizione, e nessun secondo indice vieta un esponente negativo di $x_0$. Quindi $\Gamma(\mathbb{P}^0_A, \mathcal{O}(d)) = A x_0^d$ per ogni $d \in \mathbb{Z}$, anche per $d$ negativo. Lì il teorema non vale quando $A \ne 0$ e $d < 0$.

Su un campo il teorema è la @prop:vspc-sections, e ora vale su $\mathbb{Z}$ e su ogni anello. Per $d = 0$ è la @prop:schm-projective-functions.

::: example ex:qcoh-quadrics (Forme di grado 2)
Su $\mathbb{P}^2_A$ le sezioni di $\mathcal{O}(2)$ formano un $A$-modulo libero con base $x_0^2$, $x_0x_1$, $x_0x_2$, $x_1^2$, $x_1x_2$, $x_2^2$. Il rango è $6$. In generale $S_d$ per $d \ge 0$ è libero di rango $\binom{n + d}{n}$. La @fig:qcoh-twist mostra le basi su $\mathbb{P}^1$.
:::

::: figure fig:qcoh-twist {fig=g13-qcoh-twist width=0.95}
Le sezioni di $\mathcal{O}(d)$ su $\mathbb{P}^1$ per $d$ da $-2$ a $3$. Nella riga di $d$ la colonna $a$ corrisponde al monomio $x_0^{d - a}x_1^a$. Su $U_0$ l'esponente di $x_1$ deve essere almeno $0$: sono i segni che vanno a destra dalla prima linea. Su $U_1$ l'esponente di $x_0$ deve essere almeno $0$: sono i segni che vanno a sinistra dalla seconda linea. I segni pieni soddisfano tutte e due le condizioni, e il segno sbiadito non ne soddisfa nessuna.
:::

::: example ex:qcoh-minus-one (Nessuna sezione, ma abbastanza dopo un twist)
Sia $A \ne 0$. Su $\mathbb{P}^1_A$ il fascio $\mathcal{O}(-1)$ ha solo la sezione $0$. Non è $0$, poiché è libero di rango $1$ su ogni pezzo. Quindi le sezioni globali non lo vedono. Invece $\mathcal{O}(-1) \otimes \mathcal{O}(1) = \mathcal{O}$ ha la sezione $1$, che lo genera. Questo mostra anche che il prefascio $U \mapsto \mathcal{F}(U) \otimes \mathcal{G}(U)$ può non essere un fascio: per $U = \mathbb{P}^1_A$ il suo valore per $\mathcal{O}(-1)$ e $\mathcal{O}(1)$ è $0$.
:::

## Da un fascio a un modulo graduato

Un solo modulo di sezioni globali non basta per conoscere un fascio. Tutti i twist insieme bastano. Per un $\mathcal{O}_{\mathbb{P}}$-modulo $\mathcal{F}$ sia
$$ \Gamma_\ast(\mathcal{F}) = \bigoplus_{d \in \mathbb{Z}} \Gamma(\mathbb{P}^n_A, \mathcal{F}(d)) . $$ {#eq:qcoh-gamma-star}
Una forma $F \in S_e$ è una sezione di $\mathcal{O}(e)$, e $s \mapsto s \otimes F$ manda $\Gamma(\mathbb{P}, \mathcal{F}(d))$ in $\Gamma(\mathbb{P}, \mathcal{F}(d + e))$. Quindi $\Gamma_\ast(\mathcal{F})$ è un $S$-modulo graduato. Per il @thm:qcoh-sections si ha $\Gamma_\ast(\mathcal{O}) = S$ per $n \ge 1$.

::: theorem thm:qcoh-gamma-star (Ogni fascio quasicoerente è graduato) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
Sia $\mathcal{F}$ un fascio quasicoerente su $\mathbb{P}^n_A$, per un anello qualsiasi $A$ e $n \ge 0$. Il fascio del modulo graduato $\Gamma_\ast(\mathcal{F})$ è isomorfo a $\mathcal{F}$.
:::

::: proof
Sia $M = \Gamma_\ast(\mathcal{F})$. Su $U_i$ la sezione $x_i$ genera $\mathcal{O}(1)$. Quindi per $s \in \Gamma(\mathbb{P}, \mathcal{F}(d))$ esiste un unico $t \in \Gamma(U_i, \mathcal{F})$ tale che $s|_{U_i} = t \otimes x_i^d$. Manda $s/x_i^d \in M_{(x_i)}$ in $t$. L'applicazione è ben definita, poiché $s \otimes x_i$ e $x_i^{d + 1}$ danno lo stesso $t$. Le applicazioni sono lineari e coincidono sulle intersezioni. Quindi hai un morfismo $\widetilde{M} \to \mathcal{F}$.

Esso è biiettivo su $U_i$ per il @lem:qcoh-extend, applicato a $\mathcal{L} = \mathcal{O}(1)$ e $f = x_i$. Qui $\mathbb{P}_{x_i} = U_i$, e $\mathbb{P}$ è quasicompatto e quasiseparato. *Iniettività*: se $t = 0$, allora $s|_{U_i} = 0$, quindi $s \otimes x_i^r = 0$ per qualche $r$, e $s/x_i^d = 0$. *Suriettività*: per ogni $t$ qualche $t \otimes x_i^r$ si estende a una sezione $s \in \Gamma(\mathbb{P}, \mathcal{F}(r))$, e $s/x_i^r$ va in $t$.
:::

Per un sottoschema chiuso $Z$ di $\mathbb{P}^n_A$ con $n \ge 1$ il modulo $I = \Gamma_\ast(\mathcal{I}_Z)$ è un ideale di $S$: è formato dalle somme di forme che si annullano su $Z$. Il teorema dà $\widetilde{I} = \mathcal{I}_Z$. Quindi ogni sottoschema chiuso di $\mathbb{P}^n_A$ è dato da equazioni omogenee. Ideali omogenei diversi possono dare lo stesso sottoschema (@exr:qcoh-large-degrees).

::: check chk:qcoh-proj
1. Trova le sezioni di $\mathcal{O}(2)$ su $\mathbb{P}^3_{\mathbb{Z}}$, il loro rango e la restrizione di $x_0x_1$ a $U_0$ come multiplo della base.
2. Sia $M = S/(x_0)$ su $\mathbb{P}^1_k$. Calcola $M_{(x_0)}$ e $M_{(x_1)}$. Quale fascio è $\widetilde{M}$?
3. Il punto $Z = V(x_1)$ di $\mathbb{P}^1_k$ soddisfa $\mathcal{I}_Z \cong \mathcal{O}(-1)$. Fai il prodotto tensoriale dell'@eq:qcoh-ideal-sequence con $\mathcal{O}(-1)$ e dimostra che l'applicazione sulle sezioni globali non è suriettiva.
4. Trova un modulo graduato che dà il fascio strutturale del punto $(1 : 0)$ di $\mathbb{P}^1_k$ e che è $0$ in tutti i gradi negativi. Che cos'è $\Gamma_\ast$ del suo fascio?
:::
