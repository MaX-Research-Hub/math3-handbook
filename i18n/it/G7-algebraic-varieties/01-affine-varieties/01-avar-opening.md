---
title: Una curva e le sue funzioni
source: content/G7-algebraic-varieties/01-affine-varieties/01-avar-opening.md
source_hash: "f7f8ec59"
translator: agent
reviewed_by: ""
---

In questo libro $k$ è un campo algebricamente chiuso, di qualsiasi caratteristica, salvo diversa indicazione nel testo. In questa sezione
$$ C = V(y^2 - x^3 - x^2) \subseteq k^2 $$
è la curva della @fig:avar-opening. Si chiama cubica nodale e ritorna nella maggior parte dei capitoli.

## I punti della curva

Una retta $y = tx$ per l'origine incontra $C$ dove $t^2x^2 = x^3 + x^2$, cioè dove $x = 0$ oppure $x = t^2 - 1$. Quindi ogni pendenza $t$ dà un punto
$$ \varphi(t) = (t^2 - 1, \; t(t^2 - 1)) = (t^2 - 1, \; t^3 - t) . $$ {#eq:avar-node-map}
Per $t = 2$ ottieni $(3, 6)$, e $36 = 27 + 9$.

::: proposition prop:avar-node-points (I punti della cubica nodale)
L'applicazione $\varphi$ manda $k$ su $C$. Un punto $(a, b) \in C$ con $a \neq 0$ proviene dall'unico valore $t = b/a$. L'unico punto con $a = 0$ è l'origine, e proviene da $t = 1$ e $t = -1$.
:::

::: proof
Il punto $\varphi(t)$ appartiene a $C$, poiché $(t^3 - t)^2 = t^2(t^2 - 1)^2$ e $x^3 + x^2 = x^2(x + 1) = (t^2 - 1)^2t^2$ in $x = t^2 - 1$. Sia $(a, b) \in C$ con $a \neq 0$ e poni $t = b/a$. Dividendo $b^2 = a^3 + a^2$ per $a^2$ ottieni $t^2 = a + 1$. Quindi $a = t^2 - 1$ e $b = ta = t^3 - t$, cioè $\varphi(t) = (a, b)$. Viceversa, $\varphi(s) = (a, b)$ con $a \neq 0$ dà $s = b/a$. Se $a = 0$, allora $b^2 = 0$, quindi $b = 0$, e $\varphi(t) = (0, 0)$ esattamente quando $t^2 = 1$.
:::

::: lean prop:avar-node-points
:::

Se la caratteristica di $k$ non è $2$, allora $1 \neq -1$ e la curva passa per l'origine due volte. In caratteristica $2$ si ha $1 = -1$ e $\varphi$ è una biiezione. Allora l'equazione diventa $(y + x)^2 = x^3$, quindi le coordinate $x$ e $y + x$ trasformano $C$ nella cubica cuspidale della @sec:avar-maps. Un enunciato sul «nodo» richiede caratteristica diversa da $2$.

Su $\mathbb{C}$ il valore $t = i$ dà il punto $(-2, -2i)$, che il disegno reale non mostra.

## Le funzioni sulla curva

Un polinomio $f \in k[x, y]$ definisce una funzione $C \to k$. Quali polinomi definiscono la funzione $0$? I multipli di $F = y^2 - x^3 - x^2$. Dimostriamo che non ce ne sono altri e determiniamo l'anello di tutte queste funzioni.

::: proposition prop:avar-node-ring (Le funzioni sulla cubica nodale) {lean="none: the ideal of the nodal cubic and the image ring k[t^2 - 1, t^3 - t] need a computation with polynomial ideals and subrings that Mathlib does not give as a short proof"}
1. L'ideale di tutti i polinomi che si annullano su $C$ è $(F)$.
2. L'applicazione $f \mapsto f(t^2 - 1, t^3 - t)$ induce un isomorfismo da $k[x, y]/(F)$ al sottoanello $R = k[t^2 - 1, \, t^3 - t]$ di $k[t]$.
3. $R$ è formato dai polinomi $u(t^2) + t\,w(t^2)$ con $u, w \in k[z]$ e $w(1) = 0$.
:::

::: proof
Sia $\alpha : k[x, y] \to k[t]$ la sostituzione $f \mapsto f(t^2 - 1, t^3 - t)$. Come polinomio in $y$, $F$ è monico di grado $2$. La divisione con resto dà $f = qF + r_0(x) + r_1(x)y$, quindi
$$ \alpha(f) = r_0(t^2 - 1) + t\,(t^2 - 1)\,r_1(t^2 - 1) . $$ {#eq:avar-node-image}
Il primo termine contiene solo potenze pari di $t$ e il secondo solo potenze dispari. Quindi $\alpha(f) = 0$ vale solo per $r_0 = r_1 = 0$, cioè per $f \in (F)$. Quindi il nucleo di $\alpha$ è $(F)$, il che dimostra la parte 2. Nell'@eq:avar-node-image, $r_0(z - 1)$ è un polinomio qualsiasi $u(z)$, e $(z - 1)r_1(z - 1)$ è un polinomio qualsiasi $w(z)$ con $w(1) = 0$. Questa è la parte 3.

Per la @prop:avar-node-points, $f$ si annulla su $C$ esattamente quando il polinomio $\alpha(f)$ in $t$ ha valore $0$ in ogni elemento di $k$. Un campo algebricamente chiuso è infinito, quindi questo significa $\alpha(f) = 0$ (A4, @thm:pring-roots). Questo dimostra la parte 1.
:::

La funzione $t$ non appartiene a $R$, poiché qui $w = 1$ e $w(1) \neq 0$.

Che cosa sa $R$ dell'incrocio? Per $g = u(t^2) + t\,w(t^2)$ si ha $g(1) - g(-1) = 2w(1)$. Quindi in caratteristica diversa da $2$
$$ R = \{ g \in k[t] : g(1) = g(-1) \} . $$ {#eq:avar-node-condition}
Un polinomio in $t$ è una funzione sulla curva esattamente quando non distingue i due valori di $t$ nel nodo. In caratteristica $2$ questa condizione è vuota.

::: example ex:avar-node-maximal (Punti come ideali massimali)
Sia $p = (a, b)$ un punto di $C$. Le funzioni $g \in R$ con valore $0$ in $p$ formano un ideale $\mathfrak{m}_p$, il nucleo di un omomorfismo suriettivo $R \to k$. Quindi $\mathfrak{m}_p$ è un ideale massimale. Nell'anello più grande $k[t]$ gli ideali massimali $(t - 1)$ e $(t + 1)$ sono distinti quando la caratteristica non è $2$. Ma $(t - 1) \cap R = (t + 1) \cap R = \mathfrak{m}_{(0, 0)}$ per l'@eq:avar-node-condition. Quindi due ideali massimali di $k[t]$ stanno sopra uno di $R$, e ciò registra che due punti della retta sono incollati. L'anello $k[t]$ è intero su $R$, poiché $t$ è radice di $z^2 - t^2$ con $t^2 \in R$, quindi questo è un caso di «lying over» (A7, @thm:intx-lying-over).
:::

La @sec:avar-dictionary dimostra che ogni ideale massimale di un anello di questo tipo è $\mathfrak{m}_p$ per un punto $p$.

::: check chk:avar-opening
1. Sia $k = \mathbb{C}$. Trova i valori di $t$ per i punti $(8, -24)$ e $(-1, 0)$ di $C$.
2. Quali tra $t^3$, $t^3 - t$, $t^4 + 5$ e $t^5 - t^3$ appartengono a $R$?
3. Quali rette per l'origine incontrano $C$ solo nell'origine?
:::
