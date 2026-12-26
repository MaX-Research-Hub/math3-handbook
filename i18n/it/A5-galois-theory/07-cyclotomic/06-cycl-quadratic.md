---
title: Campi quadratici ed estensioni abeliane
source: content/A5-galois-theory/07-cyclotomic/06-cycl-quadratic.md
source_hash: "a7cc34c5"
translator: agent
reviewed_by: ""
---

Per $p = 5$, $7$, $13$ e $17$ i periodi di lunghezza $(p - 1)/2$ hanno dato le radici quadrate di $5$, $-7$, $13$ e $17$. Questa sezione dimostra lo schema per ogni primo dispari e poi colloca ogni campo quadratico dentro un campo ciclotomico. Il teorema di Kronecker e Weber, enunciato alla fine, dice lo stesso per ogni estensione abeliana di $\mathbb{Q}$.

## Il sottocampo quadratico di $\mathbb{Q}(\zeta_p)$

Sia $p$ un primo dispari. Il gruppo $(\mathbb{Z}/p\mathbb{Z})^\times$ è ciclico di ordine pari $p - 1$. Ha quindi esattamente un sottogruppo di indice 2, l'insieme $S$ dei quadrati, e $\mathbb{Q}(\zeta_p)$ ha esattamente un sottocampo quadratico. Definiamo $\chi(a) = 1$ per $a \in S$ e $\chi(a) = -1$ altrimenti. Allora $\chi$ è un omomorfismo su $\{\pm 1\}$ con kernel $S$, e $\chi(-1) = (-1)^{(p-1)/2}$. L'ultimo fatto vale perché $-1 = g^{(p-1)/2}$ per un generatore $g$, e un elemento $g^k$ appartiene a $S$ esattamente quando $k$ è pari.

::: proposition prop:cycl-quadratic-subfield (Il sottocampo quadratico) {lean="none: the statement needs the square of a Gauss sum and the quadratic subfield of Q(zeta_p), which is left to a later pass"}
Sia $p$ un primo dispari, $\zeta = \zeta_p$, e $p^* = (-1)^{(p-1)/2}p$. Siano $\eta_0$ e $\eta_1$ le somme di $\zeta^a$ sui quadrati $a$ e sui non quadrati, e sia $\tau = \eta_0 - \eta_1$. Allora $\tau^2 = p^*$. Quindi il sottocampo quadratico di $\mathbb{Q}(\zeta_p)$ è $\mathbb{Q}(\sqrt{p^*})$.
:::

::: proof
Scriviamo $\tau = \sum_{a} \chi(a)\zeta^a$, la somma su $a = 1, \dots, p - 1$. Allora
$$ \tau^2 = \sum_{a, b} \chi(a)\chi(b)\zeta^{a + b} = \sum_{a, t} \chi(a^2t)\zeta^{a(1 + t)} = \sum_{t} \chi(t) \sum_{a} \zeta^{a(1 + t)} , $$
dove poniamo $b = at$ e usiamo $\chi(a^2t) = \chi(t)$. La somma interna vale $p - 1$ quando $t = -1$, e $-1$ altrimenti, poiché allora $a(1 + t)$ percorre tutte le classi non nulle. La somma di $\chi(t)$ su tutti i $t$ è 0, quindi la somma su $t \neq -1$ è $-\chi(-1)$. Perciò
$$ \tau^2 = \chi(-1)(p - 1) + \chi(-1) = \chi(-1)p = p^* . $$
Ora $\tau = 2\eta_0 + 1$, poiché $\eta_0 + \eta_1 = -1$. Per la @prop:cycl-periods-fixed, $\mathbb{Q}(\eta_0)$ è il campo fisso di $S$, il sottocampo quadratico. Questo campo coincide con $\mathbb{Q}(\tau) = \mathbb{Q}(\sqrt{p^*})$.
:::

Quindi $\eta_0 = (-1 \pm \sqrt{p^*})/2$, radice di $x^2 + x + (1 - p^*)/4$. Per $p = 13$, $p^* = 13$ e $\eta_0$ è una radice di $x^2 + x - 3$ (@fig:cycl-quadratic-period). Per $p = 7$, $p^* = -7$, e $\eta_0 = (-1 + \sqrt{-7})/2$ come nella @sec:cycl-galois. Il segno di $p^*$ è il segno di $\chi(-1)$: è $+$ quando $p \equiv 1 \pmod 4$ e $-$ quando $p \equiv 3 \pmod 4$.

::: figure fig:cycl-quadratic-period {fig=a5-cycl-quadratic-period width=0.9}
Le dodici radici $\zeta^a$, $\zeta = e^{2\pi i/13}$. I quadrati $a = 1, 3, 4, 9, 10, 12$ sono scuri e gli altri chiari. Le somme dei due insiemi sono reali, poiché $-1$ è un quadrato modulo 13, e sono i punti $(-1 \pm \sqrt{13})/2$ sull'asse reale.
:::

::: pitfall pit:cycl-sqrt-p (La radice quadrata di p può non appartenere a $\mathbb{Q}(\zeta_p)$)
$\mathbb{Q}(\zeta_7)$ contiene $\sqrt{-7}$ ma non $\sqrt 7$. Il suo unico sottocampo quadratico è $\mathbb{Q}(\sqrt{-7})$, e $\sqrt 7 \notin \mathbb{Q}(\sqrt{-7})$. Il campo $\mathbb{Q}(\sqrt 7)$ sta in $\mathbb{Q}(\zeta_{28})$, poiché $\sqrt 7 = -i\sqrt{-7}$ a meno di segno e $i = \zeta_{28}^7$.
:::

::: corollary cor:cycl-quadratic-cyclotomic (Ogni campo quadratico è ciclotomico) {lean="none: the proof is long and is left to a later pass"}
Sia $d \neq 0, 1$ un intero privo di quadrati. Allora $\mathbb{Q}(\sqrt d) \subseteq \mathbb{Q}(\zeta_{4\lvert d\rvert})$.
:::

::: proof
Scriviamo $\lvert d\rvert = 2^k p_1 \cdots p_r$ con $k \in \{0, 1\}$ e primi dispari distinti $p_j$. Allora $\sqrt d$ è, a meno di segno, un prodotto di alcuni tra $i$, $\sqrt 2$ e i $\sqrt{p_j^*}$. Qui $i = \zeta_4$, $\sqrt 2 = \zeta_8 + \zeta_8^{-1}$ è usato solo quando $k = 1$, e $\sqrt{p_j^*} \in \mathbb{Q}(\zeta_{p_j})$. Tutti questi numeri stanno in $\mathbb{Q}(\zeta_{4\lvert d\rvert})$, poiché $4$, $p_j$ e $8$ quando $k = 1$ dividono $4\lvert d\rvert$.
:::

## Estensioni abeliane

::: definition def:cycl-abelian-extension (Estensione abeliana)
Un'estensione di Galois finita $L/K$ è un'**estensione abeliana** quando il suo gruppo di Galois $\operatorname{Gal}(L/K)$ è abeliano.
:::

::: lean def:cycl-abelian-extension
:::

Ogni sottocampo $E$ di $\mathbb{Q}(\zeta_n)$ è un'estensione abeliana di $\mathbb{Q}$. Il suo gruppo è un quoziente del gruppo abeliano $(\mathbb{Z}/n\mathbb{Z})^\times$ per il punto 3 del @thm:ftgt-fundamental. I campi quadratici, $\mathbb{Q}(\cos(2\pi/7))$, e il campo $\mathbb{Q}(\xi_0)$ di grado 4 dentro $\mathbb{Q}(\zeta_{17})$ sono esempi. Il campo di spezzamento di $x^3 - 2$ non è abeliano: il suo gruppo è $S_3$ (@prop:ftgt-s3). Quindi non sta in nessun campo ciclotomico.

Il viceversa è molto più difficile. Kronecker lo enunciò nel 1853, Weber pubblicò nel 1886 una dimostrazione che aveva delle lacune, e Hilbert diede la prima dimostrazione completa nel 1896. Una dimostrazione richiede l'aritmetica dei campi di numeri, che va oltre questo volume.

::: theorem thm:cycl-kronecker-weber (Teorema di Kronecker-Weber) {lean="none: the Kronecker-Weber theorem is not in Mathlib, and its proof is beyond this volume"}
Ogni estensione abeliana finita di $\mathbb{Q}$ è contenuta in un campo ciclotomico $\mathbb{Q}(\zeta_n)$ per un opportuno $n$.
:::

Il **teorema di Kronecker-Weber** è enunciato qui senza dimostrazione. Su un campo diverso da $\mathbb{Q}$ non vale. Per la teoria del Capitolo 8, $\mathbb{Q}(i)(\sqrt[4]{2})$ è un'estensione ciclica di $\mathbb{Q}(i)$ di grado 4. Non è contenuta in alcun $\mathbb{Q}(i, \zeta_n)$, poiché $\mathbb{Q}(\sqrt[4]{2})$ non è di Galois su $\mathbb{Q}$. Descrivere le estensioni abeliane di altri campi è l'oggetto della teoria dei corpi di classe.

::: check chk:cycl-quadratic
1. Calcola $p^*$ per $p = 3, 5, 11, 13$, e il sottocampo quadratico di $\mathbb{Q}(\zeta_{11})$.
2. Trova il più piccolo $n$ tale che $\sqrt{-5} \in \mathbb{Q}(\zeta_n)$, usando il @cor:cycl-quadratic-cyclotomic e la @prop:cycl-compositum.
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ è un'estensione abeliana di $\mathbb{Q}$? Trova un $n$ tale che $\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\zeta_n)$.
:::
