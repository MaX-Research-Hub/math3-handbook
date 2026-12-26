---
title: Le funzioni monotone
source: content/N6-measure/10-differentiation/07-ldiff-monotone.md
source_hash: "89c07ca7"
translator: agent
reviewed_by: ""
---

Una funzione crescente può avere una quantità numerabile di salti e può crescere su un insieme di misura nulla, come fa la funzione di Cantor. Lebesgue dimostrò che è comunque derivabile quasi ovunque. Noi lo dimostriamo con le misure: la derivata di $F$ è la densità della misura $\mu_F$, e la parte singolare di $\mu_F$ non aggiunge nulla.

::: proposition prop:ldiff-measure-derivative (Derivate di misure sulla retta)
Sia $\nu$ una misura di Borel su $\mathbb{R}$ finita sugli insiemi limitati, con la decomposizione di Lebesgue $\nu = g \cdot m + \lambda$, dove $\lambda \perp m$ (@thm:radn-lebesgue-decomposition, @thm:radn-radon-nikodym). Allora per quasi ogni $x$,
$$ \lim_{k \to \infty} \frac{\nu(E_k)}{m(E_k)} = g(x) $$
per ogni successione di insiemi di Borel $E_k$ che si restringe bene a $x$.
:::

::: proof
Qui $g \ge 0$ è localmente integrabile, poiché $\nu$ è finita sugli insiemi limitati. Per la @prop:ldiff-nicely, $\int_{E_k} g / m(E_k) \to g(x)$ in ogni punto di Lebesgue di $g$. Se $E_k \subseteq B(x, r_k)$ con $m(E_k) \ge \kappa \, m(B(x, r_k))$, allora $\lambda(E_k) / m(E_k) \le \lambda(B(x, r_k)) / (2 \kappa r_k)$. Dunque basta mostrare che $\lambda(B(x, r)) / 2r \to 0$ per $r \to 0$ per quasi ogni $x$.

Esiste un insieme di misura nulla $Z$ con $\lambda(\mathbb{R} \setminus Z) = 0$. Fissa $\alpha > 0$ e un intervallo aperto limitato $J$, e sia $F_\alpha$ l'insieme dei punti $x \in J \setminus Z$ con $\limsup_{r \to 0} \lambda(B(x, r)) / 2r > \alpha$. Sia $\varepsilon > 0$. Per il @thm:omeas-stieltjes e il @thm:omeas-extension, $\lambda = \mu_H$ per una funzione $H$ crescente e continua a destra, e $\lambda(J \setminus Z) = 0$ è l'estremo inferiore di $\sum_i (H(b_i) - H(a_i))$ sui ricoprimenti di $J \setminus Z$ con intervalli $(a_i, b_i]$. Prendi un ricoprimento di questo tipo con somma minore di $\varepsilon$, e ingrandisci ogni $(a_i, b_i]$ in $(a_i, b_i + \eta_i)$ con $H(b_i + \eta_i) - H(b_i) < 2^{-i} \varepsilon$. L'unione, ristretta a $J$, è un aperto $U \supseteq J \setminus Z$ con $\lambda(U) < 2\varepsilon$.

Ogni $x \in F_\alpha$ è il centro di una palla $B(x, r) \subseteq U$ con $r \le 1$ e $\lambda(B(x, r)) > 2 \alpha r$. La parte 2 del @thm:ldiff-vitali-lemma dà tra queste palle una successione di palle disgiunte $B_1, B_2, \dots$, di raggi $r_i$, con $F_\alpha \subseteq \bigcup_i 5B_i$. Dunque
$$ m^*(F_\alpha) \le \sum_i 10 r_i \le \frac{5}{\alpha} \sum_i \lambda(B_i) \le \frac{5}{\alpha} \lambda(U) < \frac{10 \varepsilon}{\alpha} . $$
Quindi $F_\alpha$ ha misura nulla. L'unione di $Z$ e degli insiemi $F_\alpha$ per $\alpha = 1, \frac12, \dots$ e $J = (-j, j)$ ha misura nulla, e fuori da questa unione si ha $\lambda(B(x, r)) / 2r \to 0$.
:::

La dimostrazione su $\mathbb{R}^n$ è la stessa, purché $\lambda$ sia esternamente regolare. Il Capitolo 12 mostra che ogni misura di Borel su $\mathbb{R}^n$ finita sugli insiemi limitati è esternamente regolare.

::: theorem thm:ldiff-monotone (Teorema di Lebesgue sulle funzioni monotone)
1. Sia $F : [a, b] \to \mathbb{R}$ crescente. Allora $F$ è derivabile quasi ovunque, $F' \ge 0$ è integrabile, e
$$ \int_a^b F'(x) \, dx \le F(b) - F(a) . $$ {#eq:ldiff-monotone}
2. Ogni $F \in BV[a, b]$ è derivabile quasi ovunque, con $F' \in L^1[a, b]$.
:::

::: proof
Sia dapprima $F$ continua a destra. Poniamo $F = F(a)$ a sinistra di $a$ e $F = F(b)$ a destra di $b$, e scriviamo $\mu_F = g \cdot m + \lambda$ come nella @prop:ldiff-measure-derivative. Per $h_k \downarrow 0$ gli intervalli $(x, x + h_k]$ e $(x - h_k, x]$ si restringono bene a $x$ (@sec:ldiff-nicely), e $\mu_F$ loro assegna le masse $F(x + h_k) - F(x)$ e $F(x) - F(x - h_k)$. Quindi per quasi ogni $x$ entrambi i rapporti incrementali unilaterali tendono a $g(x)$, e $F'(x) = g(x)$. Inoltre $\int_a^b g \le \mu_F((a, b]) = F(b) - F(a)$.

Per una funzione crescente $F$ qualsiasi, sia $G(x) = F(x^+)$ per $a \le x < b$, e $G(b) = F(b)$. Allora $G$ è crescente e continua a destra, quindi $G$ è derivabile quasi ovunque. Inoltre $F(y^-) = G(y^-)$ e $F(y) \le G(y)$, perciò
$$ G(y^-) \le F(y) \le G(y) \qquad (a < y < b) . $$
Sia $x$ un punto in cui $F$ è continua, così che $F(x) = G(x)$, e in cui $G$ è derivabile. Tutti i punti tranne un insieme di misura nulla sono di questo tipo, poiché $F$ ha solo una quantità numerabile di salti (@thm:bv-jumps). Dato $\varepsilon > 0$, si ha $|G(z) - G(x) - G'(x)(z - x)| \le \varepsilon |z - x|$ per $z$ vicino a $x$, e con $z \uparrow y$ si ottiene la stessa stima per $G(y^-)$. Quindi $F(y)$ sta tra due numeri che distano al più $\varepsilon |y - x|$ da $G(x) + G'(x)(y - x)$, e $F'(x) = G'(x)$. Allora $\int_a^b F' \le G(b) - G(a) \le F(b) - F(a)$, poiché $G(a) \ge F(a)$.

La parte 2 segue dalla parte 1 e dal @thm:bv-jordan, poiché $F = F(a) + F_+ - F_-$ con $F_+$ e $F_-$ crescenti.
:::

La disuguaglianza @eq:ldiff-monotone può essere stretta per due motivi: i salti e una parte singolare continua. Per la funzione di Cantor, $\int_0^1 c' = 0 < 1$. La @fig:ldiff-monotone mostra i salti dell'@ex:bv-jumps. Per il @thm:ldiff-ftc, l'uguaglianza vale nell'@eq:ldiff-monotone su ogni intervallo esattamente quando $F$ è assolutamente continua.

::: figure fig:ldiff-monotone {fig=n6-ldiff-monotone width=0.95}
A sinistra: la funzione crescente $F(x) = \frac{x}{2} + \sum 2^{-j}$ dell'@ex:bv-jumps, con la somma sugli $j \ge 2$ con $\frac1j \le x$ (in nero), e l'integrale $\frac{x}{2}$ della sua derivata (a colori). A destra: i rapporti incrementali $(F(x + h) - F(x)) / h$ con $h = 0.01$. Valgono $\frac12$ tranne su intervalli brevi a sinistra dei salti, dove sono grandi (troncati a $6$). Dunque $F' = \frac12$ quasi ovunque, e $\int_0^1 F' = \frac12 < 1 = F(1) - F(0)$.
:::

::: check chk:ldiff-monotone
1. Sia $F = \mathbf{1}_{[1/2, 1]}$ su $[0, 1]$. Trova $F'$ quasi ovunque, e confronta $\int_0^1 F'$ con $F(1) - F(0)$.
2. Sia $F(x) = x + c(x)$ su $[0, 1]$, dove $c$ è la funzione di Cantor. Trova $\int_0^1 F'$.
3. Nella dimostrazione della @prop:ldiff-measure-derivative, perché usiamo la parte 2 del @thm:ldiff-vitali-lemma e non la parte 1?
:::
