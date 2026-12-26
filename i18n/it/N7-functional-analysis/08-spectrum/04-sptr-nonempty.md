---
title: Lo spettro non è vuoto
source: content/N7-functional-analysis/08-spectrum/04-sptr-nonempty.md
source_hash: "1ec62bf5"
translator: agent
reviewed_by: ""
---

Una matrice complessa ha un autovalore, poiché il suo polinomio caratteristico ha una radice. Un operatore non ha un polinomio caratteristico, e l'@ex:sptr-shift-no-eigenvalue mostra che può non avere autovalori. Questa sezione dimostra che il suo spettro non è comunque vuoto. La dimostrazione ha quattro passi, e di analisi complessa usa solo il teorema di Green di N2. In questa sezione $X$ è uno spazio di Banach complesso con $X \ne \{0\}$, e $T \in B(X)$.

## Passo 1: l'identità della risolvente

::: proposition prop:sptr-resolvent-identity (L'identità della risolvente)
Siano $z$ e $w$ nell'insieme risolvente di $T$. Allora
$$ R(z) - R(w) = (w - z) \, R(z) R(w) , $$ {#eq:sptr-resolvent-identity}
e $R(z) R(w) = R(w) R(z)$.
:::

::: proof
Moltiplica a destra per $(w - T) R(w) = I$ e a sinistra per $R(z) (z - T) = I$:
$$ R(z) - R(w) = R(z) \big( (w - T) - (z - T) \big) R(w) = (w - z) \, R(z) R(w) . $$
Scambia $z$ e $w$. Ottieni $R(w) - R(z) = (z - w) R(w) R(z)$. La somma delle due identità è $0 = (w - z) \big( R(z) R(w) - R(w) R(z) \big)$, quindi i due prodotti coincidono per $z \ne w$. Per $z = w$ non c'è nulla da dimostrare.
:::

::: lean prop:sptr-resolvent-identity
:::

Dividi l'@eq:sptr-resolvent-identity per $z - w$ e fai tendere $z$ a $w$. Poiché la risolvente è continua (@thm:sptr-closed-bounded),
$$ \frac{R(z) - R(w)}{z - w} = - R(z) R(w) \to - R(w)^2 . $$
Quindi la risolvente ha derivata complessa, con valori in $B(X)$.

## Passo 2: le equazioni di Cauchy-Riemann

Trasformiamo gli operatori in numeri. Fissa $x \in X$ e un funzionale limitato $f \in X^*$, e poni $g(z) = f(R(z) x)$ sull'insieme risolvente. Scrivi $z = s + i t$ con $s, t$ reali. Una funzione $h$ di $z$ soddisfa le equazioni di Cauchy-Riemann se $\partial h/\partial t = i \, \partial h/\partial s$.

::: lemma lem:sptr-cauchy-riemann (La risolvente soddisfa le equazioni di Cauchy-Riemann)
1. La funzione $g(z) = f(R(z) x)$ ha derivate parziali continue sull'insieme risolvente di $T$, con
$$ \frac{\partial g}{\partial s} = - f \big( R(z)^2 x \big) , \qquad \frac{\partial g}{\partial t} = - i \, f \big( R(z)^2 x \big) = i \, \frac{\partial g}{\partial s} . $$
2. Sia $h$ una funzione con derivate parziali continue su un insieme aperto $\Omega$, con $\partial h/\partial t = i \, \partial h/\partial s$. Siano $0 < r_1 < r_2$ e supponi che $\Omega$ contenga la corona circolare chiusa $r_1 \le |z| \le r_2$. Allora le medie
$$ m(r) = \frac{1}{2 \pi} \int_0^{2\pi} h(r e^{i\theta}) \, d\theta $$
sono uguali per $r = r_1$ e $r = r_2$.
:::

::: proof
Per la parte 1, applica $f$ all'@eq:sptr-resolvent-identity, in $z = w + \tau$ e in $z = w + i \tau$ con $\tau \to 0$ reale:
$$ \frac{g(w + \tau) - g(w)}{\tau} = - f \big( R(w + \tau) R(w) x \big) , \qquad \frac{g(w + i \tau) - g(w)}{\tau} = - i \, f \big( R(w + i \tau) R(w) x \big) . $$
Per la continuità di $R$, questi rapporti tendono a $- f(R(w)^2 x)$ e a $- i f(R(w)^2 x)$. Le derivate parziali sono continue, poiché $|f(R(z)^2 x) - f(R(w)^2 x)| \le \lVert f \rVert \lVert R(z)^2 - R(w)^2 \rVert \lVert x \rVert$.

Per la parte 2, l'insieme aperto $\Omega' = \Omega \setminus \{0\}$ contiene la corona circolare $\Gamma = \{ z : r_1 \le |z| \le r_2 \}$. Poni $\varphi(z) = h(z)/z$ su $\Omega'$. La funzione $1/z$ soddisfa le equazioni di Cauchy-Riemann, e la regola del prodotto dà $\partial_t \varphi = (\partial_t h)/z + h \, \partial_t (1/z) = i \, \partial_s \varphi$. Considera il campo $(P, Q) = (- i \varphi, \varphi)$ su $\Omega'$. Il suo rotore è
$$ \frac{\partial Q}{\partial s} - \frac{\partial P}{\partial t} = \partial_s \varphi + i \, \partial_t \varphi = \partial_s \varphi - \partial_s \varphi = 0 . $$
Sulla circonferenza $C_r$ percorsa in senso antiorario, $z = r e^{i\theta}$, $ds = - r \sin\theta \, d\theta$ e $dt = r \cos\theta \, d\theta$. Quindi $P \, ds + Q \, dt = - i \varphi (ds + i \, dt) = - i \varphi \cdot i z \, d\theta = h \, d\theta$. Applica il teorema di Green (@thm:green-general) alla parte reale e alla parte immaginaria del campo, sulla corona circolare, come nell'@eq:green-annulus:
$$ 2 \pi \, m(r_2) - 2 \pi \, m(r_1) = \int_{C_{r_2}} P \, ds + Q \, dt - \int_{C_{r_1}} P \, ds + Q \, dt = \iint_\Gamma 0 \, dA = 0 . $$
:::

::: lean lem:sptr-cauchy-riemann
:::

La media $m(r)$ è la media di $h$ sulla circonferenza rispetto all'angolo $\theta$. Non è l'integrale lungo una curva $\int h \, dz$ di N5, ma la parte 2 ha per le medie lo stesso ruolo che il teorema di Cauchy su una corona circolare ha per gli integrali lungo curve. La @fig:sptr-circles mostra le circonferenze per una matrice.

::: example ex:sptr-means-diagonal (Medie per una matrice diagonale)
Sia $T$ la matrice diagonale con elementi $1$ e $2$, sia $x = (1, 1)$ e sia $f(y) = y_1 + y_2$. Allora $g(z) = \frac{1}{z - 1} + \frac{1}{z - 2}$. Per $|z| = r > |a|$, la serie geometrica $\frac{1}{z - a} = \sum_{n \ge 0} a^n z^{-n-1}$ converge uniformemente in $\theta$, e ogni termine ha media $0$. Per $r < |a|$, $\frac{1}{z - a} = - \sum_{n \ge 0} z^n a^{-n-1}$, con media $-1/a$. Quindi $m(r) = -\frac32$ per $0 < r < 1$, $m(r) = -\frac12$ per $1 < r < 2$ e $m(r) = 0$ per $r > 2$. La media cambia solo dove la circonferenza incontra lo spettro.
:::

::: figure fig:sptr-circles {fig=n7-sptr-circles width=0.95}
A sinistra: lo spettro $\{1, 2\}$ della matrice diagonale dell'@ex:sptr-means-diagonal (punti), con le circonferenze di centro $0$ e raggi $\frac12$, $\frac32$ e $\frac52$, e la corona circolare $\frac54 \le |z| \le \frac74$ in ombra. A destra: la media $m(r)$ di $g$ sulla circonferenza di raggio $r$. È costante su ogni intervallo di $r$ in cui la corona circolare non contiene punti dello spettro.
:::

## Passi 3 e 4: i limiti della media

::: theorem thm:sptr-nonempty (Lo spettro non è vuoto)
Sia $X \ne \{0\}$ uno spazio di Banach complesso e sia $T \in B(X)$. Allora $\sigma(T)$ non è vuoto.
:::

::: proof
Supponi che $\sigma(T)$ sia vuoto. Allora l'insieme risolvente è $\mathbb{C}$. Fissa $x \in X$ e $f \in X^*$, e poni $g(z) = f(R(z) x)$. Per il @lem:sptr-cauchy-riemann, la media $m(r)$ di $g$ sulla circonferenza di raggio $r$ è lo stesso numero $m$ per ogni $r > 0$.

Fai tendere $r$ a $0$. La funzione $g$ è continua, quindi è uniformemente continua sul disco $|z| \le 1$, e $g(r e^{i\theta}) \to g(0)$ uniformemente in $\theta$. Quindi $m = g(0) = f(R(0) x)$. Qui $R(0) = (-T)^{-1} = - T^{-1}$, quindi $m = - f(T^{-1} x)$.

Fai tendere $r$ a $\infty$. Per $r \ge 2 \lVert T \rVert$ e $|z| = r$, l'@eq:sptr-neumann dà $\lVert R(z) \rVert \le 1/(r - \lVert T \rVert) \le 2/r$. Quindi $|m| \le 2 \lVert f \rVert \lVert x \rVert / r$ per ogni $r$ abbastanza grande, e $m = 0$.

Dunque $f(T^{-1} x) = 0$ per ogni $x \in X$ e $f \in X^*$. Prendi $x \ne 0$, che esiste poiché $X \ne \{0\}$. Allora $T^{-1} x \ne 0$. Un funzionale normante della Sezione 4.3, nella sua forma complessa (@exr:hahn-complex-real), dà un $f \in X^*$ con $f(T^{-1} x) = \lVert T^{-1} x \rVert \ne 0$. È una contraddizione.
:::

::: lean thm:sptr-nonempty
:::

La dimostrazione usa due volte gli scalari complessi. Le equazioni di Cauchy-Riemann confrontano le derivate nelle direzioni $1$ e $i$, e le circonferenze $r e^{i\theta}$ stanno nel piano complesso. La rotazione della Sezione 8.1 mostra che il teorema non vale per scalari reali. La Sezione 8.7 dà una dimostrazione più breve con il teorema di Liouville di N5.

::: check chk:sptr-nonempty
1. Verifica l'identità della risolvente per $T = 0$ su $X = \mathbb{C}$.
2. Per la matrice dell'@ex:sptr-means-diagonal, prendi $x = (1, 0)$ e $f(y) = y_1$. Trova $m(r)$ per $r \ne 1$.
3. Dove si usa, nella dimostrazione del @thm:sptr-nonempty, l'ipotesi $X \ne \{0\}$? Che cos'è $\sigma(T)$ per l'unico operatore su $X = \{0\}$?
:::
