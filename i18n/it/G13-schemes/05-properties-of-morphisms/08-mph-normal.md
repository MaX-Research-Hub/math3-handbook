---
title: Schemi normali e normalizzazione
source: content/G13-schemes/05-properties-of-morphisms/08-mph-normal.md
source_hash: "c38ff18c"
translator: agent
reviewed_by: ""
---

## Una funzione che manca

Sulla cuspide $y^2 = x^3$ su un campo $k$ il quoziente $t = y/x$ è una funzione razionale con $t^2 = x$. Quindi $t$ è intero sull'anello $k[x, y]/(y^2 - x^3)$. Ma $t$ non appartiene a questo anello, che è $k[t^2, t^3]$. Lo stesso accade in teoria dei numeri: il numero $\varphi = (1 + \sqrt{5})/2$ soddisfa $\varphi^2 = \varphi + 1$, ed è una frazione di elementi di $\mathbb{Z}[\sqrt{5}]$, ma non è un elemento. Un dominio $A$ è [[integrally-closed-domain|integralmente chiuso]] se ogni elemento del suo campo delle frazioni che è intero su $A$ appartiene ad $A$ (@def:intx-normal).

::: definition def:mph-normal (Schema normale)
Uno schema $X$ è uno **schema normale** se l'anello locale $\mathcal{O}_{X,x}$ è un dominio integralmente chiuso per ogni $x \in X$.
:::

::: lean def:mph-normal
:::

::: proposition prop:mph-normal-affine (Schemi normali sugli aperti affini) {lean="none: the proof is long and is left to a later pass"}
1. Lo schema $\operatorname{Spec} A$ di un dominio $A$ è normale esattamente quando $A$ è integralmente chiuso.
2. Uno schema integro $X$ è normale esattamente quando $\mathcal{O}_X(U)$ è integralmente chiuso per ogni membro $U$ di un ricoprimento con aperti affini non vuoti. Allora $\mathcal{O}_X(U)$ è integralmente chiuso per ogni aperto non vuoto $U$.
:::

::: proof
La parte 1 segue dalla parte 2 della @prop:intx-normal-local, poiché gli anelli locali sono gli $A_{\mathfrak{p}}$. La prima frase della parte 2 segue perché gli anelli $\mathcal{O}_X(U)$ sono domini. Per l'ultima frase, sia $U$ un aperto non vuoto e sia $c \in K(X)$ intero su $\mathcal{O}_X(U)$. Per ogni aperto affine $U' \subseteq U$ con $U' \ne \varnothing$ l'elemento $c$ è intero su $\mathcal{O}_X(U')$, quindi appartiene ad $\mathcal{O}_X(U')$. Queste funzioni coincidono in $K(X)$, quindi si incollano in una funzione su $U$.
:::

Un dominio a fattorizzazione unica è integralmente chiuso (@prop:intx-ufd-normal). Quindi $\operatorname{Spec}\mathbb{Z}$, $\mathbb{A}^n_k$, $\mathbb{A}^n_{\mathbb{Z}}$, $\mathbb{P}^n_k$ e $\mathbb{P}^n_{\mathbb{Z}}$ sono normali. Un'unione disgiunta di schemi normali è normale, quindi uno schema normale può non essere irriducibile. Per $k[x, y]/(y^2 - g(x))$ esiste un criterio con i fattori quadrati di $g$ (@exr:mph-normal-double-cover).

## La normalizzazione

Vogliamo aggiungere le funzioni mancanti. Su un aperto affine prendiamo la chiusura integrale. I pezzi si incollano, e quanto è grande il nuovo anello?

Cominciamo dalla seconda domanda. Il @thm:intx-finite-closure sulla chiusura integrale finita richiede un'estensione separabile, e su un campo non perfetto questo può fallire. Per gli anelli di polinomi esiste un modo per aggirare il problema.

::: lemma lem:mph-finite-closure (Chiusura finita di un anello di polinomi) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un campo, $P = k[y_1, \dots, y_d]$ un anello di polinomi con campo delle frazioni $F$, e $L$ un'estensione finita di $F$. La chiusura integrale di $P$ in $L$ è un $P$-modulo finito.
:::

::: proof
Se $k$ ha caratteristica $0$, allora $L$ è separabile su $F$. L'anello $P$ è noetheriano e integralmente chiuso, quindi il @thm:intx-finite-closure dà la tesi. Sia $k$ di caratteristica $p > 0$ e sia $\Omega$ una chiusura algebrica di $L$. Scrivi $L = F(a_1, \dots, a_r)$.

*Una base più grande.* Per ripetuto uso della @prop:sepn-inseparable-form il polinomio minimo di $a_i$ su $F$ ha la forma $g_i(z^q)$, dove $g_i \in F[z]$ è separabile e $q$ è una potenza di $p$. Possiamo prendere uno stesso $q$ per tutti gli $i$, se chiediamo soltanto che $a_i$ sia uno zero di $g_i(z^q)$. Per passare da $q'$ a una potenza maggiore $q$, sostituisci i coefficienti di $g_i$ con le loro potenze di esponente $q/q'$. Il nuovo polinomio ha come zeri le potenze degli zeri vecchi, che restano distinti. I coefficienti dei $g_i$ sono quozienti di polinomi in $P$. Sia $k' \subseteq \Omega$ l'estensione di $k$ generata dalle radici $q$-esime degli elementi di $k$che compaiono in questi polinomi, che sono in numero finito. È finita su $k$. Sia
$$ P' = k'[y_1^{1/q}, \dots, y_d^{1/q}] \subseteq \Omega , $$ {#eq:mph-purely-inseparable}
e sia $E$ il suo campo delle frazioni. Gli elementi $y_i^{1/q}$ sono algebricamente indipendenti, quindi $P'$ è un anello di polinomi su $k'$. È un $P$-modulo finito: una base di $k'$ su $k$ moltiplicata per i monomi negli $y_i^{1/q}$ con esponenti minori di $q$ lo genera.

*Separabile sulla base più grande.* Ciascun coefficiente di $g_i$ è una $q$-esima potenza in $E$. Quindi $g_i(z^q) = h_i(z)^q$ con $h_i \in E[z]$ dello stesso grado di $g_i$. Le $q$-esime potenze degli zeri di $h_i$ sono gli zeri di $g_i$, e questi sono distinti. Quindi $h_i$ ha tanti zeri distinti quanto il suo grado, ed è separabile. Poiché $h_i(a_i) = 0$, il campo $L' = E(a_1, \dots, a_r)$ è un'estensione finita separabile di $E$.

*Conclusione.* L'anello $P'$ è noetheriano e integralmente chiuso. Per il @thm:intx-finite-closure la chiusura integrale $C'$ di $P'$ in $L'$ è un $P'$-modulo finito, quindi è un $P$-modulo finito. La chiusura integrale di $P$ in $L$ è un $P$-sottomodulo di $C'$. L'anello $P$ è noetheriano, quindi il sottomodulo è finitamente generato.
:::

::: theorem thm:mph-normalization (Normalizzazione) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema integro con campo delle funzioni $K$, e sia $L$ un'estensione algebrica di $K$.

1. Esiste uno schema integro $X'$ con campo delle funzioni $L$ e un morfismo intero $\nu : X' \to X$ con la seguente proprietà. Per ogni aperto affine non vuoto $U$ di $X$ lo schema $\nu^{-1}(U)$ è lo spettro della chiusura integrale di $\mathcal{O}_X(U)$ in $L$. Lo schema $X'$ è normale, e $\nu$ è suriettivo.
2. Sia $T$ uno schema integro normale, $g : T \to X$ un morfismo con immagine densa, e $\sigma : L \to K(T)$ un omomorfismo su $K$. Esiste esattamente un morfismo $h : T \to X'$ con $\nu \circ h = g$ che induce $\sigma$ sui campi delle funzioni.
3. Sia $X$ di tipo finito su un campo $k$, e sia $L$ finito su $K$. Allora $\nu$ è un morfismo finito.
4. Sia $X = \operatorname{Spec} R$ per un ordine $R$ in un campo numerico $K$. Un ordine è un sottoanello di $K$ che è un $\mathbb{Z}$-modulo finito e ha $K$ come campo delle frazioni. Sia $L$ finito su $K$. Allora $X' = \operatorname{Spec}\mathcal{O}_L$ con l'anello degli interi $\mathcal{O}_L$ di $L$, e $\nu$ è finito.
:::

::: proof
1. Per un aperto affine non vuoto $U = \operatorname{Spec} A$ sia $A'$ la chiusura integrale di $A$ in $L$, e sia $X'_U = \operatorname{Spec} A'$, con il morfismo $\nu_U$ verso $U$. Per il @lem:intx-denominators il campo delle frazioni di $A'$ è $L$. Un elemento di $L$ intero su $A'$ è intero su $A$, quindi $A'$ è integralmente chiuso. Per un $a \in A$ non nullo la chiusura integrale di $A_a$ in $L$ è $A'_a$, per la parte 1 della @prop:intx-normal-local. Quindi $\nu_U^{-1}(U_a) = X'_{U_a}$.

   Siano $U$ e $V$ aperti affini non vuoti. Per la parte 3 della @prop:schm-basis, $U \cap V$ è ricoperto da aperti non vuoti $W$ che sono aperti principali di entrambi. Su $W$ sia $X'_U$ sia $X'_V$ sono lo spettro dello stesso sottoanello di $L$, la chiusura integrale di $\mathcal{O}_X(W)$. L'identità di questo anello dà un isomorfismo su $W$. Questi isomorfismi coincidono sui pezzi più piccoli, quindi si incollano in un isomorfismo su $U \cap V$. La condizione di cociclo vale, perché tutte le applicazioni sono identità di sottoanelli di $L$. Per il @thm:schm-glue otteniamo uno schema $X'$ e un morfismo $\nu$ con $\nu^{-1}(U) = X'_U$.

   Il morfismo $\nu$ è intero. È suriettivo per il @thm:intx-lying-over, poiché $A \subseteq A'$. Lo schema $X'$ ha un ricoprimento con schemi integri con lo stesso punto generico $\operatorname{Spec} L$. Quindi è irriducibile e ridotto, ed è integro per la @prop:schm-integral. È normale per la @prop:mph-normal-affine.
2. *Schemi affini.* Sia $T = \operatorname{Spec} C$ e $X = \operatorname{Spec} A$. L'immagine di $g$ è densa, quindi $A \to C$ è iniettiva, e il punto generico va nel punto generico. Per $b \in A'$ l'elemento $\sigma(b) \in K(T)$ è intero su $A$, quindi su $C$. Il dominio $C$ è integralmente chiuso, quindi $\sigma(b) \in C$. Allora $\sigma$ si restringe a un omomorfismo $A' \to C$ su $A$, e questo dà $h$. È l'unico, perché $C \to K(T)$ è iniettiva.

   *Caso generale.* Ricopri $T$ con aperti affini non vuoti le cui immagini sono contenute in aperti affini di $X$. I morfismi $h$ su questi pezzi coincidono sulle intersezioni per unicità, e si incollano.
3. Sia $U = \operatorname{Spec} A$ un aperto affine non vuoto. Per la @prop:nlst-finite-field-normalization $A$ è finito su un anello di polinomi $P = k[y_1, \dots, y_d]$. Quindi $K$ e $L$ sono estensioni finite del campo delle frazioni di $P$. La chiusura integrale $A'$ di $A$ in $L$ è la chiusura integrale di $P$ in $L$ (@prop:intx-tower). È un $P$-modulo finito per il @lem:mph-finite-closure, quindi è un $A$-modulo finito.
4. L'ordine $R$ è un $\mathbb{Z}$-modulo finito con campo delle frazioni $K$. Quindi la sua chiusura integrale in $L$ è la chiusura integrale di $\mathbb{Z}$, che è $\mathcal{O}_L$. L'estensione $L/\mathbb{Q}$ è separabile, quindi $\mathcal{O}_L$ è un $\mathbb{Z}$-modulo finito per il @thm:intx-finite-closure, e poi un $R$-modulo finito.
:::

Lo schema $X'$, con $\nu$, è la *normalizzazione di $X$ in $L$*. Per $L = K$ è la **normalizzazione di uno schema integro** $X$. In questo caso la parte 2 dice: ogni morfismo con immagine densa da uno schema integro normale a $X$ si fattorizza in modo unico attraverso la normalizzazione. In G7 questo è il @thm:vspc-normalization per le varietà.

La normalizzazione è finita in altri casi. Per ogni schema integro $X$ di tipo finito su $\mathbb{Z}$ la normalizzazione è un morfismo finito, per la teoria degli anelli di Nagata [@stacksproject2026, Tags 0335 e 035S]. Non dimostriamo questo fatto. Per uno schema integro noetheriano arbitrario $\nu$ è intero, ma può non essere finito. Un esempio è l'anello $R$ in [@stacksproject2026, Tag 09E1].

## Tre normalizzazioni

Negli esempi successivi calcoliamo le normalizzazioni della @fig:mph-normalization.

::: figure fig:mph-normalization {fig=g13-mph-normalization width=0.95}
Tre normalizzazioni. A sinistra: la retta va sulla cuspide, un punto sopra il punto singolare. Al centro: la retta va sul nodo, due punti sopra il punto singolare. A destra: $\operatorname{Spec}\mathbb{Z}[\varphi]$ va in $\operatorname{Spec}\mathbb{Z}[\sqrt{5}]$, con i campi residui sopra $2$, $3$, $5$ e $7$. Sopra il punto doppio in $2$ sta un punto, il cui campo residuo ha $4$ elementi.
:::

::: example ex:mph-cusp-node (La cuspide e il nodo)
1. *La cuspide.* L'anello $A = k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$ ha campo delle frazioni $k(t)$, con $t = y/x$. La chiusura integrale contiene $t$, e $k[t]$ è integralmente chiuso. Quindi $A' = k[t]$, e la normalizzazione è $\mathbb{A}^1_k \to \operatorname{Spec} A$, $t \mapsto (t^2, t^3)$. La fibra sopra l'origine è $\operatorname{Spec} k[t]/(t^2, t^3)$, un punto doppio. Il morfismo è biiettivo, finito e non un isomorfismo (@exr:mph-bijective).
2. *Il nodo.* Sia $2 \ne 0$ in $k$ e $A = k[x, y]/(y^2 - x^2(x + 1))$. Per $t = y/x$ si ha $t^2 = x + 1$. Quindi $x = t^2 - 1$ e $y = t^3 - t$ appartengono a $k[t]$, e $A' = k[t]$. La fibra sopra l'origine è data da $t^2 - 1 = 0$. È formata dai due punti $t = 1$ e $t = -1$, le pendenze dei due rami.
:::

::: example ex:mph-normal-root-five (Due punti doppi sugli interi)
Sia $R = \mathbb{Z}[\sqrt{5}]$. Per la @prop:intx-quadratic la chiusura integrale è $\mathcal{O} = \mathbb{Z}[\varphi]$ con $\varphi = (1 + \sqrt{5})/2$. Poiché $2\varphi = 1 + \sqrt{5}$, si ha $2\mathcal{O} \subseteq R$. Quindi $R[1/2] = \mathcal{O}[1/2]$, e $\nu$ è un isomorfismo fuori dal primo $2$. In particolare il punto doppio di $\operatorname{Spec} R$ sopra $5$ nell'@ex:mph-root-five è un punto normale.

Sopra $2$ lo schema $\operatorname{Spec} R$ ha un punto, $\mathfrak{p} = (2, 1 + \sqrt{5})$, con campo residuo $\mathbb{F}_2$. In $\mathcal{O}$ questo ideale genera $2\mathcal{O}$. Quindi la fibra di $\nu$ è lo spettro di $\mathcal{O}/2\mathcal{O} = \mathbb{F}_2[z]/(z^2 - z - 1) = \mathbb{F}_4$. È un punto di grado $2$. In tutti e tre gli esempi la fibra di $\nu$ sopra il punto cattivo è lo spettro di un'algebra di dimensione $2$ sul suo campo residuo.
:::

::: pitfall pit:mph-normal-base-change (La normalità non si conserva quando il campo cresce)
Sia $k$ un campo di caratteristica $p$ non perfetto. Esistono schemi normali su $k$ il cui cambio di base a un'estensione finita di $k$ non è normale, e si possono scegliere in modo che il cambio di base sia ancora integro (@exr:mph-normal-not-geometric). Quindi «normale» è una proprietà di uno schema e non di una famiglia. Su un campo perfetto questo non accade, ma non lo dimostriamo qui.
:::

::: check chk:mph-normal
1. $\operatorname{Spec}\mathbb{Z}[\sqrt{-3}]$ è normale? E $\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$?
2. Trova la normalizzazione di $\operatorname{Spec} k[x, y]/(y^2 - x^5)$ e la sua fibra sopra l'origine.
3. Perché $\operatorname{Spec} k[x, y]/(xy)$ non è normale? Perché non ha normalizzazione nel senso di questa sezione, e qual è un candidato naturale?
4. Sia $X = \operatorname{Spec}\mathbb{Z}$ e $L = \mathbb{Q}(i)$. Qual è la normalizzazione di $X$ in $L$? Quanti punti stanno sopra $2$, $3$ e $5$?
:::
