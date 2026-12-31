---
title: Gruppi risolubili
source: content/G17-geometric-group-theory/03-growth/04-grow-solvable.md
source_hash: "3bf4dc7e"
translator: agent
reviewed_by: ""
---

I gruppi abeliani e i gruppi nilpotenti sono risolubili (@prop:solv-nilpotent-solvable), e hanno crescita polinomiale. Anche il gruppo del lampionaio è risolubile, e ha crescita esponenziale. Questa sezione mostra che un gruppo risolubile finitamente generato non ha una terza possibilità. Ci serve questo risultato per l'ultimo passo del teorema di Gromov.

::: lemma lem:grow-milnor (Lemma di Milnor)
Sia $G$ un gruppo finitamente generato di crescita subesponenziale, e sia $\pi \colon G \to \mathbb{Z}$ un omomorfismo suriettivo su $\mathbb{Z}$. Allora il nucleo $K$ di $\pi$ è finitamente generato.
:::

::: proof
Scegli $t \in G$ con $\pi(t) = 1$. Se $s_1, \dots, s_k$ generano $G$, allora gli elementi $x_j = s_j t^{-\pi(s_j)}$ stanno in $K$, e $t, x_1, \dots, x_k$ generano $G$. Prendi questi elementi e i loro inversi come insieme $S$. Una parola in essi è un prodotto di fattori $t^i x_j^{\pm 1} t^{-i}$, con una potenza di $t$ dietro. Questa potenza è $1$ per un elemento di $K$. Quindi $K$ è generato dagli elementi $t^i x_j t^{-i}$ con $i \in \mathbb{Z}$ e $1 \leq j \leq k$.

Fissa $j$, scrivi $x = x_j$ e $y_i = t^i x t^{-i}$. Per $n \geq 0$ e $\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$ si ha
$$ x^{\epsilon_0} t \, x^{\epsilon_1} t \cdots x^{\epsilon_n} t = y_0^{\epsilon_0} y_1^{\epsilon_1} \cdots y_n^{\epsilon_n} \, t^{n+1} . $$ {#eq:grow-choices}
La lunghezza è al più $2n + 2$. Se i prodotti $2^{n+1}$ fossero tutti diversi per ogni $n$, allora $b(2n + 2) \geq 2^{n+1}$ e il tasso sarebbe almeno $\sqrt2$. Quindi per qualche $n$ due scelte diverse $\epsilon$ e $\delta$ danno lo stesso prodotto. Sia $m$ l'indice più grande con $\epsilon_m \neq \delta_m$. Cancella i fattori uguali nel secondo membro e ottieni $y_m \in \langle y_0, \dots, y_{m-1} \rangle$. La coniugazione per $t$ dà
$$ y_{m+1} \in \langle y_1, \dots, y_m \rangle \subseteq \langle y_0, \dots, y_{m-1} \rangle , $$
e per induzione tutti gli $y_i$ con $i \geq 0$ stanno in $\langle y_0, \dots, y_{m-1} \rangle$. Lo stesso ragionamento con $t^{-1}$ al posto di $t$ dà un numero $m'$ tale che tutti gli $y_i$ con $i \leq 0$ stanno in $\langle y_0, y_{-1}, \dots, y_{-m'+1} \rangle$. Quindi un numero finito degli $y_i$ genera tutti gli altri. Questo vale per ogni $j$, quindi $K$ è finitamente generato.
:::

L'ipotesi sulla crescita è necessaria. Per il gruppo del lampionaio e $\pi(A, p) = p$ il nucleo è il gruppo di tutti gli insiemi finiti di lampade. Un numero finito di insiemi genera solo un gruppo finito, quindi il nucleo non è finitamente generato. Per il lemma $L_2$ ha crescita esponenziale, e questa dimostrazione non ha bisogno di nessuna formula per la lunghezza.

## Gruppi policiclici

::: definition def:grow-polycyclic (Gruppo policiclico)
Un **gruppo policiclico** è un gruppo $G$ che ha una catena di sottogruppi $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_l = 1$ tale che ogni $G_{i+1}$ è normale in $G_i$ e ogni quoziente $G_i/G_{i+1}$ è ciclico. Chiamiamo $l$ la lunghezza della catena.
:::

::: lemma lem:grow-polycyclic (Proprietà dei gruppi policiclici)
1. I sottogruppi e i quozienti dei gruppi policiclici sono policiclici. Se $N$ è normale in $G$, e $N$ e $G/N$ sono policiclici, allora $G$ è policiclico.
2. Ogni sottogruppo di un gruppo policiclico è finitamente generato.
3. I gruppi nilpotenti finitamente generati sono policiclici.
:::

::: proof
*1.* $G$ abbia la catena $(G_i)$. Per $H \leq G$ il gruppo $(H \cap G_i)/(H \cap G_{i+1})$ si immerge in $G_i/G_{i+1}$, quindi è ciclico. Per un quoziente $q \colon G \to Q$ il gruppo $q(G_i)/q(G_{i+1})$ è un quoziente di $G_i/G_{i+1}$. Per l'ultima affermazione, disponi la controimmagine di una catena di $G/N$ davanti a una catena di $N$.

*2.* Per la parte 1 basta considerare il gruppo $G$ stesso. Per ogni $i$ scegli $g_i \in G_i$ la cui immagine genera $G_i/G_{i+1}$. Allora $g_0, \dots, g_{l-1}$ generano $G$.

*3.* Per il Passo 1 nella dimostrazione del @thm:grow-nilpotent ogni $\gamma_i/\gamma_{i+1}$ è un gruppo abeliano finitamente generato. Quindi è un prodotto finito di gruppi ciclici. Le controimmagini di questi prodotti danno la catena.
:::

Un gruppo risolubile può non essere policiclico: il gruppo del lampionaio è finitamente generato e risolubile, e ha un sottogruppo che non è finitamente generato.

## Le matrici

Un gruppo policiclico è fatto di gruppi ciclici. Uno di essi agisce sugli altri per coniugazione, e su un gruppo $\mathbb{Z}^r$ questa azione è una matrice a coefficienti interi. I suoi autovalori decidono la crescita.

::: lemma lem:grow-kronecker (Teorema di Kronecker)
Sia $M \in \mathrm{GL}(r, \mathbb{Z})$ con tutti gli autovalori di modulo $1$ in $\mathbb{C}$. Allora ogni autovalore di $M$ è una radice dell'unità.
:::

::: proof
Per $k \geq 1$ il polinomio caratteristico di $M^k$ ha coefficienti interi. Le sue radici sono i numeri $\lambda^k$ per gli autovalori $\lambda$ di $M$, quindi hanno modulo $1$. Il coefficiente di $X^{r-j}$ è a meno del segno la somma di tutti i prodotti di $j$ radici, quindi il suo modulo è al più $\binom{r}{j}$. C'è solo un numero finito di questi polinomi, e insieme hanno solo un numero finito di radici. Quindi per ogni autovalore $\lambda$ i numeri $\lambda, \lambda^2, \lambda^3, \dots$ stanno in un insieme finito. Allora $\lambda^k = \lambda^l$ per qualche $k < l$, e $\lambda^{l-k} = 1$.
:::

::: theorem thm:grow-milnor-wolf (Crescita dei gruppi risolubili)
Un gruppo risolubile finitamente generato ha crescita esponenziale, oppure è virtualmente nilpotente e ha crescita polinomiale.
:::

Questo è il **teorema di Milnor-Wolf**. Milnor dimostrò che un gruppo risolubile finitamente generato senza crescita esponenziale è policiclico [@milnor1968b], e Wolf trattò i gruppi policiclici [@wolf1968]. La nostra dimostrazione ha le stesse due parti. La prima usa il @lem:grow-milnor, e la seconda usa gli autovalori.

::: proof
I gruppi virtualmente nilpotenti hanno crescita polinomiale per la Sezione 3.3. Quindi sia $G$ finitamente generato, risolubile e di crescita subesponenziale. Mostriamo che $G$ è virtualmente nilpotente. Per la parte 2 della @prop:grow-invariant anche ogni sottogruppo finitamente generato di $G$ ha crescita subesponenziale.

*Passo 1: $G$ è policiclico.* Prima sia $N$ un sottogruppo normale di $G$ tale che $G/N$ sia abeliano. Allora $G/N \cong \mathbb{Z}^r \times F$ con un gruppo finito $F$ (@thm:fab-structure). Affermiamo che $N$ è finitamente generato, per induzione su $r$. Se $r = 0$, allora $N$ ha indice finito in $G$. Se $r \geq 1$, proietta $G$ su un fattore $\mathbb{Z}$. Per il @lem:grow-milnor il nucleo $K$ è finitamente generato. Ha crescita subesponenziale, e $K/N \cong \mathbb{Z}^{r-1} \times F$. Quindi l'induzione si applica a $K$ e $N$.

Ora usiamo l'induzione sulla lunghezza della serie derivata (@def:solv-derived-series). Se $G$ è abeliano, è policiclico. Altrimenti $N = [G, G]$ è finitamente generato per l'affermazione, è risolubile con una serie derivata più corta, e ha crescita subesponenziale. Quindi $N$ è policiclico, e lo è anche $G$ per il @lem:grow-polycyclic.

*Passo 2: riduzione a un gruppo nilpotente e a un altro elemento.* Usiamo l'induzione sulla lunghezza $l$ di una catena per il gruppo policiclico $G$. Per $l = 0$ il gruppo è banale. Sia $l \geq 1$. Il gruppo $G_1$ ha una catena di lunghezza $l - 1$, quindi ha un sottogruppo nilpotente $N_0$ di qualche indice finito $m$. Se $G/G_1$ è finito, allora $N_0$ ha indice finito in $G$, e abbiamo finito. Quindi sia $G/G_1 \cong \mathbb{Z}$, e sia $t \in G$ un elemento la cui immagine lo genera.

La coniugazione per $t$ può non lasciare invariante $N_0$. Sia $N$ l'intersezione di tutti i sottogruppi di indice $m$ in $G_1$. Per il @lem:wmet-finitely-many ce n'è solo un numero finito, quindi $N$ ha indice finito in $G_1$. Ogni automorfismo di $G_1$ permuta questi sottogruppi, quindi lascia invariante $N$. Inoltre $N \subseteq N_0$ è nilpotente. Quindi $tNt^{-1} = N$, e $N \langle t \rangle$ è un sottogruppo. Ha indice finito in $G = G_1 \langle t \rangle$: se $G_1$ è l'unione delle classi laterali $g_i N$, allora $G$ è l'unione delle $g_i N \langle t \rangle$. Basta trattare $N \langle t \rangle$, quindi d'ora in poi sia $G = N \langle t \rangle$.

*Passo 3: le matrici.* Sia $N = \gamma_1 \supseteq \gamma_2 \supseteq \dots \supseteq \gamma_{c+1} = 1$ la serie centrale inferiore di $N$. L'applicazione $\tau(g) = tgt^{-1}$ lascia invariante ogni $\gamma_i$ e agisce su $A_i = \gamma_i/\gamma_{i+1}$. Questo gruppo è abeliano e finitamente generato. Sia $F_i$ il suo sottogruppo finito di elementi di ordine finito. Allora $\tau$ agisce su $A_i/F_i \cong \mathbb{Z}^{r_i}$ mediante una matrice $M_i \in \mathrm{GL}(r_i, \mathbb{Z})$.

*Passo 4: tutti gli autovalori hanno modulo $1$.* Supponi che $M = M_i$ abbia un autovalore il cui modulo non è $1$. Il prodotto di tutti gli autovalori è $\det M = \pm 1$, quindi esiste un autovalore $\lambda$ con $|\lambda| > 1$. Scegli $k$ con $|\lambda|^k \geq 2$ e poni $\mu = \lambda^k$. La trasposta di $M^k$ ha autovalore $\mu$. Quindi esiste un'applicazione lineare $\phi \colon \mathbb{C}^{r_i} \to \mathbb{C}$ con $\phi \neq 0$ e $\phi(M^k v) = \mu \, \phi(v)$ per ogni $v$. Scegli $v \in \mathbb{Z}^{r_i}$ con $\phi(v) \neq 0$, e $x \in \gamma_i$ con immagine $v$ in $A_i/F_i$. Con $u = t^k$ si ha come nell'@eq:grow-choices
$$ u x^{\epsilon_1} u x^{\epsilon_2} \cdots u x^{\epsilon_n} = \Big( \prod_{j=1}^{n} u^j x^{\epsilon_j} u^{-j} \Big) u^n , \qquad \epsilon_j \in \{ 0, 1 \} . $$ {#eq:grow-strings}
Il prodotto tra parentesi sta in $\gamma_i$, e $\phi$ manda la sua immagine in $A_i/F_i$ in $\phi(v) \sum_j \epsilon_j \mu^j$. Supponi che due scelte $\epsilon$ e $\delta$ diano lo stesso elemento, e sia $m$ l'indice più grande con $\epsilon_m \neq \delta_m$. Allora
$$ |\mu|^m \leq \sum_{j=1}^{m-1} |\mu|^j = \frac{|\mu|^m - |\mu|}{|\mu| - 1} \leq |\mu|^m - |\mu| , $$
una contraddizione. Quindi i $2^n$ elementi nell'@eq:grow-strings sono tutti diversi. La loro lunghezza è al più $n(k|t| + |x|)$, quindi $G$ ha crescita esponenziale. Questo contraddice la nostra ipotesi.

*Passo 5: un sottogruppo nilpotente.* Per il @lem:grow-kronecker tutti gli autovalori di tutti gli $M_i$ sono radici dell'unità. Scegli $k \geq 1$ tale che $\lambda^k = 1$ per ognuno di essi, e tale che $\sigma = \tau^k$ sia l'identità su ogni gruppo finito $F_i$. Allora $M_i^k$ ha come unico autovalore $1$. Per il teorema di Cayley-Hamilton $(M_i^k - 1)^{r_i} = 0$. Quindi $(\sigma - 1)^{r_i} A_i \subseteq F_i$ e $(\sigma - 1)^{r_i + 1} A_i = 0$.

Sia $H = N \langle t^k \rangle$. Ha indice finito in $G$. Sia $\gamma_{i,j}$ la controimmagine di $(\sigma - 1)^j A_i$ in $\gamma_i$. Ottieni la catena
$$ H \supseteq N = \gamma_{1,0} \supseteq \gamma_{1,1} \supseteq \dots \supseteq \gamma_{1,r_1+1} = \gamma_2 = \gamma_{2,0} \supseteq \gamma_{2,1} \supseteq \dots \supseteq 1 , $$
e mostriamo che è una serie centrale (@def:solv-central-series). $H/N$ è abeliano. Sia $y \in \gamma_{i,j}$. Per $g \in N$ si ha $[g, y] \in \gamma_{i+1} \subseteq \gamma_{i,j+1}$. La classe di $[t^k, y] = \sigma(y) y^{-1}$ in $A_i$ è $(\sigma - 1)$ applicato alla classe di $y$, quindi $[t^k, y] \in \gamma_{i,j+1}$. Poiché $\sigma(A_i) = A_i$, l'applicazione $\sigma$ manda l'immagine di $\gamma_{i,j+1}$ in $A_i$ su se stessa. Questi fatti mostrano che $N$ e $t^k$ normalizzano $\gamma_{i,j+1}$, e che $y$ è centrale modulo $\gamma_{i,j+1}$. Quindi $[H, \gamma_{i,j}] \subseteq \gamma_{i,j+1}$, e $H$ è nilpotente.
:::

::: example ex:grow-cat (Tre matrici)
Sia $M \in \mathrm{GL}(2, \mathbb{Z})$, e sia $G_M = \mathbb{Z}^2 \rtimes \mathbb{Z}$ il gruppo in cui $t$ agisce mediante $tvt^{-1} = Mv$.

- Per $M = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ gli autovalori sono $\frac{3 \pm \sqrt5}{2}$, e quello maggiore è $2.618$. Quindi nel Passo 4 basta $k = 1$. Con $v = (1, 0)$ le parole $tv^{\epsilon_1} \cdots tv^{\epsilon_n}$ danno $2^n$ elementi diversi di lunghezza al più $2n$, e il tasso è almeno $\sqrt2$ (@fig:grow-solvable).
- Per $M = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ l'unico autovalore è $1$. Il gruppo è $H(\mathbb{Z})$: prendi $x = t$, e per $v$ gli elementi $z^a y^b$. Ha grado $4$.
- Per $M = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ gli autovalori sono $\pm i$ e $M^4 = 1$. Il sottogruppo $\mathbb{Z}^2 \langle t^4 \rangle \cong \mathbb{Z}^3$ ha indice $4$, quindi il grado è $3$.
:::

::: figure fig:grow-solvable {fig=g17-grow-solvable width=1.0}
Le parole $tv^{\epsilon_1} tv^{\epsilon_2} \cdots tv^{\epsilon_n}$ in $\mathbb{Z}^2 \rtimes \mathbb{Z}$ per la prima matrice dell'@ex:grow-cat e $v = (1, 0)$. (a) Per $n = 3$ le scelte danno un albero binario. Ogni cammino aggiunge $0$ o $M^jv$ nel passo $j$. (b) Le $2^6 = 64$ somme $\sum \epsilon_j M^j v$ per $n = 6$, tutte diverse. Stanno vicino alla retta dell'autovalore maggiore.
:::

::: check chk:grow-solvable
1. Quale $y_m$ puoi prendere nella dimostrazione del @lem:grow-milnor per $G = H(\mathbb{Z})$, $\pi(p, q, r) = p$, $t = x$ e il generatore $y$ di $K$?
2. Perché $\lambda = \frac{3 + 4i}{5}$ non è un autovalore di una matrice in $\mathrm{GL}(r, \mathbb{Z})$ i cui autovalori hanno tutti modulo $1$?
3. Dimostra con il @lem:grow-milnor che $BS(1, 2)$ ha crescita esponenziale.
:::
