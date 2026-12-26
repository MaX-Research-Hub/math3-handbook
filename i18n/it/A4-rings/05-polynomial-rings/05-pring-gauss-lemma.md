---
title: Il lemma di Gauss
source: content/A4-rings/05-polynomial-rings/05-pring-gauss-lemma.md
source_hash: "0e18c8d8"
translator: agent
reviewed_by: ""
---

All'inizio di questo capitolo abbiamo moltiplicato due polinomi primitivi, ottenendo un prodotto primitivo. Questa sezione dimostra che ciò accade sempre e ne trae la conseguenza principale: un polinomio su $R$ che si scompone su $K$ si scompone già su $R$. Come nella @sec:pring-content, $R$ è un dominio a fattorizzazione unica e $K = \operatorname{Frac} R$.

## Il lemma

::: theorem thm:pring-gauss-lemma (Lemma di Gauss)
Sia $R$ un dominio a fattorizzazione unica. Il prodotto di due polinomi primitivi in $R[x]$ è primitivo.
:::

::: proof
Siano $f$ e $g$ primitivi e supponiamo che $fg$ non lo sia. Allora un elemento primo $p$ di $R$ divide ogni coefficiente di $fg$. L'ideale $(p)$ è primo (per la @prop:ufd-prime-ideal), quindi $R/(p)$ è un dominio (per il @thm:rquo-prime-maximal). Sia $f \mapsto \bar f$ l'omomorfismo $R[x] \to (R/(p))[x]$ che riduce ogni coefficiente modulo $p$ (per la @prop:pring-universal). Allora
$$ \bar f \, \bar g = \overline{fg} = 0 . $$
L'anello $(R/(p))[x]$ è un dominio per la @prop:pring-degree, quindi $\bar f = 0$ oppure $\bar g = 0$. Ciò significa che $p$ divide tutti i coefficienti di $f$ oppure tutti i coefficienti di $g$. Questo contraddice l'ipotesi che $f$ e $g$ siano primitivi.
:::

::: lean thm:pring-gauss-lemma
:::

L'enunciato è chiamato **lemma di Gauss per i polinomi**, per distinguerlo dal lemma di Gauss sui residui quadratici in teoria dei numeri. La dimostrazione trasforma una questione di divisibilità in $R$ nel fatto che un anello di polinomi su un dominio d'integrità non ha divisori dello zero. La @fig:pring-mod-p mostra il passo per due polinomi non primitivi.

::: figure fig:pring-mod-p {fig=a4-pring-mod-p width=0.9}
Il prodotto $(4x + 6)(3x + 3) = 12x^2 + 30x + 18$, il cui contenuto è $6$, letto modulo i due primi che lo dividono. A sinistra: modulo $2$, il primo fattore diventa $0$ e il secondo diventa $x + 1$. A destra: modulo $3$, il primo fattore diventa $x$ e il secondo diventa $0$. Ogni primo che divide tutti i coefficienti del prodotto divide tutti i coefficienti di un fattore.
:::

Il lemma dà il contenuto di un prodotto.

::: proposition prop:pring-content-product (Il contenuto di un prodotto)
Per $f$ e $g$ non nulli in $R[x]$, $\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$.
:::

::: proof
Scriviamo $f = c f_1$ e $g = d g_1$ con $c = \operatorname{cont}(f)$, $d = \operatorname{cont}(g)$ e $f_1$, $g_1$ primitivi. Allora $fg = cd \, (f_1 g_1)$ e $f_1 g_1$ è primitivo per il @thm:pring-gauss-lemma. Per l'unicità nella @prop:pring-content-primitive, $cd$ è un contenuto di $fg$.
:::

::: lean prop:pring-content-product
:::

::: example ex:pring-content-product (Il contenuto di un prodotto tra interi)
Sia $f = 4x + 6$ e $g = 3x + 3$. Allora $\operatorname{cont}(f) = 2$ e $\operatorname{cont}(g) = 3$, e il prodotto $12x^2 + 30x + 18$ ha contenuto $6$. Per $f = 6x^2 + 10x + 15$ e $g = 10x + 3$, entrambi i contenuti sono $1$, e l'apertura ha trovato il prodotto $60x^3 + 118x^2 + 180x + 45$ con contenuto $1$.
:::

## Irriducibile su R e su K

Un polinomio a coefficienti interi può scomporsi su $\mathbb{Q}$ con fattori frazionari. Per esempio,
$$ 6x^2 + 5x + 1 = (x + \tfrac12)(6x + 2) . $$
Spostando il fattore $2$ dal secondo fattore al primo, entrambi i fattori hanno coefficienti interi: $6x^2 + 5x + 1 = (2x + 1)(3x + 1)$. Il lemma di Gauss dice che questa correzione funziona sempre.

::: lemma lem:pring-divides-primitive (Divisione per un polinomio primitivo)
Sia $f$ primitivo in $R[x]$ e sia $g \in R[x]$. Se $f$ divide $g$ in $K[x]$, allora $f$ divide $g$ in $R[x]$.
:::

::: proof
Se $g = 0$, allora $g = f \cdot 0$. Sia $g \neq 0$ e sia $g = fh$ con $h \in K[x]$. Scriviamo $h = c h_1$ con $c \in K$ e $h_1$ primitivo in $R[x]$ (@prop:pring-content-fraction). Allora $g = c \, (f h_1)$ e $f h_1$ è primitivo per il @thm:pring-gauss-lemma. Inoltre $g = \operatorname{cont}(g) g_1$ con $g_1$ primitivo. L'unicità nella @prop:pring-content-fraction dà $c = u \operatorname{cont}(g)$ per un elemento invertibile $u$ di $R$, quindi $c \in R$. Allora $h = c h_1$ appartiene a $R[x]$.
:::

::: lean lem:pring-divides-primitive
:::

::: proposition prop:pring-irreducible-over-fraction-field (Irriducibile su R e su K)
Sia $f$ un polinomio primitivo in $R[x]$ di grado almeno $1$.

1. Se $f = GH$ in $K[x]$ con $\deg G = m$ e $\deg H = n$, allora $f = gh$ in $R[x]$ con $\deg g = m$ e $\deg h = n$. Infatti $g = aG$ e $h = a^{-1}H$ per un opportuno $a \in K$.
2. $f$ è irriducibile in $R[x]$ esattamente quando lo è in $K[x]$.
:::

::: proof
1. Scriviamo $G = a^{-1} g$ con $a \in K$ e $g$ primitivo in $R[x]$ (@prop:pring-content-fraction). Allora $g$ divide $f$ in $K[x]$, quindi per il @lem:pring-divides-primitive si ha $f = gh$ con $h \in R[x]$. Poiché $gh = (aG)h = f = GH$, si ottiene $h = a^{-1}H$, e i gradi sono quelli giusti.

2. Gli elementi invertibili di $K[x]$ sono le costanti non nulle e gli elementi invertibili di $R[x]$ sono gli elementi invertibili di $R$ (@prop:pring-units). Sia $f$ irriducibile in $K[x]$ e sia $f = gh$ in $R[x]$. In $K[x]$ un fattore è invertibile, quindi ha grado $0$, diciamo $g = b \in R$. Allora $b$ divide tutti i coefficienti di $f$, quindi $b$ è un elemento invertibile di $R$, poiché $f$ è primitivo. Quindi $f$ è irriducibile in $R[x]$. Viceversa, sia $f$ riducibile in $K[x]$. Allora $f = GH$ con $\deg G, \deg H \geq 1$, poiché $f$ non è un elemento invertibile di $K[x]$. Il punto 1 dà $f = gh$ in $R[x]$ con $\deg g, \deg h \geq 1$. Nessun fattore è invertibile, quindi $f$ è riducibile in $R[x]$.
:::

::: lean prop:pring-irreducible-over-fraction-field
:::

La parola «primitivo» è necessaria nel punto 2. Il polinomio $2x + 2$ è irriducibile in $\mathbb{Q}[x]$, poiché ha grado $1$. In $\mathbb{Z}[x]$ è $2 \cdot (x + 1)$ e nessuno dei due fattori è invertibile.

::: example ex:pring-gauss-tests (Controlli sugli interi)
1. $x^3 - 3x + 1$ è irriducibile in $\mathbb{Q}[x]$? Una scomposizione su $\mathbb{Q}$ avrebbe un fattore di grado $1$, quindi una radice razionale. Per il punto 1 avrebbe un fattore $bx + a$ in $\mathbb{Z}[x]$, e confrontando il coefficiente direttore e il termine noto si ottiene $b = \pm 1$ e $a = \pm 1$. I valori in $\pm 1$ sono $-1$ e $3$, quindi non esiste una radice. Il polinomio è irriducibile su $\mathbb{Q}$.
2. Il polinomio $x^4 + 1$ non ha radici razionali. Su $\mathbb{Q}$ potrebbe essere prodotto di due polinomi di secondo grado. Per il punto 1 possiamo supporli monici in $\mathbb{Z}[x]$: $(x^2 + ax + b)(x^2 + cx + d)$. Allora $bd = 1$, $a + c = 0$ e $b + d + ac = 0$. Quindi $b = d = \pm 1$ e $a^2 = \pm 2$, che non ha soluzione intera. Perciò $x^4 + 1$ è irriducibile su $\mathbb{Q}$. L'@exr:pring-x4-plus-1 completa i passaggi.
:::

La ricerca nel punto 2 dell'esempio è finita perché i fattori hanno coefficienti interi. Su $\mathbb{Q}$ ci sarebbero infiniti candidati. Il Capitolo 6 costruisce criteri più rapidi sulla stessa idea.

::: check chk:pring-gauss-lemma
1. Trova il contenuto di $(6x + 4)(15x^2 + 10)$ senza svolgere il prodotto.
2. Scomponi $\tfrac14(8x^2 + 2x - 3)$ in $\mathbb{Q}[x]$ in due fattori di grado $1$, poi riscalali per ottenere una scomposizione di $8x^2 + 2x - 3$ in $\mathbb{Z}[x]$.
3. $3x + 6$ è irriducibile in $\mathbb{Z}[x]$? In $\mathbb{Q}[x]$?
:::
