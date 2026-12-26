---
title: Radici dell'unità in un campo
source: content/A5-galois-theory/07-cyclotomic/01-cycl-roots.md
source_hash: "e39fed32"
translator: agent
reviewed_by: ""
---

In S23 abbiamo disegnato le radici $n$-esime dell'unità in $\mathbb{C}$ come vertici di un poligono regolare di $n$ lati. Questa sezione le esamina in un campo qualsiasi. Il loro numero dipende dalla caratteristica, e il gruppo che formano è sempre ciclico.

## Il gruppo delle radici dell'unità

Sia $F$ un campo e $n \geq 1$. Una [[root-of-unity|radice $n$-esima dell'unità]] in $F$ è un elemento $a$ tale che $a^n = 1$. Il prodotto e l'inverso di due elementi di questo tipo sono ancora radici $n$-esime dell'unità, quindi formano un sottogruppo di $F^\times$.

::: proposition prop:cycl-roots-cyclic (Le radici dell'unità formano un gruppo ciclico)
Sia $F$ un campo e $n \geq 1$. Le radici $n$-esime dell'unità in $F$ formano un gruppo ciclico, il cui ordine divide $n$.

1. Se la caratteristica di $F$ non divide $n$ e $x^n - 1$ si spezza su $F$, allora il gruppo ha esattamente $n$ elementi.
2. Se $F$ ha caratteristica $p$ e $n = p^k m$ con $p \nmid m$, allora le radici $n$-esime dell'unità coincidono con le radici $m$-esime dell'unità.
:::

::: proof
Le radici di $x^n - 1$ in $F$ sono al più $n$, quindi formano un sottogruppo finito di $F^\times$, che è ciclico per la @prop:fab-field-cyclic. Sia $m$ il suo ordine e $g$ un generatore. Allora $g$ ha ordine $m$ e $g^n = 1$, da cui $m \mid n$.

1. La derivata di $x^n - 1$ è $nx^{n-1}$, e $n \neq 0$ in $F$. La sua unica radice possibile è 0, che non è radice di $x^n - 1$. Per il @thm:sepn-multiple-root, $x^n - 1$ non ha radici multiple. Poiché si spezza su $F$, ha $n$ radici distinte in $F$.
2. Per l'applicazione di Frobenius, $x^n - 1 = (x^m - 1)^{p^k}$ in $F[x]$. Dunque $a^n = 1$ esattamente quando $a^m = 1$.
:::

::: lean prop:cycl-roots-cyclic
:::

In $\mathbb{C}$ il gruppo è generato da $\zeta_n = e^{2\pi i/n}$ e i suoi elementi sono le potenze $\zeta_n^k$ con $0 \leq k < n$. In $\mathbb{F}_{13}$ le radici dodicesime dell'unità sono tutti e dodici gli elementi non nulli, e 2 le genera. Le radici quarte dell'unità in $\mathbb{F}_{13}$ sono $1, 5, 12, 8$, le potenze di 5. In $\mathbb{R}$ solo $1$ e $-1$ sono radici dell'unità, poiché $x^n - 1$ non si spezza su $\mathbb{R}$ per $n \geq 3$.

## Radici primitive dell'unità

Una radice $n$-esima dell'unità $\zeta$ è una [[primitive-root-of-unity|radice primitiva $n$-esima dell'unità]] quando il suo ordine in $F^\times$ è esattamente $n$. Allora $1, \zeta, \dots, \zeta^{n-1}$ sono distinti e costituiscono tutte le radici $n$-esime dell'unità in $F$.

Supponiamo che la caratteristica non divida $n$ e che $x^n - 1$ si spezza su $F$. Il gruppo delle radici $n$-esime è ciclico di ordine $n$. Per il @cor:cos-generators ha $\varphi(n)$ generatori, quindi $F$ ha esattamente $\varphi(n)$ radici primitive $n$-esime dell'unità. Se $\zeta$ è una di esse, le altre sono le $\zeta^a$ con $\gcd(a, n) = 1$.

::: pitfall pit:cycl-char-p (Niente radici primitive $p$-esime in caratteristica $p$)
In caratteristica $p$ il polinomio $x^p - 1$ è uguale a $(x - 1)^p$, quindi 1 è la sua unica radice. Un campo di caratteristica $p$ non ha radici primitive $p$-esime dell'unità. Il conteggio $\varphi(n)$ richiede $p \nmid n$.
:::

Ogni radice $n$-esima dell'unità $a$ ha un ordine $d$, e $d$ divide $n$. Allora $a$ è una radice primitiva $d$-esima dell'unità. Le radici $n$-esime dell'unità si suddividono quindi in classi, una per ogni divisore $d$ di $n$. In $\mathbb{C}$ con $n = 12$ le classi hanno $\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6), \varphi(12) = 1, 1, 2, 2, 2, 4$ elementi. La loro somma è 12, come afferma la @prop:cos-phi-sum.

## Campi ciclotomici

::: definition def:cycl-cyclotomic-field (Campo ciclotomico)
Sia $n \geq 1$ e $\zeta_n = e^{2\pi i/n}$. Il **campo ciclotomico** di livello $n$ è $\mathbb{Q}(\zeta_n) \subset \mathbb{C}$.
:::

::: lean def:cycl-cyclotomic-field
:::

Il nome significa «divisione del cerchio», poiché le radici $\zeta_n^k$ dividono la circonferenza goniometrica in $n$ archi uguali. Ogni radice di $x^n - 1$ è una potenza di $\zeta_n$, quindi $\mathbb{Q}(\zeta_n)$ è il campo di spezzamento di $x^n - 1$ su $\mathbb{Q}$. Il polinomio $x^n - 1$ è separabile, quindi $\mathbb{Q}(\zeta_n)$ è un'estensione di Galois di $\mathbb{Q}$ per il @thm:ftgt-galois-equiv. Qualunque radice primitiva $n$-esima dell'unità $\zeta$ genera lo stesso campo, poiché $\zeta_n$ è una potenza di $\zeta$.

::: example ex:cycl-small-fields (I primi campi ciclotomici)
1. $\mathbb{Q}(\zeta_1) = \mathbb{Q}(\zeta_2) = \mathbb{Q}$, poiché $\zeta_1 = 1$ e $\zeta_2 = -1$.
2. $\zeta_3 = (-1 + \sqrt{-3})/2$, quindi $\mathbb{Q}(\zeta_3) = \mathbb{Q}(\sqrt{-3})$.
3. $\zeta_4 = i$, quindi $\mathbb{Q}(\zeta_4) = \mathbb{Q}(i)$.
4. $\zeta_6 = -\zeta_3^2$ e $\zeta_3 = \zeta_6^2$, quindi $\mathbb{Q}(\zeta_6) = \mathbb{Q}(\zeta_3)$. In generale $-\zeta_n$ è una radice primitiva $2n$-esima dell'unità per $n$ dispari, quindi $\mathbb{Q}(\zeta_{2n}) = \mathbb{Q}(\zeta_n)$.
5. $\zeta_8 = (1 + i)/\sqrt 2$. Quindi $\zeta_8 + \zeta_8^{-1} = \sqrt 2$ e $\zeta_8^2 = i$, e $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$.
:::

I gradi nell'esempio sono 1, 2, 2, 2 e 4, e in ogni caso il grado è $\varphi(n)$. La @sec:cycl-irreducible dimostra che $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ per ogni $n$.

::: check chk:cycl-roots
1. Elenca le radici primitive ottave dell'unità in $\mathbb{C}$ e le radici primitive quarte dell'unità in $\mathbb{F}_{13}$.
2. Quante radici $n$-esime dell'unità contiene $\mathbb{F}_{17}$ per $n = 8$, $n = 12$ e $n = 17$?
3. Dimostra che $\mathbb{Q}(\zeta_{10}) = \mathbb{Q}(\zeta_5)$.
:::
