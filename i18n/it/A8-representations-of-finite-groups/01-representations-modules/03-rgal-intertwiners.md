---
title: Applicazioni equivarianti
source: content/A8-representations-of-finite-groups/01-representations-modules/03-rgal-intertwiners.md
source_hash: "9f60d392"
translator: agent
reviewed_by: ""
---

Per confrontare due rappresentazioni, abbiamo bisogno delle applicazioni lineari che rispettano l'azione del gruppo.

::: definition def:rgal-intertwining (Applicazione equivariante)
Siano $(V, \rho)$ e $(W, \sigma)$ due rappresentazioni di $G$ su $k$. Un'**applicazione equivariante** è un'applicazione lineare $f: V \to W$ tale che $f\rho(g) = \sigma(g)f$ per ogni $g \in G$. Formano un sottospazio $\operatorname{Hom}_G(V, W)$ di $\operatorname{Hom}(V, W)$. Se un'applicazione equivariante è biiettiva, allora $V$ e $W$ sono **rappresentazioni equivalenti**, e scriviamo $V \cong W$.
:::

::: lean def:rgal-intertwining
:::

In basi, due rappresentazioni matriciali $\rho$ e $\sigma$ di grado $n$ sono equivalenti quando esiste una matrice invertibile $P$ tale che $\sigma(g) = P\rho(g)P^{-1}$ per ogni $g$. Quindi le due forme matriciali del triangolo nella @sec:rgal-opening sono equivalenti. Due rappresentazioni di grado $1$ sono equivalenti solo se sono uguali, poiché le matrici $1 \times 1$ commutano. Per esempio, le rappresentazioni $g \mapsto \omega$ e $g \mapsto \omega^2$ di $C_3$, con $\omega = e^{2\pi i/3}$, non sono equivalenti.

::: definition def:rgal-subrepresentation (Sottorappresentazione)
Una **sottorappresentazione** di $(V, \rho)$ è un sottospazio $U$ tale che $\rho(g)U \subseteq U$ per ogni $g \in G$.
:::

::: lean def:rgal-subrepresentation
:::

Le applicazioni $\rho(g)$ si restringono a $U$ e danno una rappresentazione di $G$ su $U$. In $k^n$ con l'azione di permutazione di $S_n$, la retta generata da $(1, \dots, 1)$ e il sottospazio $V_0$ della @sec:rgal-examples sono sottorappresentazioni.

::: proposition prop:rgal-kernel-image (Nucleo e immagine)
Sia $f: V \to W$ un'applicazione equivariante. Allora $\ker f$ è una sottorappresentazione di $V$ e $\operatorname{im} f$ è una sottorappresentazione di $W$. Se $f$ è biiettiva, allora $f^{-1}$ è un'applicazione equivariante.
:::

::: proof
Se $f(v) = 0$, allora $f(\rho(g)v) = \sigma(g)f(v) = 0$, quindi $\rho(g)v \in \ker f$. Se $w = f(v)$, allora $\sigma(g)w = f(\rho(g)v)$ appartiene a $\operatorname{im} f$. Se $f$ è biiettiva, allora $f^{-1}\sigma(g) = f^{-1}\sigma(g)ff^{-1} = f^{-1}f\rho(g)f^{-1} = \rho(g)f^{-1}$.
:::

::: lean prop:rgal-kernel-image
:::

## Rappresentazioni irriducibili

::: definition def:rgal-irreducible (Rappresentazione irriducibile)
Una rappresentazione $V$ è una **rappresentazione irriducibile** se $V \ne 0$ e le sue uniche sottorappresentazioni sono $0$ e $V$.
:::

::: lean def:rgal-irreducible
:::

Ogni rappresentazione di grado $1$ è irriducibile. La rappresentazione di permutazione $k^n$ per $n \ge 2$ non lo è, poiché contiene la retta generata da $(1, \dots, 1)$. Il piano del triangolo è il primo caso che richiede una dimostrazione.

::: proposition prop:rgal-s3-irreducible (Il triangolo è irriducibile) {lean="none: the statement is a computation with the representation of S3 on the plane of the triangle, which is left to a later pass"}
La rappresentazione di $S_3$ sul piano del triangolo è irriducibile, su $\mathbb{R}$ e su $\mathbb{C}$.
:::

::: proof
Una sottorappresentazione diversa da $0$ e dal piano è una retta $L$ con $\rho(g)L \subseteq L$ per ogni $g$, quindi è generata da un autovettore di ogni $\rho(g)$. La matrice $s_1 = \operatorname{diag}(-1, 1)$ ha i due autovalori $-1$ e $1$, quindi le sue uniche rette invarianti sono quelle di $e_1$ ed $e_2$, su $\mathbb{R}$ e su $\mathbb{C}$. Ma $re_1 = (-\tfrac{1}{2}, \tfrac{\sqrt{3}}{2})$ non è un multiplo di $e_1$, e $re_2 = (-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$ non è un multiplo di $e_2$. Quindi nessuna retta è invariante per tutto $S_3$.
:::

::: pitfall (Attenzione)
L'irriducibilità dipende dal campo. La rotazione $r$ di $90^\circ$ dà una rappresentazione di $C_4 = \langle r \rangle$ su $\mathbb{R}^2$. È irriducibile su $\mathbb{R}$, poiché una rotazione di $90^\circ$ non ha autovettori reali. Su $\mathbb{C}$ la stessa matrice ha gli autovettori $(1, -i)$ e $(1, i)$, con autovalori $i$ e $-i$, e $\mathbb{C}^2$ è la somma di due rette.
:::

## Rappresentazioni fedeli

Il nucleo di $\rho: G \to \mathrm{GL}(V)$ è un sottogruppo normale di $G$, formato dagli elementi che agiscono come identità. Una **rappresentazione fedele** è una rappresentazione con $\ker \rho = \{1\}$, per cui $G$ è un gruppo di matrici. Il piano del triangolo è fedele, la rappresentazione regolare è fedele e la rappresentazione segno di $S_n$ non è fedele per $n \ge 3$. La rappresentazione $g^j \mapsto \zeta^{mj}$ di $C_6$ ha nucleo $\{g^j : 6 \mid mj\}$. È fedele esattamente quando $\zeta^{m}$ ha ordine $6$, cioè per $m = 1$ e $m = 5$ (@fig:rgal-cyclic).

::: check chk:rgal-intertwiners
1. Dimostra che $f(x) = x_1 + \dots + x_n$ è un'applicazione equivariante dalla rappresentazione di permutazione $k^n$ di $S_n$ alla rappresentazione banale, e trova il suo nucleo.
2. Trova il nucleo della rappresentazione $g^j \mapsto \zeta^{2j}$ di $C_6$.
3. La rappresentazione di $D_4$ sul piano del quadrato è irriducibile su $\mathbb{R}$?
:::
