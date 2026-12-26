---
title: Il Teorema 90 di Hilbert
source: content/A5-galois-theory/08-radicals/04-kumm-hilbert90.md
source_hash: "5f49a133"
translator: agent
reviewed_by: ""
---

Nella @sec:kumm-cyclic la risolvente $\beta$ soddisfa $\sigma(\beta) = \zeta^{-1}\beta$, quindi $\zeta = \beta/\sigma(\beta)$. Il Teorema 90 di Hilbert stabilisce quando un elemento può essere scritto come $\gamma/\sigma(\gamma)$: esattamente quando la sua norma è 1. Vale in ogni caratteristica. In caratteristica 0 fornisce una seconda dimostrazione del @thm:kumm-cyclic e una formula per le terne pitagoriche. In caratteristica $p$ fornisce le estensioni cicliche di grado $p$, che il metodo di Kummer non riesce a dare.

## La norma come prodotto di coniugati

Il Capitolo 1 ha definito la norma $N_{L/K}(\beta)$ come il determinante della moltiplicazione per $\beta$ (@def:fext-norm-trace). Per un'estensione di Galois la norma è il prodotto dei coniugati.

::: proposition prop:kumm-norm-product (La norma e la traccia tramite i coniugati)
Sia $L/K$ un'estensione di Galois con gruppo $G$, e sia $\beta \in L$. Allora
$$ N_{L/K}(\beta) = \prod_{\tau \in G} \tau(\beta), \qquad \operatorname{Tr}_{L/K}(\beta) = \sum_{\tau \in G} \tau(\beta) . $$
:::

::: proof
Sia $E = K(\beta)$, sia $m$ il polinomio minimo di $\beta$ su $K$, di grado $e$, e sia $s = [L : E]$. Poiché $L/K$ è normale e separabile, $m$ ha $e$ radici distinte $\beta_1, \dots, \beta_e$ in $L$. Poiché $m = (x - \beta_1)\cdots(x - \beta_e)$, il punto 4 della @prop:fext-norm-multiplicative dà $N_{E/K}(\beta) = \beta_1 \cdots \beta_e$ e $\operatorname{Tr}_{E/K}(\beta) = \beta_1 + \dots + \beta_e$.

Siano $\gamma_1, \dots, \gamma_s$ una base di $L$ su $E$ e $\epsilon_1, \dots, \epsilon_e$ una base di $E$ su $K$. I prodotti $\epsilon_i\gamma_j$ formano una base di $L$ su $K$, e $\beta\epsilon_i\gamma_j = (\beta\epsilon_i)\gamma_j$. Quindi in questa base la matrice della moltiplicazione per $\beta$ su $L$ è a blocchi diagonali, con $s$ copie della matrice della moltiplicazione per $\beta$ su $E$. Dunque $N_{L/K}(\beta) = N_{E/K}(\beta)^s$ e $\operatorname{Tr}_{L/K}(\beta) = s\operatorname{Tr}_{E/K}(\beta)$.

D'altra parte, ogni $\tau(\beta)$ è una radice $\beta_j$ di $m$. Per il @thm:ftgt-galois-equiv, $L$ è un campo di spezzamento di un polinomio separabile $f$. Poiché $m$ si spezza in $L$, $L$ è anche un campo di spezzamento del prodotto dei fattori irriducibili distinti di $fm$. Quindi per la @prop:ftgt-transitive le radici di $m$ formano un'orbita di $G$. Per ogni $j$, i $\tau$ tali che $\tau(\beta) = \beta_j$ formano allora una classe laterale di $\operatorname{Gal}(L/E)$, che ha $s$ elementi per la @prop:ftgt-galois-over-intermediate. Quindi ogni $\beta_j$ compare $s$ volte tra i $\tau(\beta)$, e il prodotto e la somma su $G$ sono $(\beta_1 \cdots \beta_e)^s$ e $s(\beta_1 + \dots + \beta_e)$.
:::

::: lean prop:kumm-norm-product
:::

In particolare $N_{L/K}(\sigma(\gamma)) = N_{L/K}(\gamma)$ per $\sigma \in G$, poiché l'applicazione $\tau \mapsto \tau\sigma$ permuta $G$. Quindi ogni quoziente $\gamma/\sigma(\gamma)$ ha norma 1.

## Il teorema

::: theorem thm:kumm-hilbert90 (Il Teorema 90 di Hilbert)
Sia $L/K$ un'estensione di Galois, di qualsiasi caratteristica, il cui gruppo è ciclico di ordine $n$ e generato da $\sigma$. Sia $\beta \in L$.

1. $N_{L/K}(\beta) = 1$ esattamente quando $\beta = \gamma/\sigma(\gamma)$ per un certo $\gamma \in L^\times$.
2. $\operatorname{Tr}_{L/K}(\beta) = 0$ esattamente quando $\beta = \gamma - \sigma(\gamma)$ per un certo $\gamma \in L$.
:::

::: proof
1. Un verso è stato dimostrato sopra. Supponiamo che $N_{L/K}(\beta) = 1$. Poniamo $c_0 = 1$ e $c_k = \beta\sigma(\beta)\cdots\sigma^{k-1}(\beta)$ per $1 \leq k \leq n$. Allora $c_n = N_{L/K}(\beta) = 1$ per la @prop:kumm-norm-product, e $\beta\sigma(c_k) = c_{k+1}$. Per il teorema di Dedekind (@thm:ftgt-dedekind) l'applicazione
$$ \theta \mapsto c_0\theta + c_1\sigma(\theta) + \dots + c_{n-1}\sigma^{n-1}(\theta) $$
non è identicamente nulla su $L^\times$, poiché $c_0 = 1$. Sia $\gamma \neq 0$ uno dei suoi valori. Allora
$$ \beta\sigma(\gamma) = \sum_{k=0}^{n-1} \beta\sigma(c_k)\sigma^{k+1}(\theta) = \sum_{k=0}^{n-1} c_{k+1}\sigma^{k+1}(\theta) = \gamma , $$
poiché l'ultimo termine è $c_n\sigma^n(\theta) = \theta = c_0\theta$. Quindi $\beta = \gamma/\sigma(\gamma)$.
2. Se $\beta = \gamma - \sigma(\gamma)$, allora $\operatorname{Tr}_{L/K}(\beta) = 0$ per la @prop:kumm-norm-product. Supponiamo ora che $\operatorname{Tr}_{L/K}(\beta) = 0$. Per il teorema di Dedekind esiste $\theta$ tale che $t = \operatorname{Tr}_{L/K}(\theta) \neq 0$. Poniamo $S_0 = 0$ e $S_k = \beta + \sigma(\beta) + \dots + \sigma^{k-1}(\beta)$, in modo che $S_n = 0$ e $\sigma(S_k) = S_{k+1} - \beta$. Sia $D = \sum_{k=0}^{n-1} S_k\sigma^k(\theta)$. Allora
$$ \sigma(D) = \sum_{k=0}^{n-1} (S_{k+1} - \beta)\sigma^{k+1}(\theta) = D - \beta t , $$
perché $S_0 = S_n = 0$ e che $\sum_{k=1}^{n} \sigma^k(\theta) = t$. Quindi $\gamma = D/t$ soddisfa $\gamma - \sigma(\gamma) = \beta$.
:::

::: lean thm:kumm-hilbert90
:::

Hilbert dimostrò il punto 1 come Satz 90 del suo rapporto sui campi numerici [@hilbert1897], e il numero rimase. Il punto 2 è la forma additiva del **Teorema 90 di Hilbert**. In caratteristica 0 il punto 2 è più semplice, poiché $\operatorname{Tr}(1) = n \neq 0$ e basta prendere $\theta = 1$.

Il teorema dà di nuovo il @thm:kumm-cyclic. Se $\zeta \in K$ è una radice primitiva $n$-esima dell'unità, allora $N_{L/K}(\zeta) = \zeta^n = 1$, poiché ogni $\tau$ fissa $\zeta$. Quindi $\zeta = \gamma/\sigma(\gamma)$ per un certo $\gamma$, e allora $\sigma(\gamma) = \zeta^{-1}\gamma$. Questo $\gamma$ svolge il ruolo della risolvente $\beta$ nella dimostrazione del @thm:kumm-cyclic.

## Punti razionali sulla circonferenza

In $\mathbb{Q}(i)/\mathbb{Q}$ il gruppo è generato dal coniugio complesso $\sigma$, e $N(x + yi) = (x + yi)(x - yi) = x^2 + y^2$. Quindi gli elementi di norma 1 sono i punti razionali $(x, y)$ della circonferenza goniometrica, e il Teorema 90 di Hilbert li trova tutti (@fig:kumm-hilbert90).

::: proposition prop:kumm-pythagorean (Punti razionali della circonferenza)
Ogni punto $(x, y)$ con $x, y \in \mathbb{Q}$ e $x^2 + y^2 = 1$ ha la forma
$$ x = \frac{m^2 - n^2}{m^2 + n^2}, \qquad y = \frac{2mn}{m^2 + n^2} $$
per interi coprimi $m, n$. Quindi ogni terna di interi positivi con $a^2 + b^2 = c^2$ è proporzionale a $(m^2 - n^2, 2mn, m^2 + n^2)$ per opportuni $m, n$.
:::

::: proof
L'elemento $\beta = x + yi$ ha norma 1, quindi $\beta = \gamma/\sigma(\gamma)$ per il @thm:kumm-hilbert90. Moltiplicando $\gamma$ per un numero razionale non nullo non cambia $\gamma/\sigma(\gamma)$. Quindi possiamo prendere $\gamma = m + ni$ con $m, n$ interi coprimi. Allora
$$ \beta = \frac{m + ni}{m - ni} = \frac{(m + ni)^2}{m^2 + n^2} = \frac{m^2 - n^2 + 2mni}{m^2 + n^2} . $$
Per la terna, applichiamo il risultato al punto $(a/c, b/c)$.
:::

::: lean prop:kumm-pythagorean
:::

Per $(m, n) = (2, 1)$ il punto è $(3/5, 4/5)$, la terna $(3, 4, 5)$. Per $(3, 2)$ si ottiene $(5, 12, 13)$. Il punto $(-1, 0)$ deriva da $(m, n) = (0, 1)$.

::: figure fig:kumm-hilbert90 {fig=a5-kumm-hilbert90 width=0.75}
I punti razionali $\gamma/\bar\gamma$ della circonferenza goniometrica per gli interi gaussiani $\gamma = m + ni$ con $1 \leq n < m \leq 6$ e $\gcd(m, n) = 1$. Ciascun punto è il quadrato di $\gamma/\lvert\gamma\rvert$, quindi il suo angolo è il doppio dell'angolo di $\gamma$. I punti $(3/5, 4/5)$ e $(5/13, 12/13)$ sono etichettati.
:::

## Estensioni di Artin-Schreier

In caratteristica $p$ il metodo di Kummer non funziona per il grado $p$. Non esiste una radice primitiva $p$-esima dell'unità, poiché $x^p - 1 = (x - 1)^p$. Per esempio $\mathbb{F}_4$ è un'estensione ciclica di grado 2 su $\mathbb{F}_2$, ma non è $\mathbb{F}_2(\sqrt a)$, poiché $0$ e $1$ sono quadrati di sé stessi. Al suo posto entra in gioco la forma additiva del teorema.

::: proposition prop:kumm-artin-schreier (Estensioni di Artin-Schreier) {lean="none: Mathlib has no Artin-Schreier theory"}
Sia $K$ un campo di caratteristica $p > 0$.

1. Se $L/K$ è di Galois e ciclica di grado $p$, allora $L = K(\beta)$ con $\beta^p - \beta \in K$.
2. Sia $a \in K$. Allora $x^p - x - a$ ha tutte le sue radici in $K$ oppure è irriducibile su $K$. Nel secondo caso il suo campo di spezzamento $K(\beta)$ è di Galois e ciclico di grado $p$ su $K$, con generatore $\beta \mapsto \beta + 1$.
:::

::: proof
1. Sia $\sigma$ un generatore del gruppo. L'elemento $-1$ ha traccia $-p = 0$, quindi per il @thm:kumm-hilbert90 esiste $\beta$ tale che $\beta - \sigma(\beta) = -1$, cioè $\sigma(\beta) = \beta + 1$. Allora $\sigma(\beta^p - \beta) = (\beta + 1)^p - \beta - 1 = \beta^p - \beta$, per l'applicazione di Frobenius. Quindi $\beta^p - \beta \in K$. Gli elementi $\sigma^j(\beta) = \beta + j$ per $0 \leq j < p$ sono distinti, quindi solo l'identità fissa $\beta$, e $L = K(\beta)$ per il teorema fondamentale.
2. Se $\beta$ è una radice, lo è anche $\beta + j$ per ogni $j \in \mathbb{F}_p$, poiché $(\beta + j)^p - (\beta + j) = \beta^p - \beta$. Sono $p$ radici distinte, quindi sono tutte. Sia $g$ un fattore monico di grado $d$ con $0 < d < p$. Le sue radici sono alcune $\beta + j$, quindi il coefficiente di $x^{d-1}$ è $-(d\beta + c)$ per un certo $c \in \mathbb{F}_p$. Poiché $d$ è invertibile in $K$, $\beta \in K$, e allora tutte le radici appartengono a $K$. Se non esiste un tale fattore, $x^p - x - a$ è irriducibile, e $K(\beta)$ contiene tutte le $p$ radici. Quindi $K(\beta)$ è un campo di spezzamento di un polinomio separabile, di Galois di grado $p$. Per il @thm:splf-extension esiste un automorfismo con $\beta \mapsto \beta + 1$, e questo ha ordine $p$.
:::

Un'estensione $K(\beta)/K$ con $\beta^p - \beta \in K$ e $\beta \notin K$ è un'**estensione di Artin-Schreier**. Su $\mathbb{F}_2$, prendiamo $a = 1$: il polinomio $x^2 + x + 1$ non ha radici in $\mathbb{F}_2$, quindi è irriducibile, e il suo campo di spezzamento è $\mathbb{F}_4$. Il generatore $\beta \mapsto \beta + 1$ è l'automorfismo di Frobenius, poiché $\beta^2 = \beta + 1$.

::: check chk:kumm-hilbert90
1. Calcola $N(3 + 2\sqrt 2)$ per $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$, e trova $\gamma$ tale che $3 + 2\sqrt 2 = \gamma/\sigma(\gamma)$.
2. Quale coppia $(m, n)$ dà la terna $(7, 24, 25)$?
3. Il polinomio $x^3 - x - 1$ è irriducibile su $\mathbb{F}_3$? Che cosa dice la @prop:kumm-artin-schreier a questo proposito?
:::
