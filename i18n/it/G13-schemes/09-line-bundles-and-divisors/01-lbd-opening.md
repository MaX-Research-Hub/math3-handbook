---
title: Un ideale come fibrato in rette
source: content/G13-schemes/09-line-bundles-and-divisors/01-lbd-opening.md
source_hash: "a10f960f"
translator: agent
reviewed_by: ""
---

## Due generatori, uno alla volta

Sia $A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ e $\bar{w} = 1 - \sqrt{-5}$. Allora $w\bar{w} = 6$. Considera l'ideale $P = (2, w)$ e il suo fascio $\widetilde{P}$ su $X = \operatorname{Spec} A$. Poiché $3 - 2 = 1$, gli aperti $D(2)$ e $D(3)$ ricoprono $X$.

Su $D(2)$ il numero $2$ è un'unità. Quindi $P_2 = A_2$, e $2$ lo genera. Su $D(3)$ abbiamo
$$ 2 = \frac{\bar{w}}{3} \cdot w , $$ {#eq:lbd-opening-relation}
quindi $P_3 = wA_3$. L'anello $A$ è un dominio. Quindi la moltiplicazione per un elemento non nullo è iniettiva, e ottieni gli isomorfismi
$$ \mathcal{O}_{D(2)} \xrightarrow{\ \cdot 2\ } \widetilde{P}|_{D(2)} , \qquad \mathcal{O}_{D(3)} \xrightarrow{\ \cdot w\ } \widetilde{P}|_{D(3)} . $$ {#eq:lbd-opening-trivial}
Quindi $\widetilde{P}$ è localmente libero di rango $1$.

Non è libero. Un $A$-modulo libero di rango $1$ in $A$ è un ideale principale. Se $P = (a)$ con $a = c + d\sqrt{-5}$, allora la norma $c^2 + 5d^2$ di $a$ divide le norme $4$ di $2$ e $6$ di $w$. Quindi è $1$ oppure $2$. Non è $2$, perché $c^2 + 5d^2 = 2$ non ha soluzioni in interi. Se è $1$, allora $a$ è un'unità e $P = A$. Ma $P$ è formato dagli elementi $c + d\sqrt{-5}$ con $c + d$ pari, quindi $1 \notin P$.

## L'unità sull'intersezione

Su $D(2) \cap D(3) = D(6)$ tutti e due gli elementi $2$ e $w$ generano il fascio. Il loro rapporto
$$ g = \frac{w}{2} = \frac{1 + \sqrt{-5}}{2} $$ {#eq:lbd-opening-unit}
è un'unità di $A_6$, con inversa $\bar{w}/3$. Una sezione di $\widetilde{P}$ su $D(6)$ è $a \cdot 2 = b \cdot w$ con $a = gb$. Quindi $\widetilde{P}$ è dato da due copie del fascio strutturale, una su $D(2)$ e una su $D(3)$, incollate con la moltiplicazione per $g$ (@fig:lbd-transition). Il fascio $\mathcal{O}(1)$ su $\mathbb{P}^1$ ha la stessa forma: lì le basi sono $x_0$ e $x_1$, e l'unità è $x_1/x_0$.

::: figure fig:lbd-transition {fig=g13-lbd-transition width=0.95}
Un fibrato in rette fatto di due pezzi banali. Il bordo inferiore di ogni scatola è il valore $0$. Sopra $U_1$ e sopra $U_2$ il fascio è libero, con basi $e_1$ e $e_2$. Sull'intersezione $e_2 = g e_1$ con un'unità $g$, quindi una sezione con coordinata $b$ su $U_2$ ha coordinata $a = gb$ su $U_1$. Per l'ideale $P$ i pezzi sono $D(2)$ e $D(3)$, le basi sono $2$ e $w$, e $g = w/2$.
:::

Se potessimo scrivere $g = u_2/u_1$ con unità $u_1$ di $A_2$ e $u_2$ di $A_3$, allora $2u_2 = wu_1$ su $D(6)$. Gli elementi $w/u_2$ su $D(3)$ e $2/u_1$ su $D(2)$ coinciderebbero lì e darebbero un generatore di $P$. Abbiamo visto che un generatore di questo tipo non esiste. Quindi l'unità $g$ non è un rapporto di questo tipo, e questa affermazione sulle unità è un'affermazione sul gruppo delle classi di $A$.

## Che cosa mostra l'esempio

Tre domande attraversano il capitolo, e l'ideale $P$ le mostra tutte e tre.

*Quali fibrati in rette esistono?* Qui $P^2 = (2)$, come calcoli nell'@exr:lbd-square. Quindi $\widetilde{P} \otimes \widetilde{P}$ è libero. Vedremo che ci sono esattamente due fibrati in rette su $X$ a meno di isomorfismo.

*Quali sono gli zeri di una sezione?* L'elemento $2 \in P$ è una sezione di $\widetilde{P}$. Genera il fascio su $D(2)$. Su $D(3)$ è $\bar{w}/3$ volte il generatore. Quindi ha zeri esattamente nei primi che contengono $\bar{w}$ e non $3$. L'anello $A/(\bar{w})$ è $\mathbb{Z}/6$, quindi esiste un solo primo di questo tipo, ed è $P$ stesso.

*Quali morfismi determina?* Nell'@exr:schm-class-group hai trovato un morfismo da $\operatorname{Spec} A$ a $\mathbb{P}^1_{\mathbb{Z}}$ che non è dato da alcun vettore $(a_0, a_1) \in A^2$. È determinato dal fascio $\widetilde{P}$ con le sue due sezioni $2$ e $w$. Nella @sec:lbd-maps mostriamo che tutti i morfismi verso lo spazio proiettivo si ottengono così.

::: check chk:lbd-opening
1. Dimostra che l'ideale $(3, w)$ di $\mathbb{Z}[\sqrt{-5}]$ è generato da un elemento su $D(2)$ e da un elemento su $D(3)$. Trova l'unità sull'intersezione.
2. Sia $A$ un dominio e $I = (a, b)$ con $a, b \neq 0$. Supponi che $sa \in (b)$ e $tb \in (a)$ con $s + t = 1$. Dimostra che $\widetilde{I}$ è localmente libero di rango $1$.
3. L'ideale $(x, y)$ di $k[x, y]$ è generato da $x$ su $D(x)$ e da $y$ su $D(y)$. Perché il ragionamento di questa sezione non si applica?
4. La sezione $w$ di $\widetilde{P}$ ha zeri su $D(3)$? Trova i primi di $A$ nei quali $w$ non genera $\widetilde{P}$.
:::
