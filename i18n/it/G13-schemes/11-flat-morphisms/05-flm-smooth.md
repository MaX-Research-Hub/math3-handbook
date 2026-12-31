---
title: Piatto e liscio
source: content/G13-schemes/11-flat-morphisms/05-flm-smooth.md
source_hash: "4074535b"
translator: agent
reviewed_by: ""
---

Nel Capitolo 10 un morfismo era liscio se localmente era dato da $r$ equazioni con un minore $r \times r$ invertibile. Le fibre di un morfismo così sono lisce, ma le fibre lisce non bastavano: l'inclusione dell'origine nella retta ha fibre lisce. Ora vedrai che la piattezza è la condizione mancante.

## Dividere per una funzione

Supponi che una famiglia sia piatta e che una funzione non sia un divisore dello zero su una fibra. Allora i suoi zeri formano di nuovo una famiglia piatta vicino a questa fibra.

::: lemma lem:flm-slicing (Affettare una famiglia piatta) {lean="none: the proof is long and is left to a later pass"}
Sia $(A, \mathfrak{m}) \to (B, \mathfrak{n})$ un omomorfismo locale di anelli locali noetheriani e sia $M$ un $B$-modulo di tipo finito piatto su $A$. Sia $b \in B$ tale che la moltiplicazione per $b$ sia iniettiva su $M/\mathfrak{m}M$. Allora è iniettiva su $M$ e $M/bM$ è piatto su $A$.
:::

::: proof
*Iniettività su $M$.* Poiché $M$ è piatto, l'inclusione $\mathfrak{m}^n \to A$ dà $\mathfrak{m}^n \otimes_A M \cong \mathfrak{m}^nM$, e quindi
$$ \mathfrak{m}^nM/\mathfrak{m}^{n + 1}M \cong \mathfrak{m}^n/\mathfrak{m}^{n + 1} \otimes_{A/\mathfrak{m}} M/\mathfrak{m}M . $$
Questa è una somma diretta di copie di $M/\mathfrak{m}M$, quindi la moltiplicazione per $b$ è iniettiva su di essa. Sia $u \in M$ con $bu = 0$. Se $u \in \mathfrak{m}^nM$, allora $u \in \mathfrak{m}^{n + 1}M$. Quindi $u \in \bigcap_n \mathfrak{m}^nM \subseteq \bigcap_n \mathfrak{n}^nM$. Questa intersezione è $0$ per il @thm:acmp-krull-intersection.

*Lo stesso modulo un ideale.* Sia $I \subseteq \mathfrak{m}$ un ideale. Allora $M/IM$ è piatto su $A/I$ (@prop:flt-base-change), è di tipo finito su $B/IB$ e ha lo stesso quoziente $M/\mathfrak{m}M$. Per il primo passo la moltiplicazione per $b$ è iniettiva su $M/IM$.

*Piattezza.* Usa il criterio per gli ideali (@thm:flt-ideal-criterion). Sia $I \subseteq \mathfrak{m}$ un ideale e $z \in I \otimes_A M/bM$ un elemento con immagine $0$ in $M/bM$. Solleva $z$ a un $w \in I \otimes_A M$. L'immagine di $w$ in $M$ sta in $IM$ ed è $bu$ per qualche $u \in M$. Per il secondo passo $u \in IM$. Quindi $u$ è l'immagine di qualche $w' \in I \otimes_A M$. Gli elementi $w$ e $bw'$ hanno la stessa immagine $bu$ in $M$. Poiché $M$ è piatto, $I \otimes_A M \to M$ è iniettiva e $w = bw'$. Quindi $z = 0$.
:::

L'ipotesi è sulla fibra e non su $M$. Per $A = k[t]_{(t)}$, $B = M = k[t, x]_{(t, x)}$ e $b = tx$, la moltiplicazione per $b$ è iniettiva su $M$. Ma $b = 0$ sulla fibra e $M/bM$ ha torsione.

## I morfismi lisci sono piatti

::: theorem thm:flm-smooth (Liscio significa piatto con fibre lisce)
Sia $S$ uno schema localmente noetheriano e $f : X \to S$ un morfismo localmente di tipo finito. Sia $x \in X$ e $s = f(x)$. Allora $f$ è liscio in $x$ esattamente quando $f$ è piatto in $x$ e la fibra $X_s$ è liscia sul campo $\kappa(s)$ in $x$. In questo caso le dimensioni relative di $f$ e di $X_s$ in $x$ coincidono.
:::

::: proof
Puoi supporre che $S = \operatorname{Spec} A$ con $A$ noetheriano e $X = \operatorname{Spec} P/J$ con $P = A[x_1, \dots, x_n]$. Sia $\mathfrak{q} \supseteq J$ il primo di $x$ in $P$ e $\mathfrak{p}$ il primo di $s$ in $A$. L'anello $R = P_{\mathfrak{q}}$ è piatto su $A_{\mathfrak{p}}$, poiché $P$ è libero su $A$. L'anello $\bar{R} = R/\mathfrak{p}R$ è l'anello locale di $\mathbb{A}^n_{\kappa(s)}$ in $x$ ed è regolare (@prop:rlr-polynomial). Per $g \in R$ indica con $\bar{g} \in \bar{R}$ la sua immagine.

*Una sequenza di equazioni.* Siano $f_1, \dots, f_r \in \mathfrak{q}$ tali che un minore $r \times r$ di $(\partial f_i/\partial x_j)$ non sia $0$ in $\kappa(x)$. Allora $R/(f_1, \dots, f_r)R$ è piatto su $A_{\mathfrak{p}}$. Infatti, come nella dimostrazione del @thm:smo-regular, i vettori delle derivate in $x$ dipendono solo dalle classi dei $\bar{f}_i$ in $\bar{\mathfrak{m}}/\bar{\mathfrak{m}}^2$, dove $\bar{\mathfrak{m}}$ è l'ideale massimale di $\bar{R}$. Quindi queste classi sono linearmente indipendenti. Per la @prop:rlr-quotient ogni anello $\bar{R}/(\bar{f}_1, \dots, \bar{f}_i)$ è regolare, quindi è un dominio (@thm:rlr-domain), e $\bar{f}_{i + 1}$ non è $0$ in esso. Applica il @lem:flm-slicing $r$ volte. Nel passo $i + 1$ prendi l'anello $R$, il modulo $R/(f_1, \dots, f_i)R$ e l'elemento $f_{i + 1}$.

*Liscio implica piatto.* Sia $f$ liscio in $x$. Dopo aver ristretto $X$ e $S$ ottieni una forma standard, $J = (f_1, \dots, f_r)$ con un minore $r \times r$ non nullo in $x$. Per il passo precedente $\mathcal{O}_{X,x} = R/JR$ è piatto su $A_{\mathfrak{p}}$. La fibra è liscia per la @prop:smo-permanence, con la stessa dimensione relativa $n - r$.

*Il viceversa.* Sia $f$ piatto in $x$ e $X_s$ liscio in $x$. Per la dimostrazione del @thm:smo-regular per la fibra esistono $f_1, \dots, f_r \in J$ tali che un minore $r \times r$ delle derivate non sia $0$ in $x$, e
$$ J\bar{R} = (\bar{f}_1, \dots, \bar{f}_r) . $$ {#eq:flm-fibre-equations}
Qui $n - r$ è la dimensione relativa di $X_s$ in $x$. Mostra che $JR = (f_1, \dots, f_r)R$. Sia $R' = R/(f_1, \dots, f_r)R$ e $J' = JR/(f_1, \dots, f_r)R$. Quindi $R'/J' = \mathcal{O}_{X,x}$ è piatto su $A_{\mathfrak{p}}$. Per l'@eq:flm-fibre-equations si ha $J' \subseteq \mathfrak{p}R'$.

Vale $J' = \mathfrak{p}J'$. Sia infatti $g = \sum_i p_iu_i \in J'$ con $p_i \in \mathfrak{p}A_{\mathfrak{p}}$ e $u_i \in R'$. Allora $\sum_i p_iu_i = 0$ in $R'/J'$. Questa relazione è banale (@thm:flt-equational): esistono $a_{ij} \in A_{\mathfrak{p}}$ e $v_j \in R'$ con $\sum_i p_ia_{ij} = 0$ per ogni $j$ e $u_i - \sum_j a_{ij}v_j \in J'$. Quindi
$$ g = \sum_i p_i\Bigl( u_i - \sum_j a_{ij}v_j \Bigr) \in \mathfrak{p}J' . $$

L'ideale $J'$ è di tipo finito sull'anello locale $R'$ e $\mathfrak{p}R'$ sta nell'ideale massimale. Quindi $J' = 0$ per il lemma di Nakayama. Poiché $J$ è di tipo finito, $J$ e $(f_1, \dots, f_r)$ coincidono dopo aver invertito un elemento $h \in P \setminus \mathfrak{q}$. Quindi vicino a $x$ lo schema $X$ è un sottoschema aperto di $\operatorname{Spec} P/(f_1, \dots, f_r)$ e $f$ è liscio in $x$ di dimensione relativa $n - r$ per il @lem:smo-minor.
:::

::: lean thm:flm-smooth
:::

Per una base non noetheriana il teorema vale per i morfismi localmente di presentazione finita [@grothendieck1967, Théorème 17.5.1].

Per la dimensione relativa $0$ il teorema dà la definizione di morfismo étale in molti libri: con $S$ e $f$ come sopra, $f$ è étale in $x$ esattamente quando è piatto e non ramificato in $x$. Infatti $\Omega_{X/S} \otimes \kappa(x)$ dipende solo dalla fibra e su un campo non ramificato ed étale sono la stessa cosa (@prop:smo-unramified).

::: example ex:flm-smooth (Tutte e due le condizioni sono necessarie)
1. La famiglia $xy = t$ è piatta sulla retta dei $t$. Tutte le fibre sono lisce tranne quella sopra $0$, che non è liscia nell'origine. Quindi $(x, y) \mapsto xy$ è liscio esattamente fuori dall'origine (confronta @exr:smo-product-map).
2. L'inclusione dell'origine in $\mathbb{A}^1_k$ ha fibre lisce. Non è piatta, poiché $k = k[t]/(t)$ ha torsione.
:::

## Conseguenze

::: corollary cor:flm-smooth-locus (Dove le fibre sono lisce) {lean="none: this library has not stated the parts on the smooth locus yet"}
Sia $S$ localmente noetheriano e $f : X \to S$ localmente di tipo finito.

1. Se $f$ è liscio, allora $f$ è piatto ed è aperto.
2. Se $f$ è piatto, allora l'insieme di tutti gli $x \in X$ tali che $X_{f(x)}$ è liscio in $x$ è aperto in $X$.
3. Sia $S$ integro e noetheriano con punto generico $\eta$, sia $f$ di tipo finito e $X_\eta$ liscio su $\kappa(\eta)$. Allora esiste un aperto non vuoto $V \subseteq S$ tale che $X_V \to V$ è liscio.
:::

::: proof
1. Questo è il teorema e il @thm:flm-open.
2. Per il teorema questo è l'insieme dei punti in cui $f$ è liscio, e quell'insieme è aperto per definizione.
3. L'anello locale di $S$ in $\eta$ è un campo. Quindi $f$ è piatto in ogni punto di $X_\eta$, e lì è liscio per il teorema. L'insieme $Z$ dei punti in cui $f$ non è liscio è chiuso e non incontra $X_\eta$. Applica la parte 2 del @cor:mph-generic-image a $Z \to S$ e ottieni $V$ con $Z \cap f^{-1}(V) = \varnothing$.
:::

La parte 3 è un esempio di propagazione, come nella @prop:mph-spreading: una proprietà della fibra generica vale su un aperto. Per una curva liscia su $\mathbb{Q}$ con equazioni a coefficienti interi questo dice che la fibra sopra $p$ è liscia per tutti tranne un numero finito di primi $p$. Il Capitolo 10 ha calcolato questi primi per le curve piane (@alg:smo-bad-primes).

::: check chk:flm-smooth
1. Sia $A = k[t]_{(t)}$ e $B = k[t, x]_{(t, x)}$. Per quali valori di $b = x$, $b = x - t$, $b = t$ il @lem:flm-slicing si applica a $M = B$?
2. Il morfismo $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ è piatto? In quali punti è liscio?
3. Dove si usa, nella dimostrazione del viceversa, che $f$ è piatto in $x$? Che cosa va storto per l'origine nella retta?
4. Sia $f$ piatto e di tipo finito su $\mathbb{A}^1_k$ e sia la fibra sopra $0$ liscia. Le fibre vicine a $0$ devono essere lisce? Prova con $\operatorname{Spec} k[t, x]/(x(tx - 1)^2)$.
:::
