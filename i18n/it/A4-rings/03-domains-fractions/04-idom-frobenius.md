---
title: L'applicazione di Frobenius
source: content/A4-rings/03-domains-fractions/04-idom-frobenius.md
source_hash: "287506cc"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}$, $(a + b)^2 = a^2 + 2ab + b^2$, e il termine centrale è un fastidio. In un anello di caratteristica $2$ esso è $0$, quindi $(a + b)^2 = a^2 + b^2$. Lo stesso accade per ogni primo $p$: in caratteristica $p$, la potenza $p$-esima rispetta le somme. Questa sezione studia l'applicazione $x \mapsto x^p$ e ricava il piccolo teorema di Fermat come corollario.

## I coefficienti binomiali modulo p

Il teorema del binomio di F1 (@thm:binomial-theorem) vale in ogni anello commutativo $R$, con la stessa dimostrazione per induzione:
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} , $$
dove l'intero $\binom{n}{k}$, il [[binomial-coefficient|coefficiente binomiale]], sta per il multiplo $\binom{n}{k} \cdot 1$ di $1$. La dimostrazione usa $ab = ba$ per raccogliere i termini. In $M_2(\mathbb{R})$ la formula è falsa per $n = 2$.

::: lemma lem:idom-binomial-mod-p (I coefficienti centrali)
Sia $p$ un primo e $0 < k < p$. Allora $p$ divide $\binom{p}{k}$.
:::

::: proof
Si ha $p! = \binom{p}{k} \, k! \, (p - k)!$. Il primo $p$ divide il membro di sinistra. Non divide né $k!$ né $(p - k)!$, che sono prodotti di numeri minori di $p$, per il lemma di Euclide (@thm:euclid-lemma). Quindi, ancora per il lemma di Euclide, $p$ divide $\binom{p}{k}$.
:::

::: lean lem:idom-binomial-mod-p
:::

Per $p = 5$ i coefficienti sono $1, 5, 10, 10, 5, 1$, e i quattro centrali sono multipli di $5$. Per $n = 4$, che non è primo, sono $1, 4, 6, 4, 1$, e $6$ non è multiplo di $4$.

## L'applicazione di Frobenius

Sia $R$ un anello commutativo di caratteristica prima $p$. Allora $\binom{p}{k} \cdot a = 0$ per $0 < k < p$, quindi tutti i termini centrali del teorema del binomio si annullano:
$$ (a + b)^p = a^p + b^p . $$ {#eq:idom-freshman}
Inoltre $(ab)^p = a^p b^p$, poiché $R$ è commutativo, e $1^p = 1$.

::: definition def:idom-frobenius (Applicazione di Frobenius)
Sia $R$ un anello commutativo di caratteristica prima $p$. L'**applicazione di Frobenius** di $R$ è l'applicazione $\operatorname{Fr} : R \to R$ definita da $\operatorname{Fr}(x) = x^p$.
:::

::: lean def:idom-frobenius
:::

::: proposition prop:idom-frobenius-hom (L'applicazione di Frobenius è un omomorfismo)
Sia $R$ un anello commutativo di caratteristica prima $p$.

1. $\operatorname{Fr}$ è un omomorfismo di anelli da $R$ a $R$.
2. Se $R$ è un dominio, allora $\operatorname{Fr}$ è iniettiva.
3. Se $R$ è un campo finito, allora $\operatorname{Fr}$ è un isomorfismo da $R$ a $R$, un [[automorphism|automorfismo]] di $R$.
:::

::: proof
1. Ciò segue dall'@eq:idom-freshman insieme a $(ab)^p = a^p b^p$ e $1^p = 1$.
2. Il nucleo di $\operatorname{Fr}$ è l'insieme degli $x$ con $x^p = 0$. In un dominio, $x^p = 0$ implica $x = 0$, per induzione sull'esponente. Un omomorfismo con nucleo $0$ è iniettivo.
3. Un campo è un dominio, quindi $\operatorname{Fr}$ è iniettiva per il punto 2. Un'applicazione iniettiva da un insieme finito in sé stesso è suriettiva.
:::

::: lean prop:idom-frobenius-hom
:::

Per induzione, $(a + b)^{p^k} = a^{p^k} + b^{p^k}$ per ogni $k \geq 1$: l'applicazione $x \mapsto x^{p^k}$ è la potenza $\operatorname{Fr}^k$ di $\operatorname{Fr}$. Inoltre $(a - b)^p = a^p - b^p$, poiché $\operatorname{Fr}$ rispetta le differenze. In caratteristica $0$ non esiste una regola simile: in $\mathbb{Z}$, $(1 + 1)^2 = 4 \neq 2$.

## Il piccolo teorema di Fermat

Su $\mathbb{F}_p$ l'applicazione di Frobenius è l'identità. Questo è il piccolo teorema di Fermat.

::: corollary cor:idom-fermat (Piccolo teorema di Fermat)
Sia $p$ un primo. Allora $a^p = a$ per ogni $a$ in $\mathbb{F}_p$. Quindi $a^p \equiv a \pmod p$ per ogni intero $a$.
:::

::: proof
L'applicazione di Frobenius di $\mathbb{F}_p$ è un omomorfismo, quindi fissa $1$ e rispetta le somme. Perciò per $m \geq 0$, $\operatorname{Fr}(m \cdot 1) = \operatorname{Fr}(1 + \dots + 1) = \operatorname{Fr}(1) + \dots + \operatorname{Fr}(1) = m \cdot 1$. Ogni elemento di $\mathbb{F}_p$ è un multiplo $m \cdot 1$ di questo tipo.
:::

::: lean cor:idom-fermat
:::

Scritta come induzione su $a$, la dimostrazione dice $(a + 1)^p = a^p + 1 = a + 1$. F1 ha dimostrato lo stesso teorema nella forma $a^{p-1} \equiv 1$ per $p \nmid a$ (@thm:fermat-little), tramite una permutazione delle classi non nulle. Le due forme sono equivalenti: moltiplicando per $a$, oppure semplificando $a$ nel dominio $\mathbb{F}_p$. Quindi [[fermat-little-theorem|il piccolo teorema di Fermat]] è un fatto sull'applicazione di Frobenius, e l'@exr:idom-gauss-fermat dà la versione di Gauss della dimostrazione qui sopra.

In un campo $F$ di caratteristica $p$, gli elementi fissati da $\operatorname{Fr}$ sono le radici di $x^p - x$. I $p$ elementi del campo primo $\mathbb{F}_p$ sono radici per il @cor:idom-fermat. Per la @prop:idom-roots non esistono altre radici. Quindi gli elementi di $F$ fissati dall'applicazione di Frobenius formano esattamente il campo primo.

::: example ex:idom-frobenius-f9 (L'applicazione di Frobenius di $\mathbb{F}_9$)
Sia $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ come nell'@ex:rquo-f9, con $\alpha^2 = -1$. Allora $\alpha^3 = \alpha^2 \alpha = -\alpha$, e per $a$, $b$ in $\mathbb{F}_3$,
$$ \operatorname{Fr}(a + b\alpha) = a^3 + b^3 \alpha^3 = a - b\alpha , $$
per l'@eq:idom-freshman e il @cor:idom-fermat. Quindi $\operatorname{Fr}$ fissa $0$, $1$ e $2$, e scambia $\alpha$ con $2\alpha$, $1 + \alpha$ con $1 + 2\alpha$, e $2 + \alpha$ con $2 + 2\alpha$ (@fig:idom-frobenius). È una permutazione, come afferma la @prop:idom-frobenius-hom, e $\operatorname{Fr}^2$ è l'identità. Per $\beta = 1 + \alpha$, $\beta^3 = 1 - \alpha = 1 + 2\alpha$. Infatti $\beta^3 = \beta \cdot \beta^2 = (1 + \alpha) \cdot 2\alpha = 2\alpha + 2\alpha^2 = 1 + 2\alpha$.
:::

::: figure fig:idom-frobenius {fig=a4-idom-frobenius width=0.6}
I nove elementi $a + b\alpha$ di $\mathbb{F}_9$, con $a$ per la colonna e $b$ per la riga. L'applicazione di Frobenius $x \mapsto x^3$ fissa la riga inferiore evidenziate, che è il campo primo $\mathbb{F}_3$. Scambia le due righe superiori, come mostrano le frecce doppie.
:::

L'applicazione di Frobenius è analoga al coniugio complesso. Qui sono entrambe automorfismi di ordine $2$: $\mathbb{F}_9$ si ottiene da $\mathbb{F}_3$ come $\mathbb{C}$ si ottiene da $\mathbb{R}$, tramite una radice quadrata di $-1$. Entrambe fissano il campo più piccolo e cambiano il segno della radice.

::: pitfall pit:idom-frobenius-not-onto (L'applicazione di Frobenius può non essere suriettiva)
Per un dominio infinito di caratteristica $p$, l'applicazione di Frobenius può lasciare fuori degli elementi. In $\mathbb{F}_p[x]$, il @cor:idom-fermat dà
$$ \operatorname{Fr}(a_0 + a_1 x + \dots + a_n x^n) = a_0 + a_1 x^p + \dots + a_n x^{np} . $$
Quindi l'immagine di $\operatorname{Fr}$ è l'insieme dei polinomi in $x^p$, e $x$ non vi appartiene. L'@exr:idom-frobenius-onto mostra che lo stesso accade nel campo $\mathbb{F}_p(x)$ della @sec:idom-fractions.
:::

::: check chk:idom-frobenius
1. Sviluppa $(a + b)^3$ in un anello commutativo di caratteristica $3$, e $(a + b)^4$ in uno di caratteristica $2$.
2. Calcola $3^{13}$ modulo $13$ e $2^{100}$ modulo $7$ senza calcolatrice.
3. In $\mathbb{F}_9$ dell'@ex:idom-frobenius-f9, trova $\operatorname{Fr}(2 + \alpha)$ e $(1 + \alpha)^9$.
4. In $\mathbb{Z}/6$, l'applicazione $x \mapsto x^2$ è un omomorfismo di anelli? E $x \mapsto x^3$?
:::
