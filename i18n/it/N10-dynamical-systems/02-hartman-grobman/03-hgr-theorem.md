---
title: Il teorema di Hartman-Grobman per le applicazioni
source: content/N10-dynamical-systems/02-hartman-grobman/03-hgr-theorem.md
source_hash: "d77d7f05"
translator: agent
reviewed_by: ""
---

Vicino a un punto di sella le orbite di un'applicazione si allontanano da quelle della sua parte lineare, come nella @fig:hgr-opening, ma lo schema resta lo stesso. Questa sezione dimostra che un omeomorfismo trasforma uno schema nell'altro. La dimostrazione segue il breve ragionamento di Pugh [@pugh1969]. Vale per applicazioni definite su tutto $\mathbb{R}^n$ che differiscono da un'applicazione lineare per un termine limitato e piccolo, e dà la coniugazione come punto fisso di una contrazione.

::: theorem thm:hgr-hartman-grobman (Teorema di Hartman-Grobman per le applicazioni)
Sia $f$ un'applicazione di classe $C^1$ da un aperto di $\mathbb{R}^n$ in $\mathbb{R}^n$ con un punto fisso iperbolico $p$, e sia $A = Df(p)$. Esistono intorni aperti $U$ di $p$ e $V$ di $0$ e un omeomorfismo $h \colon U \to V$ con $h(p) = 0$ e
$$ h(f(x)) = A \, h(x) \qquad \text{per ogni } x \in U \text{ con } f(x) \in U . $$ {#eq:hgr-conjugacy}
:::

La dimostrazione ha quattro passi. Primo: taglia $f$ in modo che diventi una piccola perturbazione di $A$ su tutto $\mathbb{R}^n$. Secondo: scrivi $h = I + u$ e trasforma l'@eq:hgr-conjugacy in un'equazione di punto fisso per $u$ in uno spazio di Banach. Terzo: risolvi l'equazione con una contrazione. Quarto: dimostra con l'unicità della soluzione che $h$ è un omeomorfismo.

## Passo 1: il troncamento

Porta $p$ in $0$ e scrivi $f(x) = Ax + F(x)$ con $F(0) = 0$ e $DF(0) = 0$. Fissa la funzione $\chi$ su $[0, \infty)$ con $\chi(s) = 1$ per $s \le 1$, $\chi(s) = 0$ per $s \ge 2$ e $\chi(s) = 1 - 3(s - 1)^2 + 2(s - 1)^3$ nel resto. È di classe $C^1$ e $|\chi'| \le \frac32$.

::: proposition prop:hgr-cutoff (Il troncamento)
Per ogni $\delta > 0$ esiste $r > 0$ con la proprietà seguente. Sia $\tilde F(x) = \chi(\lVert x \rVert_2 / r) F(x)$, prolungata con $0$ fuori dalla palla di raggio $2r$. Allora $\tilde F = F$ sulla palla di raggio $r$, $\tilde F(0) = 0$ e $\tilde F$ è limitata con costante di Lipschitz $\delta$ su $\mathbb{R}^n$.
:::

::: proof
Qui usiamo la norma euclidea $\lVert \cdot \rVert_2$. Sia $\eta(r) = \sup \{ \lVert DF(x) \rVert : \lVert x \rVert_2 \le 2r \}$, che tende a $0$ per $r \to 0$ poiché $DF$ è continua e $DF(0) = 0$. Sulla palla di raggio $2r$ la disuguaglianza del valor medio dà $\lVert F(x) \rVert_2 \le \eta(r) \lVert x \rVert_2 \le 2r \, \eta(r)$. Per la regola del prodotto, per $0 < \lVert x \rVert_2 < 2r$,
$$ \lVert D\tilde F(x) \rVert \le \frac{|\chi'|}{r} \lVert F(x) \rVert_2 + \chi \, \lVert DF(x) \rVert \le \frac{3}{2r} \cdot 2r \, \eta(r) + \eta(r) = 4 \eta(r) , $$
e $D\tilde F = 0$ all'esterno. Quindi $\tilde F$ è di classe $C^1$ con $\lVert D\tilde F \rVert \le 4 \eta(r)$ ovunque, e la disuguaglianza del valor medio dà la costante di Lipschitz $4 \eta(r)$. Scegli $r$ tale che $4 \eta(r) \le \delta$. La stima $\lVert \tilde F \rVert_2 \le 2r \eta(r)$ vale ovunque.
:::

L'applicazione $\tilde f = A + \tilde F$ coincide con $f$ vicino a $0$ e con $A$ lontano (@fig:hgr-cutoff). Un cambio di norma moltiplica la costante di Lipschitz al più per un fattore fisso, quindi possiamo chiedere che la costante di Lipschitz sia $\delta$ nella norma adattata ad $A$.

::: figure fig:hgr-cutoff {fig=n10-hgr-cutoff panels=2 width=1.0}
(a) La funzione di troncamento $\chi$. (b) La seconda coordinata di $f(x, 0) = (x/2, x^2)$ per l'applicazione $f(x, y) = (x/2, 2y + x^2)$, e quella del suo troncamento $\tilde f$ con $r = 0.5$, che coincide con $f$ per $|x| \le 0.5$ e con la parte lineare per $|x| \ge 1$.
:::

## Passo 2: l'equazione della coniugazione

D'ora in poi $A$ è iperbolica, $\lVert \cdot \rVert$ è una norma adattata con costante $\lambda < 1$ del @thm:hgr-adapted-norm, e $x_s$ e $x_u$ sono le parti di $x$ in $E^s$ e $E^u$. Sia $C_b$ lo spazio delle applicazioni limitate e continue $u \colon \mathbb{R}^n \to \mathbb{R}^n$ con la norma $\lVert u \rVert_\infty = \sup_x \lVert u(x) \rVert$. È uno spazio di Banach per il @thm:nsp-ck-banach, applicato a ogni coordinata.

::: lemma lem:hgr-perturbation-homeomorphism (Piccole perturbazioni sono omeomorfismi)
Sia $F \colon \mathbb{R}^n \to \mathbb{R}^n$ con costante di Lipschitz $\delta$, con $\delta \lVert A^{-1} \rVert < 1$. Allora $f = A + F$ è un omeomorfismo di $\mathbb{R}^n$.
:::

::: proof
L'equazione $f(x) = z$ significa $x = A^{-1}(z - F(x))$. Il secondo membro è una contrazione in $x$ con costante $\lVert A^{-1} \rVert \delta < 1$, quindi per il @thm:cmap-banach ha una e una sola soluzione $x = f^{-1}(z)$. Se $x = f^{-1}(z)$ e $x' = f^{-1}(z')$, allora $\lVert x - x' \rVert \le \lVert A^{-1} \rVert (\lVert z - z' \rVert + \delta \lVert x - x' \rVert)$, quindi $f^{-1}$ è di Lipschitz con costante $\lVert A^{-1} \rVert / (1 - \lVert A^{-1} \rVert \delta)$.
:::

Il cuore della dimostrazione è un enunciato su due perturbazioni di $A$ insieme.

::: lemma lem:hgr-unique (Coniugazioni di perturbazioni)
Esiste un $\delta_0 > 0$ con la proprietà seguente. Siano $F$ e $G$ applicazioni limitate e continue di $\mathbb{R}^n$ con costante di Lipschitz $\delta \le \delta_0$ nella norma adattata, e siano $f = A + F$ e $g = A + G$. Allora esiste un unico $u \in C_b$ tale che $h = I + u$ soddisfi
$$ h \circ f = g \circ h . $$ {#eq:hgr-two-maps}
:::

::: proof
Prendi $\delta_0 > 0$ con $\delta_0 \lVert A^{-1} \rVert < 1$ e $\lambda + \delta_0 < 1$. Per il @lem:hgr-perturbation-homeomorphism, $f$ è un omeomorfismo. Con $h = I + u$, i due membri dell'@eq:hgr-two-maps sono $Ax + F(x) + u(f(x))$ e $Ax + Au(x) + G(x + u(x))$, quindi l'equazione dice
$$ A \, u(x) = u(f(x)) + F(x) - G(x + u(x)) . $$
Scrivi $\Phi(u)(x) = F(x) - G(x + u(x))$, un'applicazione limitata e continua, e dividi l'equazione nelle sue parti in $E^s$ e $E^u$. Su $E^u$ applica $A^{-1}$; su $E^s$ sostituisci $x$ con $f^{-1}(x)$. L'equazione diventa $u = T(u)$ con
$$ T(u)_s = A \, u_s \circ f^{-1} - \Phi(u)_s \circ f^{-1}, \qquad T(u)_u = A^{-1} \big( u_u \circ f + \Phi(u)_u \big) . $$ {#eq:hgr-operator}
Le due parti sono limitate e continue, quindi $T$ manda $C_b$ in se stesso. Per $u, v \in C_b$ vale $\lVert \Phi(u)(x) - \Phi(v)(x) \rVert \le \delta \lVert u(x) - v(x) \rVert$, e le proiezioni hanno norma al più $1$. Quindi l'@eq:hgr-adapted dà
$$ \lVert T(u)_s - T(v)_s \rVert_\infty \le (\lambda + \delta) \lVert u - v \rVert_\infty , \qquad \lVert T(u)_u - T(v)_u \rVert_\infty \le \lambda (1 + \delta) \lVert u - v \rVert_\infty . $$
Le due costanti sono minori di $1$. Quindi $T$ è una contrazione di $C_b$ e per il @thm:cmap-banach ha uno e un solo punto fisso.
:::

## Passo 3: la coniugazione è un omeomorfismo

::: proof (del @thm:hgr-hartman-grobman)
Sia $\delta \le \delta_0$ e sia $\tilde f = A + \tilde F$ il troncamento della @prop:hgr-cutoff, con $\tilde f = f$ su una palla $W$ intorno a $0$. Per il @lem:hgr-unique con $(F, G) = (\tilde F, 0)$ esiste $h_1 = I + u_1$ con $h_1 \circ \tilde f = A \circ h_1$. Con $(F, G) = (0, \tilde F)$ esiste $h_2 = I + u_2$ con $h_2 \circ A = \tilde f \circ h_2$. Allora
$$ (h_1 \circ h_2) \circ A = h_1 \circ \tilde f \circ h_2 = A \circ (h_1 \circ h_2) , $$
e $h_1 \circ h_2 = I + u_2 + u_1 \circ h_2$ è l'identità più un'applicazione limitata e continua. Anche l'identità soddisfa questa equazione, quindi l'unicità nel @lem:hgr-unique con $F = G = 0$ dà $h_1 \circ h_2 = I$. Allo stesso modo $h_2 \circ h_1 \circ \tilde f = h_2 \circ A \circ h_1 = \tilde f \circ h_2 \circ h_1$, e l'unicità con $F = G = \tilde F$ dà $h_2 \circ h_1 = I$. Quindi $h = h_1$ è un omeomorfismo di $\mathbb{R}^n$ con inverso $h_2$.

Il punto $h(0)$ soddisfa $A h(0) = h(\tilde f(0)) = h(0)$, e $A$ non ha autovalore $1$, quindi $h(0) = 0$. Sia $U = W$ e $V = h(W)$. Per $x \in U$ vale $f(x) = \tilde f(x)$, quindi $h(f(x)) = A h(x)$.
:::

Il teorema dice che vicino a un punto fisso iperbolico l'applicazione è una copia della sua parte lineare, vista attraverso un cambio continuo di coordinate. Quindi le orbite di $f$ vicino a $p$ si comportano come le orbite di $A$ nella @prop:hgr-splitting. I punti le cui orbite restano vicino a $p$ e tendono a $p$ formano l'immagine $h^{-1}(E^s \cap V)$, una varietà topologica di dimensione quella di $E^s$. Il Capitolo 3 mostra che è liscia.

## Calcolo della coniugazione

Con $G = 0$ l'equazione è lineare in $u$: $\Phi(u) = F$ non dipende da $u$. Le iterate $T^k(0)$ sono le somme parziali di due serie. L'@eq:hgr-operator, applicata più volte, dà
$$ u_u(x) = \sum_{k \ge 0} A^{-(k+1)} F_u\big(f^k(x)\big), \qquad u_s(x) = -\sum_{k \ge 1} A^{k-1} F_s\big(f^{-k}(x)\big) . $$ {#eq:hgr-series}
La parte instabile di $h$ si calcola lungo l'orbita in avanti di $x$, e la parte stabile lungo quella all'indietro, ciascuna con pesi in progressione geometrica.

::: algorithm alg:hgr-conjugacy (La coniugazione di una sella piana)
1. In ingresso: moltiplicatori $|\lambda_s| < 1 < |\lambda_u|$, un'applicazione limitata $F$ con piccola costante di Lipschitz, tale che $f(z) = (\lambda_s z_0, \lambda_u z_1) + F(z)$; un punto $z$; un numero $n$ di termini.
2. Poni $u_1 \leftarrow 0$, $w \leftarrow z$, $q \leftarrow 1/\lambda_u$. Ripeti $n$ volte: $u_1 \leftarrow u_1 + q F_1(w)$, $w \leftarrow f(w)$, $q \leftarrow q / \lambda_u$.
3. Poni $u_0 \leftarrow 0$, $w \leftarrow z$, $q \leftarrow 1$. Ripeti $n$ volte: $w \leftarrow f^{-1}(w)$, trovato con l'iterazione $w \leftarrow A^{-1}(z' - F(w))$ del @lem:hgr-perturbation-homeomorphism; $u_0 \leftarrow u_0 - q F_0(w)$, $q \leftarrow q \lambda_s$.
4. In uscita: $h(z) = (z_0 + u_0, z_1 + u_1)$, con l'errore nell'uguaglianza $h(f(z)) = A h(z)$ come controllo.
:::

```go file=examples/N10/linearize/linearize.go region=conjugacy
var u0, u1 float64
w, q := z, 1/m.Lu
for k := 0; k < n; k++ { // forward orbit: unstable part
    u1 += m.F(w)[1] * q
    w, q = m.Map(w), q/m.Lu
}
w, p := z, 1.0
for k := 1; k <= n; k++ { // backward orbit: stable part
    w = m.Inverse(w)
    u0 -= p * m.F(w)[0]
    p *= m.Ls
}
return Vec{z[0] + u0, z[1] + u1}
```

Gli errori di troncamento sono dell'ordine di $|\lambda_u|^{-n}$ e $|\lambda_s|^n$. Per l'applicazione $f(x, y) = (x/2, 2y + x^2)$ le serie si possono sommare a mano. Solo la seconda componente di $F$ è diversa da zero, e $f^k(x, y)$ ha prima componente $x/2^k$, quindi
$$ u_u(x, y) = \sum_{k \ge 0} \frac{(x/2^k)^2}{2^{k+1}} = \frac{x^2}{2} \sum_{k \ge 0} 8^{-k} = \frac{4x^2}{7} , $$
e $h(x, y) = (x, y + \frac47 x^2)$. Infatti $h(f(x, y)) = (x/2, 2y + x^2 + \frac17 x^2) = (x/2, 2(y + \frac47 x^2))$. La funzione $F$ non è limitata qui, ma le serie convergono comunque, e il pacchetto `linearize` verifica questo caso con un errore di $10^{-12}$. La @fig:hgr-conjugacy-grid mostra la coniugazione di una sella con una perturbazione limitata.

::: figure fig:hgr-conjugacy-grid {fig=n10-hgr-conjugacy-grid panels=2 width=1.0}
La coniugazione dell'@alg:hgr-conjugacy per $f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$. (a) Una griglia quadrata. (b) La sua immagine con $h$. Una retta si piega dove le orbite dei suoi punti passano per il disco di raggio $2$ (tratteggiato), fuori dal quale $f$ è lineare. L'errore in $h(f(z)) = A h(z)$ sulla griglia è inferiore a $10^{-12}$.
:::

::: check chk:hgr-theorem
1. Nel @lem:hgr-unique, perché $f$ deve essere un omeomorfismo perché $T$ sia definita?
2. Per $f(x, y) = (x/2 + y^2, 2y)$, somma la serie dell'@eq:hgr-series per trovare $h$.
3. Sia $A = \operatorname{diag}(\frac12, 2)$ e $F = 0$. Quali sono le soluzioni $h = I + u$ con $u \in C_b$ dell'equazione $h \circ A = A \circ h$?
:::
