---
title: Prodotti e prodotti distorti
source: content/G8-riemannian-geometry/01-riemannian-metrics/03-rmet-warped.md
source_hash: "a3627438"
translator: agent
reviewed_by: ""
---

Siano $(B, g_B)$ e $(F, g_F)$ varietà riemanniane. Lo spazio tangente di $B \times F$ in $(b, x)$ è $T_bB \oplus T_xF$, e la metrica prodotto $g_B \oplus g_F$ soddisfa $|(v, w)|^2 = |v|^2 + |w|^2$. Il toro della @sec:rmet-opening è $S^1 \times S^1$, e il cilindro è $S^1 \times \mathbb{R}$. Ora facciamo dipendere la dimensione di $F$ dal punto di $B$.

::: definition def:rmet-warped-product (Prodotto distorto)
Sia $f \colon B \to (0, \infty)$ una funzione liscia. Il **prodotto distorto** $B \times_f F$ è la varietà $B \times F$ munita della metrica $g = g_B + f^2 g_F$, cioè $|(v, w)|^2 = |v|^2 + f(b)^2 |w|^2$ in $(b, x)$. La funzione $f$ è detta funzione di distorsione.
:::

L'insieme $\{ b \} \times F$ è una copia di $F$ con tutte le lunghezze moltiplicate per $f(b)$. È ortogonale a $B \times \{ x \}$, una copia di $B$.

Lontano dall'asse, ogni superficie di rotazione è un prodotto distorto. Se $r$ è la lunghezza lungo la curva generatrice e $f(r)$ è la distanza dall'asse, la sua metrica è $dr^2 + f(r)^2 d\theta^2$, con $B$ un intervallo o una circonferenza e $F = S^1$. La sua curvatura gaussiana è $K = -\frac{f''}{f}$ (@prop:gcv-revolution). La @fig:rmet-warped mostra tre casi.

::: figure fig:rmet-warped {fig=g8-rmet-warped width=1.0}
Tre metriche $dr^2 + f(r)^2 d\theta^2$. Da (a) a (c): le funzioni di distorsione $\sin r$, $\sqrt{1 + r^2}$ e $e^{-r}$. Da (d) a (f): superfici di rotazione con queste metriche. La sfera ha $K = 1$, il catenoide ha $K = -\frac{1}{(1 + r^2)^2}$ e la pseudosfera ha $K = -1$.
:::

Possiamo anche moltiplicare $g$ per una funzione positiva. Le metriche $e^{2u} g$ con $u \in C^\infty(M)$ formano la classe conforme di $g$. Misurano gli stessi angoli di $g$. Nella carta stereografica la metrica rotonda è conforme a quella piatta, con fattore $\frac{4}{(1 + u^2 + v^2)^2}$ (@prop:tlie-round-metric).

## Metriche rotazionali

Scrivi $x \in \mathbb{R}^n \setminus \{ 0 \}$ come $x = r\omega$ con $r = |x|$ e $\omega \in S^{n-1}$, e sia $ds^2$ la metrica rotonda di $S^{n-1}$. Il differenziale $dr \, \omega + r \, d\omega$ di $x$ ha parti ortogonali, quindi la metrica piatta è $dr^2 + r^2 ds^2$.

::: definition def:rmet-rotational (Metrica rotazionale)
Sia $n \ge 2$, $0 < b \le \infty$, e sia $f \colon (0, b) \to (0, \infty)$ liscia. La **metrica rotazionale** con profilo $f$ è la metrica
$$ g = dr^2 + f(r)^2 \, ds^2 $$ {#eq:rmet-rotational}
sulla palla privata dell'origine $\{ x \in \mathbb{R}^n : 0 < |x| < b \}$, in coordinate polari.
:::

Per quali $f$ questa metrica si estende a una metrica liscia sulla palla intera? La risposta richiede un fatto sulle funzioni pari.

::: lemma lem:rmet-even (Funzioni pari della distanza)
Sia $\varphi \colon (-b, b) \to \mathbb{R}$ liscia e pari. Allora $x \mapsto \varphi(|x|)$ è liscia sulla palla $|x| < b$ di $\mathbb{R}^n$, e $\varphi(r) = \varphi(0) + r^2 \chi(r)$ con $\chi$ funzione liscia e pari.
:::

::: proof
Poiché $\varphi'$ è dispari, $\varphi'(0) = 0$, e $\varphi_1(r) = \int_0^1 \varphi''(rs) \, ds$ è liscia e pari con $\varphi'(r) = r\varphi_1(r)$. Sia $\Phi(x) = \varphi(|x|)$. Dimostriamo per induzione su $k$ che $\Phi$ è di classe $C^k$ per ogni $\varphi$ pari. È continua. Per $x \ne 0$,
$$ \frac{\partial \Phi}{\partial x_i} = \varphi'(|x|) \frac{x_i}{|x|} = x_i \, \varphi_1(|x|) . $$ {#eq:rmet-even-derivative}
In $x = 0$ le derivate parziali sono $0$, poiché $\varphi'(0) = 0$, quindi l'@eq:rmet-even-derivative vale anche lì. Se l'enunciato vale per $k$, allora $\varphi_1(|x|)$ è di classe $C^k$, quindi tutte le derivate parziali di $\Phi$ lo sono, e $\Phi$ è di classe $C^{k+1}$. Infine, la formula di Taylor dà $\chi(r) = \int_0^1 (1 - s) \varphi''(rs) \, ds$, che è liscia e pari.
:::

::: proposition prop:rmet-rotational (Regolarità nel centro)
La metrica rotazionale @eq:rmet-rotational si estende a una metrica liscia sulla palla $\{ |x| < b \}$ esattamente quando $f$ si estende a una funzione dispari liscia su $(-b, b)$ con $f'(0) = 1$.
:::

::: proof
Sia $x = r\omega \ne 0$ e $v \in \mathbb{R}^n$. La parte radiale di $v$ è $\frac{x \cdot v}{r}$, e la parte tangente alla sfera ha nella metrica piatta il quadrato $r^2 ds^2(v, v) = |v|^2 - \frac{(x \cdot v)^2}{r^2}$. Quindi, posto $\varphi(r) = \frac{f(r)^2}{r^2}$,
$$ g_x(v, v) = \frac{(x \cdot v)^2}{r^2} + \varphi(r) \Big( |v|^2 - \frac{(x \cdot v)^2}{r^2} \Big) = \varphi(r) \, |v|^2 + \frac{1 - \varphi(r)}{r^2} (x \cdot v)^2 . $$ {#eq:rmet-cartesian}

Sia $f$ dispari con $f'(0) = 1$. Allora $\frac{f(r)}{r} = \int_0^1 f'(rs) \, ds$ è liscia, pari e uguale a $1$ in $0$. Quindi $\varphi$ si estende a una funzione liscia e pari con $\varphi(0) = 1$. Per il @lem:rmet-even, $\varphi(r) = 1 + r^2\chi(r)$, e $\varphi(|x|)$ e $\chi(|x|)$ sono lisce sulla palla. Per l'@eq:rmet-cartesian, $g_x(v, v) = \varphi(|x|)|v|^2 - \chi(|x|)(x \cdot v)^2$, quindi le componenti di $g$ sono lisce. In $x = 0$ questa è $|v|^2$, che è definita positiva.

Viceversa, supponi che $g$ si estenda a una metrica liscia, e siano $e_1, e_2$ i primi due vettori della base standard. La funzione $\psi(t) = g_{te_1}(e_2, e_2)$, $|t| < b$, è liscia e positiva. Per $t \ne 0$, @eq:rmet-cartesian dà $\psi(t) = \varphi(|t|)$, quindi $\psi$ è pari. Sull'altro asse $g_{te_2}(e_2, e_2) = 1$ per $t \ne 0$, poiché $e_2$ è radiale lì. Tutte e due le funzioni sono continue in $t = 0$ con valore $g_0(e_2, e_2)$, quindi $\psi(0) = 1$. Quindi $\tilde{f}(t) = t \sqrt{\psi(t)}$ è liscia e dispari con $\tilde{f}'(0) = 1$, e $\tilde{f}(t) = t \cdot \frac{f(t)}{t} = f(t)$ per $t > 0$.
:::

::: example ex:rmet-cone (Coni)
Sia $f(r) = ar$ con $a > 0$ e $n = 2$. La metrica $dr^2 + a^2 r^2 d\theta^2$ è piatta, poiché con $\alpha = a\theta$ diventa $dr^2 + r^2 d\alpha^2$. Ma la circonferenza alla distanza $r$ dal centro ha lunghezza $2\pi a r$. Per $a < 1$ questo è il cono in $\mathbb{R}^3$ le cui generatrici formano l'angolo $\arcsin a$ con l'asse. Per la @prop:rmet-rotational la metrica è liscia in $0$ solo per $a = 1$, e allora è il piano. La @fig:rmet-cone mostra anche un profilo che arrotonda la punta.
:::

::: figure fig:rmet-cone {fig=g8-rmet-cone width=1.0}
Superfici con metrica $dr^2 + f(r)^2 d\theta^2$ per $0 \le r \le 2$. (a) $f(r) = \frac{r}{2}$, un cono le cui generatrici formano $30$ gradi con l'asse. (b) $f(r) = r$, il disco piatto. (c) Una calotta liscia con $f'(0) = 1$, che termina con la pendenza $f' = \frac12$ del cono.
:::

## Le tre metriche modello

Per $k \in \mathbb{R}$ sia $\mathrm{sn}_k$ la soluzione di $f'' + kf = 0$ con $f(0) = 0$ e $f'(0) = 1$. Quindi
$$ \mathrm{sn}_k(r) = \frac{\sin \sqrt{k} \, r}{\sqrt{k}} \ (k > 0) , \qquad \mathrm{sn}_0(r) = r , \qquad \mathrm{sn}_k(r) = \frac{\sinh \sqrt{-k} \, r}{\sqrt{-k}} \ (k < 0) . $$ {#eq:rmet-sn}
Ognuna è dispari con derivata $1$ in $0$. Quindi $dr^2 + \mathrm{sn}_k(r)^2 ds^2$ è una metrica liscia su una palla attorno a $0$ in $\mathbb{R}^n$, con $b = \frac{\pi}{\sqrt{k}}$ per $k > 0$ e $b = \infty$ altrimenti. Per $n = 2$ la sua curvatura è $-\frac{\mathrm{sn}_k''}{\mathrm{sn}_k} = k$ (@thm:egr-orthogonal).

Per $k = 0$ è la metrica di $\mathbb{R}^n$. Per $k = 1$ è la metrica di $S^n$ privata di un punto: l'applicazione $(r, \omega) \mapsto (\sin r \, \omega, \cos r)$ ha derivata $(\cos r \, \omega, -\sin r)$ rispetto a $r$, di lunghezza $1$, e dilata i vettori tangenti a $S^{n-1}$ del fattore $\sin r$. Per $k = -1$ è lo spazio iperbolico (@sec:rmet-hyperbolic).

In una metrica rotazionale $|v| \ge |dr(v)|$, con uguaglianza per $v$ radiale. Una curva da $0$ a $x$ ha un primo istante in cui raggiunge la sfera $r = |x|$. Fino a quell'istante la sua lunghezza è almeno $|x|$. Quindi il segmento radiale è una curva minima, e $d(0, x) = |x|$. Ogni punto di $S^n$ può essere il centro, per una rotazione. Quindi la distanza su $S^n$ è $\arccos(x \cdot y)$, e per $y = -x$ questo vale per continuità. G4 la trovò per $n = 2$.

La sfera ha due centri, $r = 0$ e $r = \pi$. In generale, una metrica $dr^2 + f(r)^2 ds^2$ su $0 < r < L$ si chiude in una metrica liscia su una sfera esattamente quando $f(r)$ e $f(L - r)$ soddisfano tutte e due la condizione della @prop:rmet-rotational.

::: check chk:rmet-warped
1. La metrica $dr^2 + \tanh^2 r \, ds^2$ è liscia in $r = 0$?
2. La metrica $dr^2 + (r + r^2)^2 \, ds^2$ è liscia in $r = 0$?
3. Sulla sfera unitaria, qual è la lunghezza della circonferenza dei punti alla distanza $\frac{\pi}{6}$ da un punto?
:::
