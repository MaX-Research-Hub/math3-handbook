---
title: Funzionali lineari
source: content/A2-advanced-linear-algebra/03-duality/01-dual-functionals.md
source_hash: "84a8c697"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare nel campo degli scalari è l'applicazione lineare più semplice di tutte. Essa associa a ogni vettore un numero. Questa sezione definisce queste applicazioni, raccoglie gli esempi principali e mostra come vederle nel piano.

## Funzionali e spazio duale

Sia $V$ uno spazio vettoriale su un campo $F$. Il campo $F$ è uno spazio vettoriale su sé stesso, di dimensione 1.

::: definition def:dual-functional (Funzionale lineare)
Un **funzionale lineare** su $V$ è un'applicazione lineare $\varphi \colon V \to F$.
:::

::: lean def:dual-functional
:::

::: definition def:dual-space (Spazio duale)
Lo **spazio duale** di $V$ è lo spazio $V^{*} = \operatorname{Hom}(V, F)$ dei funzionali lineari su $V$.
:::

::: lean def:dual-space
:::

Per la @def:fld-hom-space, $V^{*}$ è uno spazio vettoriale: $(\varphi + \psi)(v) = \varphi(v) + \psi(v)$ e $(c\varphi)(v) = c\,\varphi(v)$. Il suo elemento nullo è il funzionale che manda ogni vettore in 0. Un funzionale è detto anche covettore o forma lineare.

::: example ex:dual-rows (I funzionali su $F^n$ sono righe)
Su $F^n$, fissa gli scalari $a_1, \dots, a_n$ e poni
$$ \varphi(x) = a_1 x_1 + a_2 x_2 + \dots + a_n x_n . $$ {#eq:dual-row}
Questa applicazione è lineare, quindi è un funzionale. Ogni funzionale su $F^n$ ha questa forma. Sia $e_1, \dots, e_n$ la [[standard-basis|base canonica]] e poniamo $a_j = \varphi(e_j)$. Allora $\varphi(x) = \varphi(\sum_j x_j e_j) = \sum_j a_j x_j$. Quindi un funzionale su $F^n$ è una riga $(a_1, \dots, a_n)$, e $\varphi(x)$ è il prodotto della riga per la colonna $x$. In particolare, le funzioni coordinate $x \mapsto x_j$ sono funzionali.
:::

L'identificazione dei funzionali con le righe dà un secondo punto di vista su un sistema lineare. L'equazione $a_1 x_1 + \dots + a_n x_n = b$ dice $\varphi(x) = b$ per un funzionale $\varphi$. Un sistema di $m$ equazioni è $m$ funzionali con valori prefissati.

::: example ex:dual-evaluation (Valutazione in un punto)
Sia $V = F[x]$ lo spazio dei polinomi, e fissa $t$ in $F$. L'applicazione $\operatorname{ev}_t(p) = p(t)$ è un funzionale, poiché $(p + q)(t) = p(t) + q(t)$ e $(cp)(t) = c\,p(t)$. Anche l'applicazione $p \mapsto p'(t)$ che legge la derivata in $t$ è un funzionale.
:::

::: example ex:dual-integral (L'integrale)
Sia $V = C[0, 1]$ lo spazio vettoriale reale delle funzioni continue su $[0, 1]$. L'integrale
$$ I(f) = \int_0^1 f(x) \, dx $$
è un funzionale, poiché l'integrale è lineare. Lo è anche $f \mapsto \int_0^1 g(x) f(x) \, dx$ per ogni $g$ continua fissata. Qui $V$ è di dimensione infinita, e i suoi funzionali non sono righe.
:::

::: example ex:dual-trace (La traccia)
Sullo spazio $F^{n \times n}$ delle matrici quadrate, la [[trace|traccia]] $\operatorname{tr} X = x_{11} + x_{22} + \dots + x_{nn}$ è un funzionale. Lo è anche $X \mapsto x_{ij}$ per ogni coppia fissata $i, j$, e $X \mapsto \operatorname{tr}(AX)$ per ogni matrice $A$ fissata.
:::

Nota che un'applicazione come $p \mapsto p(0)^2$ oppure $X \mapsto \det X$ non è un funzionale quando $n \geq 2$: non è lineare. Un funzionale deve rispettare le somme e i multipli.

## Linee di livello

Un funzionale non nullo su $\mathbb{R}^2$ ha la forma $\varphi(x, y) = ax + by$ con $(a, b) \neq (0, 0)$. Per ogni numero $k$ l'insieme $\varphi = k$ è una retta, e queste rette sono parallele. La retta $\varphi = 0$ è il nucleo, e la retta $\varphi = k$ è una classe laterale del nucleo nel senso del Capitolo 2. La @fig:dual-opening le disegna per i valori interi di $k$. Le rette sono equidistanti, perché $\varphi(v + w) = \varphi(v) + \varphi(w)$: spostarsi di un vettore fisso aumenta $\varphi$ di una quantità fissa.

Quindi un funzionale sul piano è un fascio di rette parallele, un vettore è una freccia, e $\varphi(v)$ conta le rette che $v$ attraversa, con un segno. Più le rette sono vicine, più grande è il funzionale. Raddoppiando $\varphi$ si dimezza la distanza tra le sue rette.

Anche le somme di funzionali hanno una rappresentazione grafica. Nella @fig:dual-functional-sum le rette verticali sono le linee di livello di $\varphi(x, y) = x$ e quelle orizzontali sono quelle di $\psi(x, y) = y$. Il punto in cui la retta $\varphi = i$ incontra la retta $\psi = j$ dà a $\varphi + \psi$ il valore $i + j$. Quindi la linea di livello $\varphi + \psi = k$ passa per tutti gli incroci con $i + j = k$, ed è una diagonale della griglia.

::: figure fig:dual-functional-sum {fig=a2-dual-functional-sum width=0.6}
La somma dei funzionali $\varphi(x, y) = x$ e $\psi(x, y) = y$. Le linee di livello di $\varphi + \psi$ sono le diagonali per gli incroci della griglia. La retta evidenziata $\varphi + \psi = 1$ passa per $(0, 1)$, $(1, 0)$ e $(2, -1)$.
:::

## Il nucleo di un funzionale

Un funzionale non nullo $\varphi$ assume qualche valore non nullo $\varphi(v) = c$. Allora $\varphi(a c^{-1} v) = a$ per ogni scalare $a$, quindi $\varphi$ è suriettivo su $F$. Per il primo teorema di isomorfismo (@thm:quo-first-isomorphism), $V / \ker \varphi \cong F$. Quindi il nucleo di un funzionale non nullo ha [[codimension|codimensione]] 1. In $\mathbb{R}^3$ è un piano passante per l'origine e in $\mathbb{R}^n$ è un sottospazio di dimensione $n - 1$. La @sec:dual-interpolation trasforma questo fatto in una descrizione di tutti i sottospazi di codimensione 1.

::: pitfall pit:dual-not-vectors (Un funzionale non è un vettore dello spazio)
Su $\mathbb{R}^n$ il funzionale $\varphi(x) = a \cdot x$ e il vettore $a$ hanno le stesse componenti, quindi si è tentati di dire che sono la stessa cosa. Non lo sono. Un vettore è una freccia, e un funzionale è un fascio di insiemi di livello. L'identificazione $a \mapsto (x \mapsto a \cdot x)$ usa il prodotto scalare, e un cambio di base che non conserva il prodotto scalare la distrugge. Su uno spazio privo di prodotto scalare, come $F[x]$ o $\mathbb{F}_5^3$, non esiste affatto un'identificazione privilegiata. Il Capitolo 8 mostra che un prodotto scalare ne fornisce una, e solo a quella condizione.
:::

::: check chk:dual-functionals
1. Quali di queste applicazioni su $\mathbb{R}^3$ sono funzionali: $x_1 - 2x_3$, $x_1 x_2$, $x_2 + 1$, $0$?
2. Su $\mathbb{R}^2$, il funzionale $\varphi$ soddisfa $\varphi(1, 0) = 3$ e $\varphi(0, 1) = -1$. Trova $\varphi(2, 5)$ e il nucleo di $\varphi$.
3. Scrivi il funzionale $p \mapsto p(1) + p'(0)$ sui polinomi di grado al massimo 2 come una riga nella base $1, x, x^2$.
:::
