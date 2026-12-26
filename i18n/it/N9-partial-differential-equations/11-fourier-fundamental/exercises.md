---
title: Esercizi
source: content/N9-partial-differential-equations/11-fourier-fundamental/exercises.md
source_hash: "5fa0b2fd"
translator: agent
reviewed_by: ""
---

::: exercise exr:pfs-symbols {level=1}
(Il simbolo e i suoi zeri reali) Trova il simbolo e i suoi zeri reali per $\frac{d}{dx} + 2$ su $\mathbb{R}$, per $\Delta^2$ su $\mathbb{R}^n$, per $\partial_x\partial_y$ e $\partial_x + i\partial_y$ su $\mathbb{R}^2$, e per $i\partial_t + \Delta$ e $\partial_t^2 - \Delta + \mu^2$ su $\mathbb{R}^n \times \mathbb{R}$ con $\mu > 0$. La variabile duale di $t$ è $\tau$.
:::

::: exercise exr:pfs-first-order {level=1}
(Soluzioni fondamentali di equazioni del primo ordine) Sia $a \in \mathbb{R}$. Trova una soluzione fondamentale di $\frac{d}{dx} + a$ con supporto in $[0, \infty)$ e una con supporto in $(-\infty, 0]$. Quale delle due è temperata?
:::

::: exercise exr:pfs-third-order {level=1}
(Relazione di dispersione per un'equazione del terzo ordine) Trova la relazione di dispersione di $u_t + u_{xxx} = 0$ sulla retta, la velocità di fase e la velocità di gruppo. In quale direzione si muovono i pacchetti?
:::

::: exercise exr:pfs-heat-semigroup {level=1}
(Trasformata del nucleo del calore) Scrivi la trasformata di $K_t$. Usala per dimostrare che $\int K_t \, dx = 1$ e che $K_s * K_t = K_{s+t}$ per $s, t > 0$.
:::

::: exercise exr:pfs-exponential {level=2}
(Soluzioni fondamentali di equazioni del secondo ordine) Sia $a > 0$. Trova la soluzione fondamentale di $\frac{d^2}{dx^2} - a^2$ su $\mathbb{R}$ che tende a $0$ per $\pm\infty$ e quella con supporto in $[0, \infty)$. Qual è la loro differenza?
:::

::: exercise exr:pfs-heat-proof {level=2}
Dimostra la parte 1 della @prop:pfs-heat con la trasformata in $x$, come nei Passi 5 e 6 della dimostrazione del @thm:pfs-wave.
:::

::: exercise exr:pfs-complex {level=2}
(Soluzione fondamentale dell'operatore di Cauchy-Riemann) Dimostra senza usare il logaritmo che $E = \frac{1}{2\pi(x + iy)}$ soddisfa $(\partial_x + i\partial_y)E = \delta$. Usa coordinate polari.
:::

::: exercise exr:pfs-difference {level=2}
(Differenza di due soluzioni fondamentali) 1. Dimostra che due soluzioni fondamentali di $P(\partial)$ differiscono per una soluzione di $P(\partial)u = 0$, e che ogni $u$ di questo tipo compare come differenza. Trova tutte le soluzioni fondamentali di $\frac{d^2}{dx^2}$.
2. Dimostra che $E$ dell'@eq:pfs-heat è l'unica soluzione fondamentale in avanti temperata di $\partial_t - \Delta$. Qual è il supporto della trasformata della differenza di due di queste?
:::

::: exercise exr:pfs-tensor {level=2}
(Prodotto tensoriale di soluzioni fondamentali) Siano $E_1$ ed $E_2$ funzioni localmente integrabili su $\mathbb{R}$ tali che $P_1(\frac{d}{dx})E_1 = \delta$ e $P_2(\frac{d}{dx})E_2 = \delta$. Dimostra che $E_1(x)E_2(y)$ è una soluzione fondamentale di $P_1(\partial_x)P_2(\partial_y)$ su $\mathbb{R}^2$. Trova una soluzione fondamentale di $\partial_x\partial_y$.
:::

::: exercise exr:pfs-laplace-proof {level=3}
Dimostra la parte 2 della @prop:pfs-laplace. Studia $m(t) = \int K_t\varphi \, dx$ per una funzione test $\varphi$.
:::

::: exercise exr:pfs-bilaplacian {level=3}
(Soluzioni fondamentali del bilaplaciano) Dimostra che $-\frac{|x|}{8\pi}$ è una soluzione fondamentale di $\Delta^2$ su $\mathbb{R}^3$. Trova una soluzione fondamentale radiale su $\mathbb{R}^5$ della forma $c|x|^{-1}$.
:::

::: exercise exr:pfs-three-weights {level=3}
(Pesi per tre nodi) Sia $m = 2$ nel @lem:pfs-weights.

1. Verifica le tre somme con un calcolo diretto e dimostra che $\sum_j a_j\lambda_j^3 = \lambda_0 + \lambda_1 + \lambda_2$.
2. Usa l'@eq:pfs-wagner con $\eta = 1$ e $\lambda_j$ positivi per $\frac{d^2}{dx^2}$. Quale soluzione fondamentale trovi?
:::

::: exercise exr:pfs-plane-wave {level=3}
(Onde piane in due dimensioni) Dimostra la parte 1 del @thm:pfs-wave per $n = 2$ senza usare la sfera: porta $\xi$ sul primo asse e integra prima rispetto a $x_2$. Scrivi poi come integrali la soluzione di $u_{tt} = \Delta u$ su $\mathbb{R}^2$ con $u = g$, $u_t = h$ per $t = 0$ e $g, h \in \mathcal{S}(\mathbb{R}^2)$ per $t > 0$.
:::

::: exercise exr:pfs-liouville {level=3}
(Teorema di Liouville per equazioni a coefficienti costanti) 1. Sia il simbolo di $P(\partial)$ su $\mathbb{R}^n$ privo di zeri reali tranne forse $\xi = 0$. Dimostra che ogni soluzione temperata di $P(\partial)u = 0$ è un polinomio.
2. Sia $u$ armonica su $\mathbb{R}^n$ con $|u(x)| \le C(1 + |x|)^N$. Dimostra che $u$ è un polinomio di grado al più $N$.
:::

::: exercise exr:pfs-malgrange1956 {level=4 source=malgrange1956}
(Prima dimostrazione di Malgrange-Ehrenpreis) Le prime dimostrazioni di Malgrange e di Ehrenpreis [@ehrenpreis1954] partono da una stima su $P(\partial)\varphi$ e usano il teorema di Hahn-Banach. Ecco una stima di questo tipo. Sia $P$ di grado $m$ con $P_m(\eta) \ne 0$ per qualche $\eta \in \mathbb{R}^n$.

1. Sia $p(z)$ un polinomio di grado $m$ in una variabile con coefficiente direttivo $a$, e sia $F$ olomorfa su $\mathbb{C}$. Dimostra che $|aF(0)| \le \frac{1}{2\pi} \int_0^{2\pi} |p(e^{i\theta})F(e^{i\theta})| \, d\theta$. Il polinomio $z^m \, \overline{p(1/\bar z)}$ ha lo stesso modulo sulla circonferenza unitaria.
2. Sia $\varphi \in C_c^\infty(\mathbb{R}^n)$ uguale a $0$ per $|x| > R$. Applica la parte 1 a $p(z) = P(2\pi i\xi + z\eta)$ e $F(z) = \int \varphi(x) e^{-(2\pi i\xi + z\eta) \cdot x} \, dx$, e dimostra che $|P_m(\eta)| \, \lVert\varphi\rVert_{L^2} \le e^{|\eta|R} \, \lVert P(\partial)\varphi \rVert_{L^2}$.
3. Sia $U$ limitato e aperto e $f \in L^2(U)$. Usa la parte 2 per $P(-\partial)$ per trovare $u \in L^2(U)$ tale che $P(\partial)u = f$ nel senso delle distribuzioni.
:::

::: exercise exr:pfs-lewy1957 {level=4 source=lewy1957}
(Teorema di Lewy) Sia $z = x + iy$ e $L = \partial_x + i\partial_y - 2iz\partial_t$ su $\mathbb{R}^3$. Supponi che $u$ sia di classe $C^1$ in un intorno di $0$ e che $Lu = \psi'(t)$ dove $\psi$ è una funzione reale di classe $C^1$.

1. Per $r > 0$ piccolo, poni $V(r^2, t) = \int_{|z| = r} u(x, y, t) \, dz$. Dimostra che $V_s = i\pi\psi' + iV_t$ con $s = r^2$.
2. Dimostra che $V + \pi\psi$ è olomorfa in $t + is$ per $s > 0$, continua fino a $s = 0$ e lì reale. Concludi per riflessione che $\psi$ è analitica in un intorno di $0$.
3. Trova una funzione regolare $f$ per cui $Lu = f$ non ha soluzioni di classe $C^1$ in un intorno di $0$.
:::

::: exercise exr:pfs-period {level=2 compute=true}
(Il periodo nel metodo spettrale) Risolvi l'equazione del calore con $g = e^{-x^2}$ con l'@alg:pfs-spectral usando $N = 256$ e $t = 1$.

1. Calcola l'errore massimo sulla griglia per $\ell = 8, 12, 16, 20$ e confrontalo con l'@eq:pfs-period-error.
2. Calcola l'errore in $x = 0$ per $\ell = 8$. Quali copie lo causano?
3. Quale periodo sceglieresti per $t = 4$ con un errore minore di $10^{-6}$?
:::

::: exercise exr:pfs-lean {level=2 lean=true}
(Verifica formale in Lean) In Lean con Mathlib, siano $x$, $y$ e $z$ tre numeri reali distinti. Dimostra che i pesi del @lem:pfs-weights per $m = 2$ hanno somma $0$. Usa `field_simp` e `ring`.
:::

## Approfondimenti

- Due compagni trovano soluzioni fondamentali diverse dello stesso operatore. Come possono verificarle, e quale conviene usare?
- Il calore arriva subito dappertutto, il suono no. Dove lo vedi nelle immagini di $E$ e $W$?
- Perché un sasso in uno stagno fa anelli con lunghezze d'onda diverse, se l'urto non ha una lunghezza d'onda?
- Progetto: registra dieci secondi di una molla o di un filo teso colpito una sola volta. Costruisci un'immagine del tempo in funzione della frequenza con trasformate a finestra. Trova il tempo di arrivo di ciascuna frequenza e confronta la velocità di gruppo con il modello $u_{tt} + a^2 u_{xxxx} = 0$.
