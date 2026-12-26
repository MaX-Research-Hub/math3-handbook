---
title: Punti lisci e singolari
label: sec:rlr-opening
source: content/A7-commutative-algebra/11-regular-local-rings/01-rlr-opening.md
source_hash: "f7268e36"
translator: agent
reviewed_by: ""
---

## Due punti di una curva

Sia $k$ un campo e $B = k[x, y]/(y^2 - x^3)$, l'anello della cuspide. Scriviamo $x$ e $y$ anche per le classi in $B$. I punti $(0, 0)$ e $(1, 1)$ danno due ideali massimali di $B$ e due anelli locali. Entrambi gli anelli locali hanno dimensione $1$. Contiamo quanti generatori servono per i loro ideali massimali.

*In $(1, 1)$.* Poniamo $u = x - 1$ e $v = y - 1$. L'ideale massimale è $\mathfrak{m} = (u, v)$, e l'equazione $(1 + v)^2 = (1 + u)^3$ diventa
$$ v(2 + v) = u(3 + 3u + u^2) . $$ {#eq:rlr-smooth-point}
Se $2 \ne 0$ in $k$, allora $2 + v$ è un elemento invertibile dell'anello locale, poiché il suo valore nel punto è $2$. Quindi $v$ è un multiplo di $u$, e $\mathfrak{m} = (u)$. Se $2 = 0$ in $k$, allora $3 \ne 0$. Ora $3 + 3u + u^2$ è invertibile, e $\mathfrak{m} = (v)$. In ogni caratteristica basta un generatore.

*In $(0, 0)$.* Ora $\mathfrak{m} = (x, y)$, e l'equazione $y^2 = x^3$ non ha termine lineare. L'ideale $\mathfrak{m}^2$ è generato da $x^2$, $xy$ e $y^2$. Quindi l'equazione non dà nessuna relazione tra $x$ e $y$ modulo $\mathfrak{m}^2$. Nella prossima sezione questo diventa la dimostrazione che per $\mathfrak{m}$ servono due generatori.

Quindi l'anello, di dimensione $1$, ha un ideale massimale con un generatore nel punto liscio e con due nella cuspide. Per l'@eq:hsam-embedding il numero dei generatori non è mai minore della dimensione. La cuspide si riconosce dal generatore in più.

## La derivata dentro l'anello

In $(1, 1)$, l'@eq:rlr-smooth-point dice $2v \equiv 3u$ modulo $\mathfrak{m}^2$. Confrontiamola con la retta tangente $2(y - 1) = 3(x - 1)$ della @fig:rlr-opening. Passando a $\mathfrak{m}/\mathfrak{m}^2$ si scartano tutti i termini di ordine $2$ o superiore, come con la derivata, ma senza nessun limite. È per questo che il metodo funziona su ogni campo, e anche per anelli di numeri. In $\mathbb{Z}[\sqrt{-3}]$ il primo $\mathfrak{p} = (2, 1 + \sqrt{-3})$ richiede due generatori nel suo anello locale, anche se quell'anello ha dimensione $1$ (@exr:rlr-sqrt3). In questo primo $\mathbb{Z}[\sqrt{-3}]$ ha uno «spigolo», e $\mathbb{Z}[\omega]$ del Capitolo 5 lo elimina.

Tutti gli anelli di questo capitolo sono commutativi. Un anello locale $(A, \mathfrak{m}, k)$ ha l'ideale massimale $\mathfrak{m}$ e il campo residuo $k = A/\mathfrak{m}$. Quando un anello contiene un campo $k$ e prendiamo un anello locale in un punto con coordinate in $k$, il suo campo residuo è di nuovo $k$.

::: check chk:rlr-opening
1. Quale tra $x - 4$ e $y - 8$ genera l'ideale massimale dell'anello locale di $y^2 = x^3$ in $(4, 8)$ su $\mathbb{Q}$?
2. L'anello locale delle rette $xy = 0$ nell'origine ha dimensione $1$. Quanti generatori sembrano servire per il suo ideale massimale?
3. In caratteristica $3$, quale tra $x - 1$ e $y - 1$ genera l'ideale massimale nel punto $(1, 1)$ della cuspide?
:::
