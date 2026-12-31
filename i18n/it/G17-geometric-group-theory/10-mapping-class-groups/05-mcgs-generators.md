---
title: Generatori
source: content/G17-geometric-group-theory/10-mapping-class-groups/05-mcgs-generators.md
source_hash: "776c1b7a"
translator: agent
reviewed_by: ""
---

Le matrici $T_a$ e $T_b$ generano $\mathrm{SL}(2, \mathbb{Z})$. Infatti $S = (T_aT_bT_a)^{-1}$ e $U = ST_a$ sono i due generatori del @thm:bsth-sl2. Per ogni genere un numero finito di twist genera $\operatorname{Mod}(S_g)$. La dimostrazione usa un grafo connesso di curve.

::: lemma lem:mcgs-connected (Curve che si incontrano una volta) {lean="none: not in Mathlib"}
Sia $S$ di genere $g \geq 1$. Prendi le classi di isotopia di curve non separanti come vertici, e unisci $a$ e $b$ con un lato se $i(a, b) = 1$. Questo grafo è connesso.
:::

::: proof
Siano $a$ e $b$ strette con $n = i(a, b)$ intersezioni. Procediamo per induzione su $n$. Per $n = 1$ esiste un lato.

*$n = 0$.* Cerchiamo una curva $c$ che incontri $a$ una volta e $b$ una volta. Se $a$ e $b$ sono isotope, usa il @lem:mcgs-partner. Altrimenti taglia $S$ lungo $a$ e $b$. Se il risultato è connesso, esistono archi disgiunti dal lato destro di $a$ al lato sinistro di $b$ e dal lato destro di $b$ al lato sinistro di $a$. Se ha due componenti, ognuna contiene un lato di $a$ e un lato di $b$, perché nessuna delle due curve separa. Prendi un arco in ogni componente. In tutti e due i casi gli archi formano $c$.

*$n \geq 2$.* Siano $x$ e $y$ intersezioni consecutive lungo $b$, e sia $\beta$ l'arco di $b$ tra loro. Dai una direzione ad $a$ e $b$.

Se i segni in $x$ e $y$ sono uguali, sia $c$ formata da $\beta$ e da un arco di $a$ da $y$ a $x$, e spostata di poco da $a$ e $b$. Allora $c$ incontra $a$ una volta, quindi $c$ non separa e $i(a, c) = 1$. Incontra $b$ al più $n - 1$ volte. Per induzione $c$ è connessa a $b$.

Se i segni sono opposti, $\beta$ lascia $a$ e torna dalla stessa parte. I punti $x, y$ dividono $a$ in due archi $\alpha_1, \alpha_2$. Sia $c_j$ formata da $\beta$ e $\alpha_j$, e spinta da questa parte di $a$. Allora $c_j$ è disgiunta da $a$ e incontra $b$ al più $n - 2$ volte. Con direzioni opportune, le classi di $c_1$ e $c_2$ nell'omologia della superficie chiusa $S_g$ hanno somma $a \neq 0$. Quindi una delle due non è $0$, e questa $c_j$ non separa. Per il caso $n = 0$ è connessa ad $a$, e per induzione a $b$.
:::

Per passare da una superficie all'altra serve un teorema che non dimostriamo [@farbmargalit2012]. La parte 1 è di Birman [@birman1969].

::: theorem thm:mcgs-birman (Successioni esatte di Birman, enunciato) {lean="none: not in Mathlib"}
1. Supponi che $S \setminus P$ abbia caratteristica di Eulero negativa e sia $x \in S \setminus (\partial S \cup P)$. Sia $S^x$ la superficie $S$ con il punto marcato aggiuntivo $x$. Allora l'applicazione $\operatorname{PMod}(S^x) \to \operatorname{PMod}(S)$ che dimentica $x$ è suriettiva e il suo nucleo è isomorfo a $\pi_1(S \setminus P, x)$. Un laccio semplice $\gamma$ va in $T_{\gamma_1}T_{\gamma_2}^{-1}$ o nel suo inverso, dove $\gamma_1, \gamma_2$ sono le due curve di bordo di un anello sottile attorno a $\gamma$.
2. Sia $d$ una circonferenza di $\partial S$ e sia $S^\circ$ la superficie $S$ con un disco con un punto marcato incollato lungo $d$. Allora $\operatorname{PMod}(S) \to \operatorname{PMod}(S^\circ)$ è suriettiva e il suo nucleo è generato dal twist attorno a una curva parallela a $d$.
:::

La formula si vede: spingi $x$ una volta attorno a $\gamma$ e fai svanire la spinta verso i bordi dell'anello. Allora le due metà dell'anello subiscono twist in versi opposti.

::: theorem thm:mcgs-dehn-lickorish (Dehn, Lickorish) {lean="none: not in Mathlib"}
Per $g \geq 1$ e $n \geq 0$ il gruppo $\operatorname{PMod}(S_{g,n})$ è generato da un numero finito di twist di Dehn attorno a curve non separanti. In particolare $\operatorname{Mod}(S_g)$ è finitamente generato.
:::

::: proof
*Punto di partenza.* Per $(g, n) = (1, 0)$ e $(1, 1)$ il gruppo è $\mathrm{SL}(2, \mathbb{Z})$ per il @thm:mcgs-torus, e $T_a, T_b$ lo generano.

*Da $n$ a $n + 1$.* Supponi che l'enunciato valga per $(g, n) \neq (1, 0)$, in modo che la caratteristica di Eulero $2 - 2g - n$ sia negativa. Puoi scegliere le curve dei generatori lontano dal nuovo punto $x$, così i loro twist si sollevano a $S_{g,n+1}$. Resta da generare il nucleo $\pi_1(S_g \setminus P, x)$. Questo gruppo è generato da lacci semplici $\alpha_1, \beta_1, \dots, \alpha_g, \beta_g$ che non separano $S_g$, e da lacci semplici $\delta_j$ attorno ai punti marcati. Sostituisci $\delta_j$ con un laccio semplice per $\alpha_1\delta_j$. In $S_g$ ha la classe di $\alpha_1$, quindi nemmeno questo laccio separa. Ognuno di questi lacci va in un prodotto di due twist attorno a curve della stessa classe, per il @thm:mcgs-birman.

*Da $g - 1$ a $g$, con $n = 0$ e $g \geq 2$.* Prendi $a, b$ in $S_g$ che si incontrano una volta. Taglia lungo $a$ e sia $S'$ il risultato, di genere $g - 1$ con due bordi. Se incolli sui bordi dischi con punti marcati ottieni $S_{g-1,2}$. Per induzione e per la parte 2 del @thm:mcgs-birman, usata due volte, un numero finito di twist genera $\operatorname{PMod}(S')$: twist attorno a curve che non separano $S'$, e i twist attorno ai due bordi. Quando incolli di nuovo tra loro i due bordi, gli ultimi due diventano $T_a$. Sia $G_0 \subseteq \operatorname{Mod}(S_g)$ il sottogruppo generato dalle immagini di tutti questi twist e da $T_b$.

Una classe $f$ con $f(a) = a$ che conserva la direzione di $a$ si può deformare in modo che fissi ogni punto di $a$. Allora conserva i lati di $a$ e viene da $\operatorname{PMod}(S')$, quindi $f \in G_0$. L'elemento $(T_aT_bT_a)^2 \in G_0$ inverte $a$. Quindi $G_0$ contiene ogni $f$ con $f(a) = a$.

Ora sia $f \in \operatorname{Mod}(S_g)$. Per il @lem:mcgs-connected esistono curve $a = v_0, v_1, \dots, v_m = f(a)$ con $i(v_{j}, v_{j+1}) = 1$. Dimostriamo per induzione che $v_j = h_j(a)$ per un opportuno $h_j \in G_0$. La curva $h_j^{-1}(v_{j+1})$ incontra $a$ una volta. Per la @prop:mcgs-change esiste $\varphi$ tale che $\varphi(a) = a$ e $\varphi(b) = h_j^{-1}(v_{j+1})$, con $\varphi \in G_0$. Per la @prop:mcgs-braid-relation si ha $v_{j+1} = h_j\varphi(b) = h_j\varphi T_aT_b(a)$, quindi poni $h_{j+1} = h_j\varphi T_aT_b$. Alla fine $h_m^{-1}f$ fissa $a$, quindi sta in $G_0$, e ci sta anche $f$.
:::

Dehn trovò un insieme finito di twist che genera il gruppo [@dehn1938], e Lickorish ne trovò uno con $3g - 1$ elementi [@lickorish1964]. Humphries dimostrò che i $2g + 1$ twist della @fig:mcgs-chain bastano, e che nessun numero minore di twist genera $\operatorname{Mod}(S_g)$ per $g \geq 2$ [@humphries1979]. Nell'@exr:mcgs-humphries passi dai generatori di Lickorish a quelli di Humphries.

::: figure fig:mcgs-chain {fig=g17-mcgs-chain width=1.0}
Le $2g + 1$ curve di Humphries, qui per $g = 4$. I vicini nella catena $b_1, a_1, c_1, a_2, c_2, a_3, c_3, a_4$ si incontrano una volta, e $b_2$ incontra $a_2$ una volta. Tutte le altre coppie sono disgiunte.
:::

::: check chk:mcgs-generators
1. Perché il passo da $n$ a $n + 1$ non parte da $(1, 0)$, e perché non è un problema?
2. Nella dimostrazione del @lem:mcgs-connected, quale curva $c$ ottieni sul toro per le pendenze $\frac10$ e $\frac12$?
:::
