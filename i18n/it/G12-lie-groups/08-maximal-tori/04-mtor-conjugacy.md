---
title: Il teorema di coniugio
source: content/G12-lie-groups/08-maximal-tori/04-mtor-conjugacy.md
source_hash: "1b0d809e"
translator: agent
reviewed_by: ""
---

D'ora in poi $G$ è un gruppo di Lie compatto e connesso, e $T$ è un toro massimale di $G$ con gruppo di Weyl $W$.

::: theorem thm:mtor-conjugacy (I tori massimali sono coniugati) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie compatto e connesso e sia $T$ un toro massimale di $G$.

1. Ogni elemento di $G$ è coniugato a un elemento di $T$.
2. Se $T'$ è un altro toro massimale di $G$, allora $T' = gTg^{-1}$ per qualche $g \in G$.
:::

Per $U(n)$ la parte 1 è il teorema spettrale: ogni matrice unitaria ha una base ortonormale di autovettori. Per $SO(m)$ è la @prop:mtor-angles. Nel caso generale abbiamo bisogno di una dimostrazione senza autovettori. Consideriamo tutti i coniugati insieme, con l'applicazione
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} . $$ {#eq:mtor-q}
Tutti e due gli spazi hanno dimensione $\dim G$. Mostriamo che $q$ ha grado $|W|$. Un'applicazione il cui grado non è $0$ è suriettiva.

::: proof
Se $T = G$, allora la parte 1 vale e un toro massimale $T'$ è contenuto in $T$, quindi $T' = T$. Questo copre anche il gruppo banale. Quindi supponi $T \ne G$.

*L'applicazione.* Per $s \in T$ si ha $(gs)t(gs)^{-1} = gtg^{-1}$, quindi $q$ è ben definita. L'applicazione $G \times T \to G$, $(g, t) \mapsto gtg^{-1}$, è liscia, e $G \to G/T$ è una submersione (il @thm:gsub-quotient), quindi $q$ è liscia. Gli spazi $G/T \times T$ e $G$ sono compatti e connessi.

*La derivata.* Prendi un prodotto scalare su $\mathfrak{g}$ invariante per $\operatorname{Ad}(G)$ (il @thm:lhaa-averaging). Sia $\mathfrak{m}$ il complementare ortogonale di $\mathfrak{t}$. Poiché $\operatorname{Ad}(T)$ lascia invariante $\mathfrak{t}$, lascia invariante anche $\mathfrak{m}$. Per $g$ fissato l'applicazione $X \mapsto \frac{d}{ds}\big|_{s=0} g\exp(sX)T$ è un isomorfismo da $\mathfrak{m}$ allo spazio tangente di $G/T$ in $gT$. Sia $X \in \mathfrak{m}$ e $H \in \mathfrak{t}$, e consideriamo la curva $(g\exp(sX)T, t\exp(sH))$. La sua immagine con $q$, moltiplicata a sinistra per $(gtg^{-1})^{-1}$, è
$$ g\big( t^{-1}\exp(sX)t \cdot \exp(sH) \cdot \exp(-sX) \big)g^{-1} . $$
La derivata in $s = 0$ è
$$ \operatorname{Ad}(g)\big( (\operatorname{Ad}(t^{-1}) - 1)X + H \big) . $$ {#eq:mtor-dq}
Quindi in queste identificazioni $dq$ è un'applicazione lineare di $\mathfrak{m} \oplus \mathfrak{t} = \mathfrak{g}$ in sé. L'applicazione $\operatorname{Ad}(g)$ è ortogonale, e $\det\operatorname{Ad}(g)$ è continua sul gruppo connesso $G$, quindi vale $1$. Il resto lascia invariante $\mathfrak{m}$ ed è l'identità su $\mathfrak{t}$. Quindi
$$ \det dq_{(gT, t)} = \det\big( (\operatorname{Ad}(t^{-1}) - 1)|_{\mathfrak{m}} \big) . $$ {#eq:mtor-jacobian}
Non dipende da $g$.

*Gli orientamenti.* Scegli orientamenti di $\mathfrak{m}$ e di $\mathfrak{t}$, e dai a $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$ l'orientamento della somma. Le traslazioni a sinistra le trasportano su $T$ e su $G$. Su $G/T$ usiamo l'isomorfismo di $\mathfrak{m}$ con lo spazio tangente in $gT$. Dipende da $g$. Se sostituiamo $g$ con $gs$ con $s \in T$, allora
$$ gs\exp(uX)T = g\exp(u\operatorname{Ad}(s)X)T , $$
quindi l'isomorfismo cambia per il fattore $\operatorname{Ad}(s)|_{\mathfrak{m}}$. Il suo determinante è $1$ oppure $-1$ ed è continuo in $s$. Poiché $T$ è connesso, vale $1$. Quindi l'orientamento dello spazio tangente in $gT$ è ben definito e varia in modo continuo perché $G \to G/T$ ha sezioni locali lisce. Con questi orientamenti il segno di $dq$ è il segno dell'@eq:mtor-jacobian.

*Il segno in un generatore.* Sia $t$ un generatore topologico di $T$ (il @thm:mtor-kronecker). L'applicazione $\operatorname{Ad}(t^{-1})|_{\mathfrak{m}}$ è ortogonale, quindi i suoi autovalori hanno valore assoluto $1$. Supponi che abbia autovalore $1$, con $X \in \mathfrak{m}$. Allora $\operatorname{Ad}(t^k)X = X$ per ogni $k$, quindi $\operatorname{Ad}(s)X = X$ per ogni $s \in T$, e $[H, X] = 0$ per ogni $H \in \mathfrak{t}$. Poiché $\mathfrak{t}$ è abeliana massimale (@prop:mtor-maximal), $X \in \mathfrak{t} \cap \mathfrak{m} = 0$. Supponi che abbia autovalore $-1$. Allora $\operatorname{Ad}(t^{-2})$ ha autovalore $1$ su $\mathfrak{m}$. Ma anche $t^2$ è un generatore topologico, quindi questo non è possibile. Quindi tutti gli autovalori non sono reali e vengono a coppie $\mu, \bar\mu$. Quindi $\dim G/T$ è pari, e
$$ \det dq_{(gT, t)} = \prod (\mu - 1)(\bar\mu - 1) = \prod |\mu - 1|^2 > 0 , $$ {#eq:mtor-positive}
dove il prodotto è esteso alle coppie.

*Le controimmagini di un generatore.* Sia $q(gT, s) = t$ con $s \in T$. Allora $g^{-1}tg = s \in T$, quindi tutte le potenze di $t$ stanno in $gTg^{-1}$. Questo gruppo è chiuso, quindi $T \subseteq gTg^{-1}$. Poiché $T$ è massimale, i due sono uguali e $g \in N(T)$. Quindi le controimmagini di $t$ sono i punti $(nT, n^{-1}tn)$ con $nT \in W$, e ce ne sono $|W|$. In ognuno di questi punti la seconda componente è di nuovo un generatore topologico di $T$, quindi il segno di $dq$ è $+1$ per l'@eq:mtor-positive. Quindi $t$ è un valore regolare di $q$ e la @prop:drc-degree-count dà
$$ \deg q = |W| \ge 1 . $$ {#eq:mtor-degree}
Un'applicazione non suriettiva ha grado $0$. Quindi $q$ è suriettiva e questa è la parte 1.

*Parte 2.* Sia $t'$ un generatore topologico di $T'$. Per la parte 1 $t' = gtg^{-1}$ con $t \in T$. Quindi $t' \in gTg^{-1}$, e quindi $T' \subseteq gTg^{-1}$. Poiché $T'$ è massimale, $T' = gTg^{-1}$.
:::

Il [[degree-of-smooth-map|grado]] è definito con la coomologia di grado massimo di una varietà compatta, connessa e orientata. G4 enuncia il teorema che serve (@thm:drc-top-cohomology), e per un passo della dimostrazione rimanda a un libro. Il resto della dimostrazione è completo qui.

::: example ex:mtor-degree-two (L'applicazione $S^2 \times S^1 \to S^3$)
Sia $G = SU(2)$ il gruppo dei quaternioni unitari, e sia $T$ la circonferenza dei $\cos\theta + \sin\theta\,\mathbf{i}$. L'applicazione $gT \mapsto g\mathbf{i}g^{-1}$ identifica $G/T$ con la sfera $S^2$ dei quaternioni puri unitari (il @thm:gsub-quotient, la @prop:gsub-orbit). Allora
$$ q(u, \theta) = \cos\theta + \sin\theta \; u . $$ {#eq:mtor-su2-map}
Ogni $x \in S^3$ con $x \ne \pm1$ ha le due controimmagini $(u, \theta)$ e $(-u, -\theta)$. Tutte e due contano con segno $+1$, quindi il grado è $2 = |W|$. Le controimmagini dei punti $1$ e $-1$ sono sfere intere. La @fig:mtor-degree mostra le due controimmagini di un punto.
:::

::: figure fig:mtor-degree {fig=g12-mtor-degree width=1.0}
L'applicazione $q \colon S^2 \times S^1 \to S^3$. A sinistra: un punto $u$ di $S^2$ e il suo opposto. Al centro: gli angoli $\theta$ e $-\theta$ sulla circonferenza. A destra: la parte di $S^3$ nello spazio generato da $1$, $\mathbf{i}$ e $\mathbf{j}$. La coppia $(u, \theta)$ e la coppia $(-u, -\theta)$ hanno la stessa immagine $x$. La curva è l'immagine di $\{u\} \times S^1$, che è il toro massimale per $x$.
:::

## Prime conseguenze

::: corollary cor:mtor-exp-onto (L'applicazione esponenziale è suriettiva) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $G$ un gruppo di Lie compatto e connesso. Allora $\exp \colon \mathfrak{g} \to G$ è suriettiva.
:::

::: proof
Sia $x = gtg^{-1}$ con $t \in T$. Per il @thm:gexp-abelian $t = \exp H$ con $H \in \mathfrak{t}$. Quindi $x = \exp(\operatorname{Ad}(g)H)$.
:::

::: corollary cor:mtor-center (Il centro) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso. Il [[center-of-group|centro]] $Z(G)$ è l'intersezione di tutti i tori massimali di $G$.
:::

::: proof (Dimostrazione)
Sia $z \in Z(G)$ e sia $T$ un toro massimale. Per il @thm:mtor-conjugacy si ha $z = gtg^{-1}$ con $t \in T$. Poiché $z$ è centrale, $t = g^{-1}zg = z$. Quindi $z \in T$. Viceversa, sia $x$ elemento di tutti i tori massimali e sia $y \in G$. Allora $y$ sta in un toro massimale. Questo gruppo è abeliano e contiene $x$, quindi $xy = yx$.
:::

Per la parte 2 del teorema tutti i tori massimali di $G$ hanno la stessa dimensione.

::: definition def:mtor-rank (Rango)
Sia $G$ un gruppo di Lie compatto e connesso. Il **rango di un gruppo di Lie compatto** $G$ è la dimensione dei suoi tori massimali.
:::

::: lean def:mtor-rank
:::

Per l'@ex:mtor-classical-tori i gruppi $U(n)$, $SO(2n)$, $SO(2n + 1)$ e $Sp(n)$ hanno rango $n$, e $SU(n)$ ha rango $n - 1$. Un prodotto $T_1 \times T_2$ di tori massimali è un toro massimale di $G_1 \times G_2$, quindi i ranghi si sommano.

::: pitfall pit:mtor-hypotheses (Sono necessarie tutte e due le ipotesi)
*Connesso.* Il gruppo $O(2)$ è compatto, e il suo toro massimale è $SO(2)$. Una riflessione non appartiene a nessun toro. *Compatto.* Un toro in $SL(2, \mathbb{R})$ è un gruppo compatto. Le potenze di $\operatorname{diag}(2, \frac12)$ non sono limitate, quindi questo elemento non appartiene a nessun toro.
:::

::: check chk:mtor-conjugacy
1. Trova il rango di $SU(3) \times SO(4)$.
2. Sia $T \subset SO(3)$ il gruppo delle rotazioni attorno all'asse $z$. Quante controimmagini ha la rotazione di $180^\circ$ attorno all'asse $z$ con $q$, e quanto vale il determinante nell'@eq:mtor-jacobian in quel punto?
3. Usa il @cor:mtor-center per dimostrare che il centro di $U(2)$ è formato dalle matrici scalari.
:::
