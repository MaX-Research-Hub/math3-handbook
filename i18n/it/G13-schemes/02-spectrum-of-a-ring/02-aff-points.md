---
title: I punti e la topologia
source: content/G13-schemes/02-spectrum-of-a-ring/02-aff-points.md
source_hash: "ddbbfd96"
translator: agent
reviewed_by: ""
---

## I punti e i loro campi

Ricorda da A7 che i punti di $\operatorname{Spec} A$ sono gli ideali primi di $A$ (@def:prsp-spectrum). Quando parliamo di un punto spesso scriviamo $x$ per esso e $\mathfrak{p}_x$ per l'ideale primo. I chiusi sono gli insiemi $V(I)$ dei primi che contengono un ideale $I$, e gli insiemi
$$ D(f) = \{ x \in \operatorname{Spec} A : f \notin \mathfrak{p}_x \} , \qquad f \in A , $$
formano una base della topologia, con $D(f) \cap D(g) = D(fg)$. Ciascun $D(f)$ è quasicompatto (@exr:prsp-basic-open). L'anello zero non ha ideali primi, quindi il suo spettro è vuoto.

Il primo $\mathfrak{p}_x$ ha un campo residuo (@def:lclz-residue-field). In questo libro appartiene al punto.

::: definition def:aff-residue-field (Campo residuo e valore)
Sia $x$ un punto di $\operatorname{Spec} A$ con ideale primo $\mathfrak{p} = \mathfrak{p}_x$. Il **campo residuo di un punto** $x$ è il campo
$$ \kappa(x) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} , $$
che è il campo delle frazioni di $A/\mathfrak{p}$. Il *valore* $f(x) \in \kappa(x)$ di un elemento $f \in A$ in $x$ è l'immagine di $f$ con $A \to A/\mathfrak{p} \to \kappa(x)$.
:::

::: lean def:aff-residue-field
:::

Il nucleo di $A \to \kappa(x)$ è $\mathfrak{p}_x$. Quindi $f(x) = 0$ esattamente quando $f \in \mathfrak{p}_x$. Come in A7, $V(I)$ è l'insieme degli zeri comuni degli elementi di $I$, e $D(f)$ è l'insieme dove $f$ non è zero. Una frazione $a/s \in A_{\mathfrak{p}}$ ha anch'essa un valore in $x$, il quoziente $a(x)/s(x)$, poiché $s(x) \ne 0$. Se $\mathfrak{p}$ è un ideale massimale, allora $A/\mathfrak{p}$ è già un campo, ed è $\kappa(x)$. Gli ideali massimali sono i punti chiusi, poiché la chiusura di $x$ è $V(\mathfrak{p}_x)$ (@ex:prsp-closure-point).

::: example ex:aff-z12 (Lo spettro di $\mathbb{Z}/12$)
Gli ideali primi di $\mathbb{Z}/12$ sono $(2)$ e $(3)$. Entrambi sono massimali, con campi residui $\mathbb{F}_2$ e $\mathbb{F}_3$. Quindi $\operatorname{Spec}\mathbb{Z}/12$ ha due punti chiusi. Il valore della classe di $n$ nel primo punto è $n$ modulo $2$, e nel secondo punto è $n$ modulo $3$. Ci sono sei coppie di valori ma dodici elementi. L'elemento $6$ ha valore $0$ in entrambi i punti, e $6 \ne 0$ in $\mathbb{Z}/12$. Questo è possibile perché $6^2 = 36 = 0$. Per il @thm:prsp-nilradical un elemento di un anello ha valore $0$ in tutti i punti esattamente quando è nilpotente.
:::

## La retta affine su un campo

Sia $k$ un campo. L'anello $k[x]$ è un dominio a ideali principali. Quindi i suoi ideali primi sono $(0)$ e gli ideali $(f)$ con $f$ polinomio monico irriducibile. Quelli di secondo tipo sono i punti chiusi, e il campo residuo è $k[x]/(f)$, un'estensione di $k$ di grado $\deg f$. Il punto $\eta$ con il primo $(0)$ è il [[generic-point|punto generico]]. La sua chiusura è tutta la retta, e il suo campo residuo è $k(x)$. Il valore di un polinomio in $\eta$ è il polinomio stesso, come elemento di $k(x)$.

Se $k$ è algebricamente chiuso, i polinomi monici irriducibili sono gli $x - a$ con $a \in k$. Quindi i punti chiusi sono gli elementi di $k$, tutti i campi residui dei punti chiusi sono $k$, e il valore di $f$ in $(x - a)$ è $f(a)$. A parte il punto $\eta$, questa è la retta affine di G7.

Su $\mathbb{R}$ ci sono due tipi di punti chiusi. Gli ideali $(x - a)$ con $a \in \mathbb{R}$ hanno campo residuo $\mathbb{R}$. Gli ideali $(x^2 + bx + c)$ con $b^2 < 4c$ hanno campo residuo $\mathbb{R}[x]/(x^2 + bx + c) \cong \mathbb{C}$. Un polinomio di questo tipo ha due radici $z$ e $\bar z$ in $\mathbb{C} \setminus \mathbb{R}$. Quindi i punti chiusi di $\operatorname{Spec}\mathbb{R}[x]$ sono le orbite della coniugazione complessa su $\mathbb{C}$ (@exr:prsp-real-line), e possiamo disegnarli come un semipiano chiuso. Questa è la metà destra della @fig:aff-line.

::: figure fig:aff-line {fig=g13-aff-line width=0.95}
A sinistra: i punti chiusi di $\operatorname{Spec}\mathbb{C}[x]$ sono i numeri complessi. A destra: i punti chiusi di $\operatorname{Spec}\mathbb{R}[x]$ sono i numeri reali, sul bordo, e le coppie di numeri coniugati, all'interno del semipiano. I punti $1 + i$ e $1 - i$ a sinistra stanno sopra l'unico punto $(x^2 - 2x + 2)$ a destra. Il punto vuoto è il punto generico.
:::

Le figure nascondono due cose. Il punto generico non ha un posto in esse. Sta in ogni aperto non vuoto. Inoltre, la topologia non è quella del foglio. Un chiuso diverso dall'intero spazio è un insieme finito di punti chiusi. Quindi i punti chiusi del disco unitario sono densi in $\operatorname{Spec}\mathbb{C}[x]$, e due aperti non vuoti non sono mai disgiunti.

## La retta affine sugli interi

Lo spazio $\operatorname{Spec}\mathbb{Z}[x]$ è la **retta affine sugli interi**. Per l'@exr:prsp-dim-zx ha quattro tipi di punti. Nella tabella $p$ è un numero primo, $f \in \mathbb{Z}[x]$ è un polinomio irriducibile primitivo di grado positivo, e $g \in \mathbb{Z}[x]$ è monico con una riduzione irriducibile $\bar g$ modulo $p$.

| ideale primo | campo residuo | la chiusura del punto |
| --- | --- | --- |
| $(0)$ | $\mathbb{Q}(x)$ | l'intero spazio |
| $(p)$ | $\mathbb{F}_p(x)$ | la fibra sopra $p$, una copia di $\operatorname{Spec}\mathbb{F}_p[x]$ |
| $(f)$ | $\mathbb{Q}[x]/(f)$ | la curva $V(f)$ |
| $(p, g)$ | $\mathbb{F}_p[x]/(\bar g)$ | il punto |

L'inclusione $\mathbb{Z} \to \mathbb{Z}[x]$ dà un'applicazione $\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$, e manda un primo $P$ in $P \cap \mathbb{Z}$. Sopra il punto $(p)$ stanno i primi che contengono $p$. Sono i punti della retta affine su $\mathbb{F}_p$. Sopra il punto $(0)$ stanno i primi $(0)$ e $(f)$, e questi sono i punti della retta affine su $\mathbb{Q}$. Quindi la retta affine su $\mathbb{Z}$ è la famiglia delle rette affini su tutti i campi primi. Un polinomio $F \in \mathbb{Z}[x]$ è una funzione su questa famiglia, e se $F$ è primitivo di grado positivo, i suoi zeri formano una curva che incontra tutte le fibre tranne un numero finito. La @fig:aff-zx mostra la curva $x^2 + 1 = 0$ e la funzione $2x - 1$.

::: figure fig:aff-zx {fig=g13-aff-zx width=0.95}
Lo spazio $\operatorname{Spec}\mathbb{Z}[x]$ con le sue fibre sopra $2$, $3$, $5$ e $7$. Un programma ha trovato i punti. Il punto $(p, x - r)$ ha altezza $r/p$ nella sua fibra. Punti rotondi sulla curva: i punti di $V(x^2 + 1)$. Sopra $2$ c'è un punto, che conta due volte. Sopra $3$ e $7$ c'è un punto con campo residuo di grado $2$, disegnato vuoto. Sopra $5$ ci sono due punti. Quadrati: gli zeri di $2x - 1$. Non ce n'è nessuno sopra $2$. Tra le fibre la curva è solo un disegno. Le intersezioni sopra $3$ e $7$ non sono punti singolari.
:::

::: example ex:aff-gauss-points (I punti di $x^2 + 1 = 0$ sopra $2$, $3$ e $5$)
I punti $(p, g)$ di $V(x^2 + 1)$ sopra $p$ sono dati dai fattori irriducibili $\bar g$ di $x^2 + 1$ in $\mathbb{F}_p[x]$.

1. $p = 2$: qui $x^2 + 1 = (x + 1)^2$. L'unico punto è $(2, x + 1)$, con campo residuo $\mathbb{F}_2$.
2. $p = 3$: i quadrati in $\mathbb{F}_3$ sono $0$ e $1$, quindi $-1 = 2$ non è un quadrato, e $x^2 + 1$ è irriducibile. L'unico punto è $(3, x^2 + 1)$. Il suo campo residuo ha $9$ elementi.
3. $p = 5$: $2^2 = 4 = -1$, quindi $x^2 + 1 = (x - 2)(x - 3)$. I due punti sono $(5, x - 2)$ e $(5, x - 3)$, con campo residuo $\mathbb{F}_5$.

La curva ha un punto in più, il primo $(x^2 + 1)$ stesso. Sta sopra $(0)$ e ha campo residuo $\mathbb{Q}(i)$. Tutti questi punti insieme formano il chiuso $V(x^2 + 1)$, una copia di $\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) = \operatorname{Spec}\mathbb{Z}[i]$ per la @prop:prsp-functorial. La @sec:aff-fibres li conta per ogni $p$.
:::

::: example ex:aff-half (La funzione $2x - 1$)
Cerchiamo i punti chiusi dove $F = 2x - 1$ ha valore $0$. In un punto $(p, x - r)$ il valore è $2r - 1 \in \mathbb{F}_p$. Per $p$ dispari è $0$ per esattamente una classe $r$, l'inverso di $2$, e questa è $r = (p + 1)/2$. Quindi gli zeri sono $(3, x - 2)$, $(5, x - 3)$, $(7, x - 4)$ e così via, uno per ogni primo dispari. In $\mathbb{F}_p[x]$ il polinomio $2x - 1$ ha grado $1$. Quindi nessun punto $(p, g)$ con $\deg g \ge 2$ è uno zero.

Per $p = 2$ il polinomio è $-1 = 1$. Quindi sulla fibra sopra $2$ la funzione ha valore $1$ in ogni punto, e lì non ha zeri. La curva è il grafico del numero $1/2$, che ha un polo in $2$.
:::

::: pitfall pit:aff-fibre-dot (Una curva può avere più punti in una fibra di quanti ne mostra un disegno)
Il punto di $V(x^2 + 1)$ sopra $3$ non ha coordinata in $\mathbb{F}_3$, quindi un disegno con le altezze $0$, $1$, $2$ non ha posto per esso. Se cerchi solo radici in $\mathbb{F}_p$, ti perdi tutti i punti di grado almeno $2$. I punti della fibra sono i fattori irriducibili, non le radici.
:::

::: check chk:aff-points
1. Trova i punti di $\operatorname{Spec}\mathbb{Q}[x]$ dove $x^4 - 4$ è zero, con i loro campi residui.
2. In quali punti di $\operatorname{Spec}\mathbb{Z}/12$ la classe di $10$ è zero? Quali elementi di $\mathbb{Z}/12$ hanno gli stessi valori di $10$ in tutti i punti?
3. Sia $k$ algebricamente chiuso. Qual è il valore di $x^2 + 1$ nel punto generico di $\operatorname{Spec} k[x]$? È zero per qualche $k$?
4. Trova i punti di $V(3x - 1) \subseteq \operatorname{Spec}\mathbb{Z}[x]$ sopra $2$, $3$ e $5$.
:::
