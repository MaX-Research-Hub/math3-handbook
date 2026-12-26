---
title: Irriducibilità sui razionali
source: content/A5-galois-theory/07-cyclotomic/03-cycl-irreducible.md
source_hash: "2f14ecac"
translator: agent
reviewed_by: ""
---

A4 ha dimostrato che $\Phi_p$ è irriducibile per un primo $p$, mediante il criterio di Eisenstein dopo una traslazione (@prop:irrt-cyclotomic-prime). La stessa traslazione funziona per le potenze di primi (@lem:rcc-prime-power). Per $n = 15$ nessuna traslazione $x \mapsto x + a$ dà un polinomio di tipo Eisenstein, e in A4 avevamo promesso un'altra dimostrazione. Eccola. Riduce modulo molti primi, uno alla volta, e usa l'applicazione di Frobenius in ciascuno.

::: theorem thm:cycl-irreducible (I polinomi ciclotomici sono irriducibili)
Per ogni $n \geq 1$ il polinomio $\Phi_n$ è irriducibile su $\mathbb{Q}$. Quindi $\Phi_n$ è il polinomio minimo di ogni radice primitiva $n$-esima dell'unità, e $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$.
:::

::: lean thm:cycl-irreducible
:::

La dimostrazione ha tre passi. Sia $\zeta$ una radice primitiva $n$-esima dell'unità e $f$ il suo polinomio minimo su $\mathbb{Q}$. Il primo passo porta $f$ in $\mathbb{Z}[x]$. Il secondo mostra che $\zeta^p$ è una radice di $f$ per ogni primo $p \nmid n$. Il terzo raggiunge ogni radice primitiva mediante una catena di tali potenze $p$-esime.

::: proof
*Passo 1.* Poiché $\Phi_n(\zeta) = 0$, $f$ divide $\Phi_n$ in $\mathbb{Q}[x]$. Scriviamo $\Phi_n = fg$ con $g \in \mathbb{Q}[x]$ monico. Per il @thm:cycl-integer-coeffs e la @prop:pring-irreducible-over-fraction-field, $\Phi_n = (af)(a^{-1}g)$ con entrambi i fattori in $\mathbb{Z}[x]$, per un certo $a \in \mathbb{Q}$. I coefficienti direttori $a$ e $a^{-1}$ sono interi, quindi $a = \pm 1$, e $f, g \in \mathbb{Z}[x]$.

*Passo 2.* Sia $p$ un primo con $p \nmid n$. Mostriamo che $f(\zeta^p) = 0$. Supponiamo il contrario. Il numero $\zeta^p$ è una radice primitiva $n$-esima, quindi è una radice di $\Phi_n = fg$, e $g(\zeta^p) = 0$. Allora $\zeta$ è una radice di $g(x^p)$, quindi $f$ divide $g(x^p)$. Poiché $f$ è monico, il quoziente sta in $\mathbb{Z}[x]$.

Riduciamo modulo $p$, e indichiamo con $\bar h$ l'immagine di $h$ in $\mathbb{F}_p[x]$. Per $\bar g = \sum c_i x^i$, l'applicazione di Frobenius (@prop:idom-frobenius-hom) e $c_i^p = c_i$ (@cor:idom-fermat) danno
$$ \bar g(x)^p = \sum c_i^p x^{ip} = \bar g(x^p) . $$
Quindi $\bar f$ divide $\bar g^p$. Sia $h$ un fattore irriducibile di $\bar f$, che ha grado $\deg f \geq 1$. Allora $h$ divide $\bar g$, quindi $h^2$ divide $\bar f\bar g = \bar\Phi_n$, che divide $x^n - 1$ in $\mathbb{F}_p[x]$. Per il @lem:irrt-squarefree, $h$ divide la derivata $nx^{n-1}$. Ma $n \neq 0$ in $\mathbb{F}_p$, quindi l'unico fattore irriducibile di $nx^{n-1}$ è $x$, e $x$ non divide $x^n - 1$. Questa è una contraddizione.

*Passo 3.* Sia $\zeta^a$ una qualunque radice primitiva $n$-esima, con $\gcd(a, n) = 1$. Scriviamo $a = p_1 p_2 \cdots p_r$ come prodotto di primi, nessuno dei quali divide $n$. Per il passo 2, $\zeta^{p_1}$ è una radice di $f$. È una radice primitiva $n$-esima con polinomio minimo $f$, quindi il passo 2 si applica ad essa, e $\zeta^{p_1p_2}$ è una radice di $f$. Dopo $r$ passi, $\zeta^a$ è una radice di $f$. Quindi $f$ ha tutte le $\varphi(n)$ radici di $\Phi_n$, e $f = \Phi_n$.
:::

La dimostrazione non afferma mai che $\Phi_n$ stesso sia irriducibile modulo $p$. Non potrebbe farlo, poiché alcuni $\Phi_n$ si scompongono modulo ogni primo.

::: pitfall pit:cycl-mod-p-test (Il criterio modulo p non si applica)
Il criterio del @thm:irrt-mod-p dimostra che un polinomio primitivo $f \in \mathbb{Z}[x]$ è irriducibile su $\mathbb{Q}$ quando $f$ è irriducibile modulo un qualche primo che non divide il suo coefficiente direttore. Per $\Phi_8 = x^4 + 1$ non esiste un tale primo, poiché $x^4 + 1$ si scompone modulo ogni primo (@exr:ffld-x4-plus-1). La dimostrazione qui sopra usa un fatto diverso per ogni primo: l'applicazione di Frobenius manda $\zeta$ in $\zeta^p$.
:::

::: example ex:cycl-phi15 (Il campo delle radici quindicesime)
Per il teorema, $\Phi_{15}$ è irriducibile di grado $\varphi(15) = 8$, e $[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}] = 8$. Il campo contiene $\zeta_{15}^5 = \zeta_3$ e $\zeta_{15}^3 = \zeta_5$, quindi contiene $\mathbb{Q}(\zeta_3)$ di grado 2 e $\mathbb{Q}(\zeta_5)$ di grado 4. Viceversa $2 \cdot 5 - 3 \cdot 3 = 1$, quindi $\zeta_{15} = \zeta_{15}^{10}\zeta_{15}^{-9} = \zeta_3^2\zeta_5^{-3}$. Quindi $\mathbb{Q}(\zeta_{15})$ è il composto $\mathbb{Q}(\zeta_3)\mathbb{Q}(\zeta_5)$, e il suo grado $8 = 2 \cdot 4$ è il prodotto dei gradi.
:::

::: check chk:cycl-irreducible
1. Qual è il grado di $\zeta_{12}$ su $\mathbb{Q}$? E di $\zeta_{20}$?
2. Nel passo 2, perché $\zeta^p$ ha lo stesso polinomio minimo di $\zeta$ una volta che sappiamo che è una radice di $f$?
3. Dove la dimostrazione usa $p \nmid n$?
:::
