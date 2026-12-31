---
title: Morfismi separati
source: content/G13-schemes/06-separated-and-proper/02-vlc-separated.md
source_hash: "af213d35"
translator: agent
reviewed_by: ""
---

## La diagonale di una retta

Il prodotto della retta affine con se stesso è il piano $\operatorname{Spec} k[x, y]$. La diagonale $\{x = y\}$ è chiusa in esso, con ideale $(x - y)$. Ora sia $X$ la retta con due origini, con i pezzi $U_1 = \operatorname{Spec} k[t]$ e $U_2 = \operatorname{Spec} k[u]$. Il prodotto $X \times_k X$ è ricoperto dai quattro piani $U_i \times_k U_j$. In $U_1 \times_k U_2$ un punto della diagonale è un punto di $X$ che sta in $U_1$ e in $U_2$. Quindi lì la diagonale è la retta $t = u$ priva del punto $(0, 0)$ (@fig:vlc-diagonal). Non è chiusa. Il punto mancante è la coppia $(o_1, o_2)$ delle due origini.

::: figure fig:vlc-diagonal {fig=g13-vlc-diagonal width=0.95}
La diagonale della retta con due origini nei quattro piani che ricoprono il prodotto. Nei piani $U_1 \times U_1$ e $U_2 \times U_2$ essa è una retta chiusa. Nei piani $U_1 \times U_2$ e $U_2 \times U_1$ mancano le coppie $(o_1, o_2)$ e $(o_2, o_1)$. Sono i due cerchi aperti.
:::

Per uno spazio topologico $X$ la diagonale è chiusa nel prodotto $X \times X$ esattamente quando $X$ è di Hausdorff. Il prodotto di schemi ha più chiusi della topologia prodotto. Quindi possiamo tenere questa condizione, con il prodotto di schemi, e dimenticare gli aperti che separano due punti.

## La diagonale è un'immersione

Sia $f : X \to S$ un morfismo, e siano $p$ e $q$ le proiezioni di $X \times_S X$. Il **morfismo diagonale** di $f$ è il morfismo $\Delta_X = (\mathrm{id}_X, \mathrm{id}_X)$ dell'@eq:fpr-diagonal. Per aperti $U$ e $V$ di $X$ scriviamo $U \times_S V$ per il sottoschema aperto $p^{-1}(U) \cap q^{-1}(V)$ di $X \times_S X$.

::: proposition prop:vlc-diagonal (La diagonale è un'immersione)
Sia $f : X \to S$ un morfismo di schemi.

1. Per aperti $U$ e $V$ di $X$ si ha $\Delta_X^{-1}(U \times_S V) = U \cap V$.
2. Esiste un sottoschema aperto $O$ di $X \times_S X$ tale che $\Delta_X$ sia un'immersione chiusa $X \to O$ seguita dall'inclusione di $O$. Quindi $\Delta_X$ è un'immersione.
3. $\Delta_X$ è un'immersione chiusa esattamente quando l'insieme $\Delta_X(X)$ è chiuso in $X \times_S X$.
:::

::: proof
1. Un punto $x$ sta a sinistra esattamente quando $p(\Delta_X(x)) = x$ sta in $U$ e $q(\Delta_X(x)) = x$ sta in $V$.
2. Prendi un aperto affine $W = \operatorname{Spec} R$ di $S$ e un aperto affine $U = \operatorname{Spec} A$ di $X$ con $f(U) \subseteq W$. Per il @thm:fpr-existence $U \times_S U = \operatorname{Spec}(A \otimes_R A)$. Per la parte 1 la sua controimmagine con $\Delta_X$ è $U$. Il morfismo $U \to U \times_S U$ proviene dalla moltiplicazione $A \otimes_R A \to A$, $a \otimes b \mapsto ab$. Questa è suriettiva, quindi $U \to U \times_S U$ è un'immersione chiusa. Sia $O$ l'unione di tutti questi insiemi $U \times_S U$. Gli insiemi $U$ ricoprono $X$, quindi $\Delta_X(X) \subseteq O$. Che un morfismo sia un'immersione chiusa si può verificare su un ricoprimento aperto del codominio. Quindi $X \to O$ è un'immersione chiusa.
3. Un'immersione chiusa ha immagine chiusa. Viceversa sia $\Delta_X(X)$ chiuso. Allora $O$ e il complementare di $\Delta_X(X)$ formano un ricoprimento aperto di $X \times_S X$. Su $O$ il morfismo è un'immersione chiusa per la parte 2. Sul complementare è il morfismo dallo schema vuoto, che è anch'esso un'immersione chiusa.
:::

::: lean prop:vlc-diagonal
:::

::: definition def:vlc-separated (Morfismo separato)
Un morfismo $f : X \to S$ è un **morfismo separato** se la sua diagonale $\Delta_X : X \to X \times_S X$ è un'immersione chiusa. Allora diciamo anche che $X$ è *separato su* $S$. Uno schema è *separato* se è separato su $\operatorname{Spec}\mathbb{Z}$.
:::

::: lean def:vlc-separated
:::

Per la parte 3 questa è una condizione su un sottoinsieme. Il nucleo di $A \otimes_R A \to A$ è generato dagli elementi $a \otimes 1 - 1 \otimes a$. Infatti se $\sum_i a_ib_i = 0$, allora $\sum_i a_i \otimes b_i = \sum_i (a_i \otimes 1)(1 \otimes b_i - b_i \otimes 1)$. Questi elementi sono le equazioni della diagonale, come $x - y$ lo era per la retta.

## Un criterio sui pezzi affini

::: proposition prop:vlc-cover (Separatezza su un ricoprimento) {lean="none: the proof is long and is left to a later pass"}
Sia $S = \operatorname{Spec} R$ e sia $X = \bigcup_i U_i$ un ricoprimento con aperti affini. Allora $X$ è separato su $S$ esattamente quando per ogni $i$ e $j$ l'intersezione $U_i \cap U_j$ è affine e l'omomorfismo
$$ \mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j) \to \mathcal{O}_X(U_i \cap U_j) , \qquad a \otimes b \mapsto a|_{U_i \cap U_j} \, b|_{U_i \cap U_j} $$ {#eq:vlc-cover}
è suriettivo.
:::

::: proof
Gli aperti affini $U_i \times_S U_j = \operatorname{Spec}(\mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j))$ ricoprono $X \times_S X$, e la controimmagine di $U_i \times_S U_j$ con $\Delta_X$ è $U_i \cap U_j$. Quindi $\Delta_X$ è un'immersione chiusa esattamente quando tutti i morfismi $U_i \cap U_j \to U_i \times_S U_j$ sono immersioni chiuse. Per il @thm:fpr-closed-affine un morfismo verso uno schema affine è un'immersione chiusa esattamente quando il suo dominio è affine e l'omomorfismo di anelli è suriettivo.
:::

::: example ex:vlc-two-gluings (Gli stessi pezzi, due risultati)
Incolla $U_1 = \operatorname{Spec} k[t]$ e $U_2 = \operatorname{Spec} k[u]$ lungo $D(t)$ e $D(u)$.

1. Con $u = t$ si ottiene la retta con due origini. L'omomorfismo @eq:vlc-cover per $U_1$ e $U_2$ è $k[t] \otimes_k k[u] \to k[t, t^{-1}]$ con $t \mapsto t$ e $u \mapsto t$. La sua immagine è $k[t]$, quindi $X$ non è separato su $k$. Calcoliamo la chiusura della diagonale in $U_1 \times_k U_2$. Un polinomio $g(t, u)$ che si annulla sulla diagonale soddisfa $g(t, t) = 0$, quindi è un multiplo di $t - u$. Quindi la chiusura è tutta la retta $t = u$, e contiene la coppia $(o_1, o_2)$.
2. Con $u = t^{-1}$ ottieni $\mathbb{P}^1_k$. Ora $u \mapsto t^{-1}$, e l'omomorfismo è suriettivo. Quindi $\mathbb{P}^1_k$ è separato su $k$.
3. Il piano con due origini non è separato per un altro motivo. I suoi due piani si intersecano nel piano privato dell'origine, e questo non è affine (@ex:schm-two-origins).
:::

::: proposition prop:vlc-examples (Primi morfismi separati)
1. I morfismi affini sono separati. Quindi le immersioni chiuse e i morfismi finiti sono separati.
2. Le immersioni sono separate.
3. Per ogni schema $S$ e ogni $n \ge 0$ il morfismo $\mathbb{P}^n_S \to S$ è separato.
:::

::: proof
Sia $S = \bigcup_i S_i$ un ricoprimento aperto, e sia $X_i$ la controimmagine di $S_i$ in $X$. Gli aperti $X_i \times_{S_i} X_i$ ricoprono $X \times_S X$, e $\Delta_X$ si restringe a $\Delta_{X_i}$. Quindi un morfismo è separato se le sue restrizioni $X_i \to S_i$ sono separate. Possiamo supporre che $S = \operatorname{Spec} R$.

1. Allora $X = \operatorname{Spec} A$ è affine, e la @prop:vlc-cover si applica al ricoprimento con un solo elemento.
2. Due morfismi $T \to X$ con la stessa composizione verso $S$ sono uguali se $X \to S$ è un'immersione. Quindi $X$ ha già la proprietà di $X \times_S X$, e $\Delta_X$ è un isomorfismo.
3. Prendi il ricoprimento di $\mathbb{P}^n_R$ formato dagli aperti affini $U_i$ con anelli $A_i = R[x_0/x_i, \dots, x_n/x_i]$ dell'@eq:schm-pieces. L'intersezione degli insiemi per $i$ e $j$ è affine, e il suo anello è $A_i$ con l'inverso di $x_j/x_i$ aggiunto (@eq:schm-overlap). Questo inverso è $x_i/x_j \in A_j$. Quindi l'anello è generato dalle immagini di $A_i$ e $A_j$.
:::

::: lean prop:vlc-examples
:::

::: proposition prop:vlc-separated-rules (Regole per i morfismi separati)
1. I morfismi separati sono locali sul codominio. Sono stabili per cambio di base e per composizione.
2. Siano $f : X \to Y$ e $g : Y \to S$ morfismi. Se $g \circ f$ è separato, allora $f$ è separato.
:::

::: proof
1. La dimostrazione della @prop:vlc-examples mostra che la proprietà è locale sul codominio. Per un morfismo $S' \to S$ e $X' = X \times_S S'$ lo schema $X' \times_{S'} X'$ è $(X \times_S X) \times_S S'$, come si vede dai punti a valori in $T$. Quindi $\Delta_{X'}$ è il cambio di base di $\Delta_X$, e le immersioni chiuse sono stabili per cambio di base (@prop:fpr-immersions). La composizione è l'@exr:vlc-composition.
2. I punti di $X \times_Y X$ a valori in $T$ sono i punti $(a, b)$ di $X \times_S X$ a valori in $T$ con $f \circ a = f \circ b$. Quindi il morfismo $m : X \times_Y X \to X \times_S X$ è il cambio di base dell'immersione $\Delta_Y : Y \to Y \times_S Y$. Quindi è un'immersione, ed è iniettivo. La diagonale di $g \circ f$ è $m \circ \Delta$, dove $\Delta$ è la diagonale di $f$. Quindi $\Delta(X)$ è la controimmagine con $m$ di un chiuso, ed è chiuso.
:::

::: lean prop:vlc-separated-rules
:::

Con queste regole uno schema su uno schema affine $S$ è separato su $S$ esattamente quando è separato su $\operatorname{Spec}\mathbb{Z}$. Quindi per una base affine la parola «separato» non ha bisogno di nominare la base.

## La quasiseparatezza è la condizione più debole

Il Capitolo 5 chiama $f$ quasiseparato se le controimmagini di aperti affini sono schemi quasiseparati (@def:mph-quasi-compact). La diagonale spiega il nome.

::: proposition prop:vlc-quasi-separated (Quasiseparato e diagonale)
Un morfismo $f : X \to S$ è quasiseparato esattamente quando $\Delta_X : X \to X \times_S X$ è quasicompatto. Quindi i morfismi separati sono quasiseparati.
:::

::: proof
Gli insiemi $U \times_S V$ con aperti affini $W \subseteq S$ e $U, V \subseteq f^{-1}(W)$ sono affini e ricoprono $X \times_S X$. La controimmagine di $U \times_S V$ con $\Delta_X$ è $U \cap V$. Se $f$ è quasiseparato, allora tutte queste intersezioni $U \cap V$ sono quasicompatte, e $\Delta_X$ è quasicompatto per il @thm:mph-affine-local. Viceversa sia $\Delta_X$ quasicompatto, sia $W \subseteq S$ un aperto affine, e siano $P$ e $Q$ sottoinsiemi aperti quasicompatti di $f^{-1}(W)$. Sono unioni finite di aperti affini $U_i$ e $V_j$. Ogni $U_i \cap V_j$ è la controimmagine di un aperto affine, quindi è quasicompatto. Quindi $P \cap Q$ è quasicompatto.

Un'immersione chiusa è affine per il @cor:fpr-closed-pieces, quindi è quasicompatta. Questo dà l'ultima affermazione.
:::

::: lean prop:vlc-quasi-separated
:::

## Le varietà di G7

Sia $k$ algebricamente chiuso. Per il @thm:schm-varieties uno schema ridotto $Y$ di tipo finito su $k$ è la stessa cosa di una prevarietà $Y_0$, l'insieme dei suoi punti chiusi. Le [[separated-prevariety|prevarietà separate]] di G7 sono quelle con diagonale chiusa in $Y_0 \times Y_0$ (@def:vspc-variety).

::: proposition prop:vlc-g7 (Le due definizioni coincidono) {lean="none: the statement compares with the definition of G7, a link that is left to a later pass"}
Sia $k$ un campo algebricamente chiuso e $Y$ uno schema ridotto di tipo finito su $k$. Allora $Y$ è separato su $k$ esattamente quando $Y_0$ è una prevarietà separata.
:::

Quindi il funtore $Y \mapsto Y_0$ dà un'equivalenza tra gli schemi ridotti separati di tipo finito su $k$ e le varietà di G7. La dimostrazione è l'@exr:vlc-g7. Confronta il prodotto di prevarietà della @prop:vspc-products con $Y \times_k Y$. I punti chiusi di $Y \times_k Y$ sono le coppie di punti chiusi. Un chiuso di $Y \times_k Y$ è determinato dai suoi punti chiusi (@lem:schm-closed-points).

::: check chk:vlc-separated
1. Perché ogni morfismo tra schemi affini è separato?
2. Incolla tre copie di $\mathbb{A}^1_k$ lungo i complementi delle origini mediante l'identità. Quanti punti stanno nella chiusura della diagonale e non sulla diagonale?
3. Sia $X \to S$ un morfismo tale che $X \to X \times_S X$ sia un'immersione aperta con immagine chiusa. Il morfismo $X \to S$ è separato?
4. Sia $S$ la retta con due origini. L'identità $S \to S$ è separata? E $S \to \operatorname{Spec} k$ è separato?
:::
