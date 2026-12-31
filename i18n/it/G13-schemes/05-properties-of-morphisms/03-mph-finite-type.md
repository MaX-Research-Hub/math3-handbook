---
title: Tipo finito
source: content/G13-schemes/05-properties-of-morphisms/03-mph-finite-type.md
source_hash: "1999c3d3"
translator: agent
reviewed_by: ""
---

## Un numero finito di generatori e di relazioni

L'anello $\mathbb{Z}[1/2]$ è generato su $\mathbb{Z}$ da un elemento, e $\mathbb{Q}$ non è generato da un numero finito di elementi. Sia $A$ un anello. Una $A$-algebra $B$ è *finitamente generata*, o *di tipo finito*, se esiste una suriezione $A[x_1, \dots, x_n] \to B$ di $A$-algebre. È *di presentazione finita* se esiste una tale suriezione il cui nucleo è un ideale finitamente generato. Allora $B \cong A[x_1, \dots, x_n]/(f_1, \dots, f_r)$, un anello che puoi scrivere con un numero finito di simboli.

Per un anello noetheriano $A$ le due nozioni coincidono, perché $A[x_1, \dots, x_n]$ è noetheriano. In generale sono diverse. Sia $A = k[x_1, x_2, \dots]$ e $B = A/(x_1, x_2, \dots) = k$. Allora $B$ è generato da zero elementi, ma il nucleo di $A \to B$ non è finitamente generato. Un'altra scelta di generatori potrebbe dare un nucleo finitamente generato? La proposizione seguente dice di no.

::: proposition prop:mph-presentation (La scelta dei generatori non conta) {lean="none: the proof is long and is left to a later pass"}
Sia $B$ una $A$-algebra di presentazione finita e sia $\varphi : A[y_1, \dots, y_m] \to B$ una qualsiasi suriezione di $A$-algebre. Allora $\ker\varphi$ è un ideale finitamente generato.
:::

::: proof
Sia $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ e indichiamo con $\bar{x}_i$ la classe di $x_i$. Scegli polinomi $P_i \in A[y_1, \dots, y_m]$ tali che $\varphi(P_i) = \bar{x}_i$ e polinomi $Q_j \in A[x_1, \dots, x_n]$ tali che $Q_j(\bar{x}) = \varphi(y_j)$. Sia $J'$ l'ideale di $A[y_1, \dots, y_m]$ generato dagli elementi seguenti, in numero finito
$$ f_l(P_1, \dots, P_n) , \qquad y_j - Q_j(P_1, \dots, P_n) . $$ {#eq:mph-presentation}
Allora $\varphi$ li manda in $f_l(\bar{x}) = 0$ e $\varphi(y_j) - Q_j(\bar{x}) = 0$. Quindi $J' \subseteq \ker\varphi$.

Per il primo tipo di relazioni, $\bar{x}_i \mapsto P_i$ definisce un omomorfismo $\psi : B \to A[y_1, \dots, y_m]/J'$. La composizione $\psi \circ \varphi$ manda $y_j$ in $Q_j(P_1, \dots, P_n)$, che è la classe di $y_j$ per il secondo tipo di relazioni. Quindi $\psi \circ \varphi$ è l'applicazione quoziente. Perciò ogni elemento di $\ker\varphi$ appartiene a $J'$.
:::

::: lemma lem:mph-algebra-pieces (Tipo finito a pezzi) {lean="none: the proof is long and is left to a later pass"}
Sia $A \to B$ un omomorfismo di anelli.

1. Se $B$ è di tipo finito su $A$ e $C$ è di tipo finito su $B$, allora $C$ è di tipo finito su $A$. Per ogni $A \to A'$ l'anello $B \otimes_A A'$ è di tipo finito su $A'$. L'anello $A_a$ è di tipo finito su $A$.
2. Siano $b_1, \dots, b_n$ elementi che generano l'ideale $B$. Se tutti gli anelli $B_{b_i}$ sono di tipo finito su $A$, allora anche $B$ lo è.

Entrambe le affermazioni valgono con «di presentazione finita» al posto di «di tipo finito».
:::

::: proof
1. Metti insieme i generatori di $B$ e di $C$, e anche le relazioni. Un cambio di base ha gli stessi generatori e le immagini delle relazioni. Inoltre $A_a = A[x]/(ax - 1)$ per la @prop:lclz-away-quotient.
2. *Tipo finito.* Scrivi $1 = \sum_i c_i b_i$. L'anello $B_{b_i}$ ha un numero finito di generatori e possiamo supporre che siano della forma $x/b_i^N$ con $x \in B$. Sia $B'$ la sottoalgebra di $B$ generata da tutti questi $x$, dai $b_i$ e dai $c_i$. Allora $B'_{b_i} \to B_{b_i}$ è un isomorfismo per ogni $i$ e i $b_i$ generano l'ideale $B'$. Quindi il $B'$-modulo $B/B'$ diventa $0$ invertendo ogni $b_i$ e $B/B' = 0$.

   *Presentazione finita.* Per la prima parte esiste una suriezione $\varphi : P = A[y_1, \dots, y_m] \to B$. Sia $J$ il suo nucleo e scegli $\beta_i, \gamma_i \in P$ tali che $\varphi(\beta_i) = b_i$ e $\varphi(\gamma_i) = c_i$. Allora $h = 1 - \sum_i \gamma_i\beta_i$ appartiene a $J$. L'anello $P_{\beta_i}$ è un quoziente di un anello di polinomi in $m + 1$ variabili. Quindi per la @prop:mph-presentation il nucleo $J_{\beta_i}$ di $P_{\beta_i} \to B_{b_i}$ è finitamente generato. Sia $J' \subseteq J$ generato da $h$ e da un numero finito di elementi di $J$ che generano tutti i $J_{\beta_i}$. In $P/J'$ si ha $\sum_i \gamma_i\beta_i = 1$. Il $P/J'$-modulo $J/J'$ diventa $0$ invertendo ogni $\beta_i$. Quindi $J = J'$.
:::

## La definizione

::: definition def:mph-finite-type (Morfismo di tipo finito e di presentazione finita)
Sia $f : X \to Y$ un morfismo di schemi. È *localmente di tipo finito* se $\mathcal{O}_X(U)$ è una $\mathcal{O}_Y(V)$-algebra di tipo finito per tutti gli aperti affini $V \subseteq Y$ e $U \subseteq f^{-1}(V)$. È un **morfismo di tipo finito** se è anche quasicompatto.

È *localmente di presentazione finita* se queste algebre sono di presentazione finita. È un **morfismo di presentazione finita** se è anche quasicompatto e quasiseparato.
:::

::: lean def:mph-finite-type
:::

::: proposition prop:mph-finite-type-test (Una coppia di ricoprimenti basta) {lean="none: the proof is long and is left to a later pass"}
Sia $Y = \bigcup_i V_i$ un ricoprimento aperto affine e, per ogni $i$, sia $f^{-1}(V_i) = \bigcup_j U_{ij}$ un ricoprimento aperto affine. Se ogni $\mathcal{O}_X(U_{ij})$ è di tipo finito su $\mathcal{O}_Y(V_i)$, allora $f$ è localmente di tipo finito. Lo stesso vale per la presentazione finita.
:::

::: proof
Siano $V \subseteq Y$ e $U \subseteq f^{-1}(V)$ aperti affini e sia $x \in U$. Scegli $i$ e $j$ tali che $x \in U_{ij}$. Per la parte 3 della @prop:schm-basis esiste un intorno $V'$ di $f(x)$ che è un aperto principale di $V$ e di $V_i$. Per la stessa proposizione esiste un intorno $W$ di $x$ che è un aperto principale di $U$ e di $U_{ij}$. Sia $U' = W \cap f^{-1}(V')$. La controimmagine di $V'$ in $U$ e in $U_{ij}$ è un aperto principale, quindi $U'$ è un aperto principale di entrambi. Per la parte 1 del @lem:mph-algebra-pieces, $\mathcal{O}_X(U')$ è di tipo finito su $\mathcal{O}_Y(V_i)$. Un cambio di base lungo $\mathcal{O}_Y(V_i) \to \mathcal{O}_Y(V')$ non cambia $\mathcal{O}_X(U')$, poiché $V'$ è un aperto principale di $V_i$. Quindi $\mathcal{O}_X(U')$ è di tipo finito su $\mathcal{O}_Y(V')$ e poi su $\mathcal{O}_Y(V)$. Un numero finito degli intorni $U'$ ricopre $U$. Ora usa la parte 2 del @lem:mph-algebra-pieces.
:::

Quindi un morfismo $\operatorname{Spec} B \to \operatorname{Spec} A$ è di tipo finito esattamente quando $B$ è una $A$-algebra finitamente generata. Per $Y = \operatorname{Spec} k$ la proposizione dà: uno schema su $k$ è di tipo finito su $k$ esattamente quando è un'unione finita di aperti affini con algebre su $k$ finitamente generate. Questo è il significato delle parole nella @sec:schm-varieties.

::: proposition prop:mph-finite-type-permanence (Regole per il tipo finito)
1. «Localmente di tipo finito», «di tipo finito» e le versioni con «presentazione finita» sono proprietà locali sul codominio. Si mantengono per composizione e per cambio di base.
2. Le immersioni aperte sono localmente di presentazione finita. Le immersioni chiuse sono di tipo finito.
3. Siano $f : X \to Y$ e $g : Y \to S$ morfismi. Se $g \circ f$ è localmente di tipo finito, allora $f$ è localmente di tipo finito.
4. Sia $Y$ localmente noetheriano e sia $f : X \to Y$ localmente di tipo finito. Allora $X$ è localmente noetheriano e $f$ è localmente di presentazione finita. Se $Y$ è noetheriano e $f$ è di tipo finito, allora $X$ è noetheriano.
:::

::: proof
1. Prendi ricoprimenti affini e usa la @prop:mph-finite-type-test, la parte 1 del @lem:mph-algebra-pieces e la @prop:mph-permanence. Per il cambio di base verso $S'$ prendi gli aperti affini $U \times_V T$ del @thm:fpr-existence.
2. Per un'immersione aperta la controimmagine di un aperto affine $V$ è ricoperta dagli aperti principali $V_a$ di $V$ e $\mathcal{O}_Y(V)_a = \mathcal{O}_Y(V)[x]/(ax - 1)$ è di presentazione finita. Un'immersione chiusa è affine, e sui pezzi affini è $\operatorname{Spec} A/I \to \operatorname{Spec} A$.
3. Prendi gli aperti affini $W \subseteq S$, $V \subseteq g^{-1}(W)$ e $U \subseteq f^{-1}(V)$. Se un numero finito di elementi genera $\mathcal{O}_X(U)$ su $\mathcal{O}_S(W)$, allora essi lo generano su $\mathcal{O}_Y(V)$.
4. Un'algebra finitamente generata su un anello noetheriano è noetheriana e di presentazione finita. Se $Y$ è noetheriano, allora è un'unione finita di aperti affini $V_i$ e $f^{-1}(V_i)$ è quasicompatto. Quindi $X$ è un'unione finita di spettri di anelli noetheriani.
:::

::: lean prop:mph-finite-type-permanence
:::

Per le parti 3 e 4, ogni $S$-morfismo tra schemi di tipo finito su uno schema noetheriano $S$ è di tipo finito.

::: example ex:mph-finite-type (Di tipo finito e no)
1. $\mathbb{A}^n_S \to S$ e $\mathbb{P}^n_S \to S$ sono di tipo finito. Quindi $Z \to S$ è di tipo finito per ogni sottoschema chiuso $Z$ di $\mathbb{P}^n_S$.
2. $\operatorname{Spec}\mathbb{Z}[x]/(2x - 1) \to \operatorname{Spec}\mathbb{Z}$ è di tipo finito, mentre $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ non lo è. Quindi la fibra generica di uno schema $X$ di tipo finito su $\mathbb{Z}$ è di tipo finito su $\mathbb{Q}$, ma è di tipo finito su $\mathbb{Z}$ solo quando è vuota. Se fosse di tipo finito, il campo residuo di un punto chiuso della fibra generica conterrebbe $\mathbb{Q}$, ma un campo finitamente generato come anello è finito (@prop:nlst-z-residue).
3. L'unione disgiunta di un numero infinito di copie di $\operatorname{Spec} k$ è localmente di tipo finito su $k$ ma non di tipo finito.
:::

## Teorema di Chevalley

Torniamo alle immagini. In uno spazio noetheriano $X$, un [[constructible-set|insieme costruibile]] è un'unione finita di insiemi localmente chiusi $U \cap Z$. Questa è la @def:vdim-constructible, che G7 dà per lo spazio di una varietà. Le unioni finite, le intersezioni finite e i complementi di questi insiemi sono costruibili: il complementare di $U \cap Z$ è $(X \setminus U) \cup (X \setminus Z)$.

I morfismi di tipo finito tra schemi noetheriani mandano insiemi costruibili in insiemi costruibili. Questo è il **teorema di Chevalley sulle immagini**. Lo strumento principale è un lemma sulle algebre. Su un aperto piccolo della base, un'algebra di tipo finito è un'estensione finita di un anello di polinomi.

::: lemma lem:mph-generic-structure (La struttura su un aperto piccolo) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un dominio con campo delle frazioni $K$ e sia $B$ una $A$-algebra di tipo finito.

1. Se $B \otimes_A K = 0$, allora esiste un elemento non nullo $a \in A$ tale che $B_a = 0$.
2. Se $B \otimes_A K \ne 0$, allora esiste un elemento non nullo $a \in A$ ed elementi $t_1, \dots, t_e \in B_a$ algebricamente indipendenti su $A_a$ tali che $B_a$ sia un'algebra finita su $A_a[t_1, \dots, t_e]$. In particolare $\operatorname{Spec} B_a \to \operatorname{Spec} A_a$ è suriettiva.
:::

::: proof
Un elemento di $B$ va in $0$ in $B_K = B \otimes_A K$ esattamente quando un elemento non nullo di $A$ lo annulla. Se $B_K = 0$, allora qualche $a \ne 0$ annulla $1 \in B$ e $B_a = 0$. Questa è la parte 1.

Sia $B_K \ne 0$. Per la @prop:nlst-finite-field-normalization esistono elementi $t_1, \dots, t_e \in B_K$ algebricamente indipendenti su $K$ tali che $B_K$ sia finito su $K[t_1, \dots, t_e]$. Possiamo moltiplicare ogni $t_i$ per un elemento non nullo di $A$. Quindi possiamo supporre che $t_i$ sia l'immagine di un elemento di $B$, che chiamiamo ancora $t_i$. Siano $b_1, \dots, b_m$ generatori di $B$ su $A$. Ogni $b_j$ soddisfa un'equazione monica su $K[t_1, \dots, t_e]$ in $B_K$. In queste equazioni compare solo un numero finito di coefficienti di $K$. Quindi per un opportuno elemento non nullo $a \in A$ appartengono tutti ad $A_a$. Moltiplicando $a$ per un altro elemento non nullo, le equazioni valgono in $B_a$ e non solo in $B_K$. Quindi $B_a$ è generato da un numero finito di elementi interi su $A_a[t_1, \dots, t_e]$ ed è finito. I $t_i$ sono algebricamente indipendenti su $A_a$, poiché lo sono su $K$ in $B_K$.

*Suriettiva.* Un primo $\mathfrak{p}$ di $A_a$ è la contrazione del primo $\mathfrak{p}A_a[t_1, \dots, t_e]$ dell'anello di polinomi. Questo primo è la contrazione di un primo di $B_a$ per il @thm:intx-lying-over.
:::

::: theorem thm:mph-chevalley (Teorema di Chevalley sulle immagini)
Sia $Y$ uno schema noetheriano e sia $f : X \to Y$ un morfismo di tipo finito. Se $C \subseteq X$ è costruibile, allora $f(C)$ è costruibile in $Y$. In particolare $f(X)$ è costruibile.
:::

::: proof
*Passo 1. Basta trattare $f(X)$ per schemi affini.* L'insieme $C$ è un'unione finita di insiemi $U \cap Z$. Dai a ciascun $U \cap Z$ la struttura di sottoschema chiuso ridotto di $U$ (@prop:fpr-reduced). Lo schema $X$ è noetheriano, quindi $U \cap Z \to X$ è un morfismo di tipo finito. Possiamo quindi sostituire $X$ con $U \cap Z$ e supporre $C = X$. Ricopri $Y$ con un numero finito di aperti affini $V$ e ciascun $f^{-1}(V)$ con un numero finito di aperti affini $U$. Un sottoinsieme di $V$ che è costruibile in $V$ è costruibile in $Y$. Sia quindi $Y = \operatorname{Spec} A$ e $X = \operatorname{Spec} B$.

*Passo 2. Un passo in giù.* Sia $Z$ un sottoinsieme chiuso irriducibile di $Y$. Mostriamo che $Z$ contiene un aperto non vuoto di $Z$: esiste un aperto non vuoto $W$ tale che $W \subseteq f(X)$ oppure $W \cap f(X) = \varnothing$. Sia $Z = V(\mathfrak{p})$, quindi $A/\mathfrak{p}$ è un dominio e $f^{-1}(Z)$ è l'insieme dei primi di $B/\mathfrak{p}B$. Applica il @lem:mph-generic-structure all'algebra $B/\mathfrak{p}B$ su $A/\mathfrak{p}$. Si ottiene un elemento non nullo $a \in A/\mathfrak{p}$. Per $W = D(a) \subseteq Z$, o nessun punto di $W$ è nell'immagine, oppure tutti lo sono.

*Passo 3. Induzione noetheriana.* Supponi che $f(X)$ non sia costruibile. Tra i sottoinsiemi chiusi $Z$ di $Y$ per i quali $f(X) \cap Z$ non è costruibile ce n'è uno minimale, poiché $Y$ è uno spazio noetheriano. L'insieme vuoto è costruibile, quindi $Z \ne \varnothing$. Se fosse $Z = Z_1 \cup Z_2$ con chiusi più piccoli, allora $f(X) \cap Z$ sarebbe l'unione di due insiemi costruibili. Quindi $Z$ è irriducibile. Prendi $W$ dal Passo 2. Allora
$$ f(X) \cap Z = \big( f(X) \cap W \big) \cup \big( f(X) \cap (Z \setminus W) \big) . $$ {#eq:mph-chevalley}
Il primo insieme è $W$ o $\varnothing$. Il secondo è costruibile, poiché $Z \setminus W$ è un chiuso più piccolo. Quindi $f(X) \cap Z$ è costruibile, una contraddizione.
:::

::: lean thm:mph-chevalley
:::

La @fig:mph-chevalley segue la dimostrazione per l'applicazione della @sec:mph-opening.

::: figure fig:mph-chevalley {fig=g13-mph-chevalley width=0.95}
La dimostrazione per $(x, y) \mapsto (x, xy)$. Ogni passo esamina il chiuso $Z$ rimasto e decide su una parte aperta $W$ di $Z$. Passo 1: $Z$ è il piano e $W = D(u)$ è nell'immagine. Passo 2: $Z$ è la retta $u = 0$ e $W$, la retta privata dell'origine, non è nell'immagine. Passo 3: $Z$ è l'origine ed è nell'immagine.
:::

Le decisioni derivano dal @lem:mph-generic-structure. Prima $k[x, y]_u = k[u, v]_u$, con $e = 0$. Poi $v$ annulla l'algebra $k[x, y]/(x) = k[y]$ su $k[v]$, poiché va in $xy = 0$. Infine $k[y]$ su $k$ ha $e = 1$.

La dimostrazione è costruttiva, tranne per la scelta di un $Z$ minimale. Nella @sec:mph-computing essa diventa un algoritmo.

::: corollary cor:mph-generic-image (L'immagine vicino al punto generico) {lean="none: the proof is long and is left to a later pass"}
Sia $Y$ uno schema noetheriano irriducibile con punto generico $\eta$ e sia $f : X \to Y$ di tipo finito.

1. Se la fibra generica $X_\eta$ non è vuota, allora $f(X)$ contiene un aperto non vuoto di $Y$.
2. Se $X_\eta = \varnothing$, allora esiste un aperto non vuoto $V$ di $Y$ tale che $f^{-1}(V) = \varnothing$.
:::

::: proof
Sia $C$ un insieme costruibile di $Y$ che contiene $\eta$. Allora $\eta \in U \cap Z \subseteq C$ per un aperto $U$ e un chiuso $Z$. Quindi $Z = Y$ e $C$ contiene l'aperto non vuoto $U$. Per la parte 1 prendi $C = f(X)$ e per la parte 2 prendi il complementare di $f(X)$.
:::

La fibra generica è uno schema su un campo, ma decide ciò che accade su un aperto. Per $Y = \operatorname{Spec}\mathbb{Z}$ questo significa: un sistema di equazioni polinomiali a coefficienti interi che ha una soluzione in un campo di caratteristica $0$ ha soluzioni in campi di caratteristica $p$ per quasi tutti i $p$. Se non ne ha in caratteristica $0$, allora ne ha solo per un numero finito di $p$.

::: pitfall pit:mph-not-finite-type (Il tipo finito è necessario)
Per $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ la fibra generica non è vuota, ma l'immagine non contiene alcun aperto non vuoto. Valgono tutte le altre condizioni del @cor:mph-generic-image. Quale passo della dimostrazione non funziona? Nel @lem:mph-generic-structure un elemento $a$ deve eliminare i denominatori di tutti i generatori e qui i generatori sono infiniti.
:::

Il teorema ha una versione senza la parola noetheriano. L'immagine di un insieme costruibile mediante un morfismo di presentazione finita è costruibile, con una definizione opportuna di insieme costruibile [@grothendieck1964, Theorem 1.8.4].

::: check chk:mph-finite-type
1. Quali di queste $\mathbb{Z}$-algebre sono di tipo finito: $\mathbb{Z}[1/10]$, $\mathbb{Z}_{(5)}$, $\mathbb{Z}[\sqrt{2}]$, $\mathbb{F}_2(t)$?
2. L'inclusione $U \to Y$ della parte 2 dell'@ex:mph-quasi-compact è localmente di presentazione finita? È di tipo finito?
3. Segui i passi della dimostrazione del @thm:mph-chevalley per il morfismo $\operatorname{Spec}\mathbb{Z}[x]/(6x - 3) \to \operatorname{Spec}\mathbb{Z}$.
4. Dai un esempio di insieme costruibile di $\mathbb{A}^1_k$ che non è né aperto né chiuso, oppure dimostra che non ne esistono.
:::
