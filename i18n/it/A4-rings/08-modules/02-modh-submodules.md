---
title: Sottomoduli e quozienti
source: content/A4-rings/08-modules/02-modh-submodules.md
source_hash: "c6d225d0"
translator: agent
reviewed_by: ""
---

## Sottomoduli

::: definition def:modh-submodule (Sottomodulo)
Un **sottomodulo** di un $R$-modulo $M$ è un sottogruppo $N$ di $(M, +)$ tale che $rn \in N$ per ogni $r \in R$ e $n \in N$.
:::

::: lean def:modh-submodule
:::

Un sottomodulo è un modulo con le operazioni di $M$. Come per i sottospazi e gli ideali, basta un unico criterio.

::: proposition prop:modh-submodule-test (Criterio di sottomodulo)
Un sottoinsieme $N$ di un $R$-modulo $M$ è un sottomodulo esattamente quando $N$ non è vuoto e $rn + n' \in N$ per ogni $r \in R$ e $n, n' \in N$.
:::

::: proof
Un sottomodulo soddisfa il criterio, poiché contiene $rn$ ed è chiuso rispetto alle somme. Viceversa, sia $N$ un insieme che soddisfa il criterio e sia $n \in N$. Allora $0 = (-1)n + n \in N$, per la @prop:modh-signs. Quindi $-n' = (-1)n' + 0 \in N$, $n + n' = 1n + n' \in N$ e $rn = rn + 0 \in N$ per ogni $n, n' \in N$ e $r \in R$.
:::

::: lean prop:modh-submodule-test
:::

::: example ex:modh-submodules (Sottomoduli nelle famiglie)
1. I sottomoduli di uno spazio vettoriale sono i suoi sottospazi.
2. I sottomoduli di un gruppo abeliano, come $\mathbb{Z}$-modulo, sono i suoi sottogruppi. Un sottogruppo è chiuso rispetto ai multipli, poiché $na$ è una somma di copie di $a$ o di $-a$.
3. I sottomoduli di $R$, come $R$-modulo, sono i suoi ideali.
4. I sottomoduli di $V_T$ sono i sottospazi $W$ di $V$ tali che $T(W) \subseteq W$, i sottospazi $T$-invarianti di A2. Un sottospazio chiuso rispetto a $x$ è chiuso rispetto a ogni polinomio in $x$.
:::

::: proposition prop:modh-kernel-image (Nucleo e immagine)
Sia $\varphi: M \to N$ un omomorfismo di moduli. Il suo nucleo $\ker \varphi = \{m \in M : \varphi(m) = 0\}$ è un sottomodulo di $M$, e la sua immagine $\operatorname{im} \varphi = \varphi(M)$ è un sottomodulo di $N$. L'applicazione $\varphi$ è iniettiva esattamente quando $\ker \varphi = 0$.
:::

::: proof
Se $\varphi(m) = \varphi(m') = 0$, allora $\varphi(rm + m') = r\varphi(m) + \varphi(m') = 0$. Quindi il nucleo soddisfa il criterio di sottomodulo e contiene $0$. L'immagine lo soddisfa, poiché $r\varphi(m) + \varphi(m') = \varphi(rm + m')$. L'ultima affermazione vale per ogni omomorfismo di gruppi abeliani (A3, @prop:hom-injective-kernel).
:::

::: lean prop:modh-kernel-image
:::

## Sottomoduli generati

Siano $m_1, \dots, m_k$ elementi di $M$. L'insieme delle combinazioni
$$ Rm_1 + \dots + Rm_k = \{ r_1 m_1 + \dots + r_k m_k : r_1, \dots, r_k \in R \} $$
soddisfa il criterio di sottomodulo. Contiene ogni $m_i$, e ogni sottomodulo che li contiene tutti lo contiene. È il sottomodulo *generato* da $m_1, \dots, m_k$. Il modulo $M$ è *finitamente generato* quando $M = Rm_1 + \dots + Rm_k$ per alcuni elementi. La somma $N + N'$ di due sottomoduli è l'insieme di tutti gli $n + n'$, e l'intersezione $N \cap N'$ è anch'essa un sottomodulo.

::: definition def:modh-cyclic (Modulo ciclico)
Un $R$-modulo $M$ è un **modulo ciclico** quando $M = Rm$ per un elemento $m$, detto generatore.
:::

::: lean def:modh-cyclic
:::

I $\mathbb{Z}$-moduli ciclici sono i gruppi ciclici. I sottomoduli ciclici di $R$ sono i suoi ideali principali. Per un operatore $T$, il sottomodulo ciclico di $V_T$ generato da $v$ è il sottospazio ciclico generato da $v, Tv, T^2 v, \dots$ di A2, Capitolo 7.

La @fig:modh-z-module disegna un sottomodulo di $\mathbb{Z}^2$. È il sottomodulo $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$ generato da due vettori. È un reticolo di punti, e le sue traslazioni ricoprono il piano.

::: figure fig:modh-z-module {fig=a4-modh-z-module width=0.6}
Il sottomodulo $N$ di $\mathbb{Z}^2$ generato da $(2, 0)$ e $(1, 3)$, rappresentato con punti grandi tra i punti di $\mathbb{Z}^2$. Il parallelogramma tratteggiato con lati $(2, 0)$ e $(1, 3)$ contiene $6$ punti di $\mathbb{Z}^2$, e le sue traslazioni per $N$ ricoprono il piano.
:::

## Moduli quoziente

Sia $N$ un sottomodulo di $M$. Poiché $(M, +)$ è abeliano, $N$ è un sottogruppo normale, e il gruppo quoziente $M/N$ delle classi laterali $m + N$ è un gruppo abeliano (A3, @def:hom-quotient-group). Due classi laterali sono uguali, $m + N = m' + N$, esattamente quando $m - m' \in N$.

::: definition def:modh-quotient (Modulo quoziente)
Sia $N$ un sottomodulo di un $R$-modulo $M$. Il **modulo quoziente** $M/N$ è il gruppo quoziente delle classi laterali $m + N$, con il prodotto $r(m + N) = rm + N$. L'applicazione $\pi: M \to M/N$, $\pi(m) = m + N$, è l'applicazione quoziente.
:::

::: lean def:modh-quotient
:::

Il prodotto è ben definito: se $m + N = m' + N$, allora $rm - rm' = r(m - m') \in N$, quindi $rm + N = rm' + N$. Qui usiamo che $N$ è chiuso rispetto agli scalari, e non solo rispetto alle somme. Gli assiomi di un modulo valgono in $M/N$, poiché valgono in $M$. L'applicazione quoziente $\pi$ è un omomorfismo suriettivo con nucleo $N$.

Gli spazi quoziente di A2, i gruppi quoziente dei gruppi abeliani in A3 e gli anelli quoziente $R/I$ come $R$-moduli sono tutti casi di questa definizione.

::: example ex:modh-quotient (Un quoziente del reticolo del piano)
Sia $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$ in $\mathbb{Z}^2$, come nella @fig:modh-z-module. Definiamo $\varphi: \mathbb{Z}^2 \to \mathbb{Z}/6$ ponendo $\varphi(a, b) = 3a - b$ modulo $6$. È un omomorfismo. È suriettivo, poiché $\varphi(0, -1) = 1$. Il suo nucleo è $N$. Per prima cosa, $\varphi(2, 0) = 6 = 0$ e $\varphi(1, 3) = 0$, quindi $N \subseteq \ker \varphi$. In secondo luogo, sia $3a - b = 6t$. Allora $b = 3(a - 2t)$, e
$$ (a, b) = t(2, 0) + (a - 2t)(1, 3) \in N . $$
Quindi $\mathbb{Z}^2 / N$ ha sei elementi. Le classi di $(0, 0), (0, 1), \dots, (0, 5)$ sono distinte, poiché $\varphi$ le manda in $0, -1, \dots, -5$. Quindi il quoziente è ciclico, generato dalla classe di $(0, 1)$, e il teorema seguente dà $\mathbb{Z}^2/N \cong \mathbb{Z}/6$. La @fig:modh-quotient mostra le sei classi.
:::

::: figure fig:modh-quotient {fig=a4-modh-quotient width=0.6}
Le sei classi di $\mathbb{Z}^2$ modulo $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$. Ogni punto di $\mathbb{Z}^2$ porta il numero $j$ della sua classe, la classe di $(0, j)$. I punti con $j = 0$ formano $N$.
:::

## I teoremi di isomorfismo

I teoremi di isomorfismo per i gruppi (A3, Capitolo 3), per gli spazi vettoriali (A2, Capitolo 2) e per gli anelli (Capitolo 2) hanno un'unica forma per i moduli.

::: theorem thm:modh-isomorphism-theorems (Teoremi di isomorfismo per i moduli)
Sia $M$ un $R$-modulo.

1. (Primo.) Sia $\varphi: M \to N$ un omomorfismo. Allora $\bar\varphi(m + \ker\varphi) = \varphi(m)$ è un isomorfismo ben definito $M / \ker \varphi \to \operatorname{im} \varphi$.
2. (Secondo.) Siano $A$ e $B$ sottomoduli di $M$. Allora $A \cap B$ è un sottomodulo di $A$, e $(A + B)/B \cong A/(A \cap B)$.
3. (Terzo.) Siano $N \subseteq L$ sottomoduli di $M$. Allora $L/N$ è un sottomodulo di $M/N$, e $(M/N)/(L/N) \cong M/L$.
4. (Corrispondenza.) Sia $N$ un sottomodulo di $M$ e $\pi: M \to M/N$ l'applicazione quoziente. Allora $L \mapsto L/N = \pi(L)$ è una biiezione dai sottomoduli $L$ di $M$ che contengono $N$ ai sottomoduli di $M/N$, con inversa $L' \mapsto \pi^{-1}(L')$. La biiezione conserva le inclusioni.
:::

::: proof
1. Il primo teorema di isomorfismo per i gruppi (A3, @thm:hom-first-isomorphism) afferma che $\bar\varphi$ è un isomorfismo di gruppi ben definito su $\operatorname{im}\varphi$. È $R$-lineare: $\bar\varphi(r(m + \ker\varphi)) = \bar\varphi(rm + \ker\varphi) = \varphi(rm) = r\varphi(m)$.
2. L'applicazione $\psi: A \to (A + B)/B$, $\psi(a) = a + B$, è un omomorfismo. È suriettiva, poiché $(a + b) + B = a + B$. Il suo nucleo è $A \cap B$. Applichiamo il punto 1 a $\psi$.
3. L'applicazione $\psi: M/N \to M/L$, $\psi(m + N) = m + L$, è ben definita, poiché $N \subseteq L$. È un omomorfismo suriettivo, e il suo nucleo è l'insieme delle classi laterali $m + N$ con $m \in L$, cioè $L/N$. Applichiamo il punto 1 a $\psi$.
4. Il teorema di corrispondenza per i gruppi (A3, @thm:hom-correspondence) dà la biiezione tra i sottogruppi, e conserva le inclusioni. Se $L$ è un sottomodulo, allora $\pi(L)$ è un sottomodulo, poiché è un'immagine. Se $L'$ è un sottomodulo di $M/N$, allora $\pi^{-1}(L')$ è un sottomodulo: $\pi(rm + m') = r\pi(m) + \pi(m') \in L'$ per $m, m' \in \pi^{-1}(L')$. Quindi la biiezione associa sottomoduli a sottomoduli.
:::

::: lean thm:modh-isomorphism-theorems
:::

Per $R = \mathbb{Z}$ il teorema è il caso abeliano di A3. Per un campo è il teorema di A2. Per un ideale $I$ di $R$ e l'anello $R/I$, il punto 1 dà la parte additiva e $R$-lineare del primo teorema di isomorfismo per gli anelli, e il prodotto si eredita come nel @thm:rquo-first-isomorphism.

::: example ex:modh-correspondence (Sottomoduli di un gruppo ciclico)
I sottomoduli di $\mathbb{Z}/12$ corrispondono ai sottogruppi $d\mathbb{Z}$ di $\mathbb{Z}$ che contengono $12\mathbb{Z}$, cioè ai divisori positivi $d$ di $12$. Sono sei: i sottomoduli $d\mathbb{Z}/12\mathbb{Z}$ per $d = 1, 2, 3, 4, 6, 12$. Per il terzo teorema, $(\mathbb{Z}/12)/(d\mathbb{Z}/12\mathbb{Z}) \cong \mathbb{Z}/d$.
:::

::: check chk:modh-submodules
1. L'insieme $\{(a, b) \in \mathbb{Z}^2 : a + b \text{ è pari}\}$ è un sottomodulo di $\mathbb{Z}^2$? E l'insieme $\{(a, b) : ab = 0\}$?
2. Sia $T(a, b) = (a, 2b)$ su $\mathbb{R}^2$. Trova tutti i sottomoduli di $V_T$.
3. Nell'@ex:modh-quotient, a quale classe $(0, j)$ appartiene $(5, 7)$?
:::
