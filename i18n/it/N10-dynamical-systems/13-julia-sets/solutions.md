---
title: Soluzioni
source: content/N10-dynamical-systems/13-julia-sets/solutions.md
source_hash: "0f1d08a9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jul-quadratic
1. Qui $\alpha = 2$, $\beta = 4$, $\gamma = 1$, quindi $c = 2 + 2 - 4 = 0$, e $h(z) = 2z + 2$ dà $h(p(z)) = 4z^2 + 8z + 4 = h(z)^2$.
2. $R = 3$. Allora $f(2.5) = 3.25 > R$, mentre $2 \mapsto 1 \mapsto -2 \mapsto 1$ è limitata.
3. $f(-z) = f(z)$, quindi le orbite di $z$ e $-z$ coincidono già dal primo passo.
:::

::: answer chk:jul-examples
1. Per $z^2$: le radici di $z^3 = 1$ diverse da $1$, cioè $e^{\pm 2\pi i/3}$. Per $z^2 - 2$: le radici di $z^2 + z - 1$, cioè $(-1 \pm \sqrt5)/2$.
2. $w^2 - 3w + 1 = 0$ dà $w = (3 + \sqrt5)/2$; l'altra radice $(3 - \sqrt5)/2$ è il suo inverso.
3. $f^n(z) = h(w^{2^n})$ ha modulo almeno $|w|^{2^n} - |w|^{-2^n}$, che tende a $\infty$.
:::

::: answer chk:jul-basins
1. $f'(0) = 0$, e $\lambda = f'(0) f'(-1) = 0$. Tutti e due sono superattrattivi.
2. I punti fissi sono le radici di $z^2 - z + c$, la cui somma è $1$, quindi $2z_1 + 2z_2 = 2$.
3. La sua orbita è costante, quindi tende a un ciclo attrattivo solo se il punto appartiene al ciclo, ma allora sarebbe attrattivo.
:::

::: answer chk:jul-properties
1. $f^{-1}(0) = \{0\}$ per $c = 0$. Per $c = -1$, $f^{-1}(0) = \{1, -1\}$, e $1$ non appartiene all'insieme.
2. $P'(0)$ vale $0$ per $d \ge 2$, mentre la stima è $r^{d-1}$. Per $d = 1$ i due membri valgono $1$, quindi la stima è ottimale solo in questo caso.
3. $\beta = \frac12 + \sqrt{9/4} = 2$. Se $z \in [-2, 2]$, allora $z + 2 \in [0, 4]$ e $\pm\sqrt{z + 2} \in [-2, 2]$.
:::

::: answer chk:jul-mandelbrot
1. $c = -2$: $0, -2, 2, 2, \ldots$. $c = i$: $0, i, -1 + i, -i, -1 + i, \ldots$. Tutte e due sono limitate.
2. Per $c = 0$, $\lambda = 0$. Per $c = -3/4$, $\lambda^2 - 2\lambda - 3 = 0$ dà $\lambda = -1$ (oppure $3$, l'altro punto fisso).
3. No, poiché $\frac12 > \frac14$. L'orbita $\frac12, 0.75, 1.0625, 1.6289, 3.1533$ lascia $D_2$ al passo $5$.
:::

::: answer chk:jul-dichotomy
1. $c = i$ appartiene a $M$, quindi $K_i$ è connesso. $c = 3i$ no, quindi $K_{3i}$ è un insieme di Cantor, e per $|3i| = 3$ vale la dimostrazione del testo.
2. $V_0$ è contenuto nel semipiano aperto $H$ e $V_1$ in $-H$, che sono disgiunti.
3. Il punto fisso di $G_0$, che è il punto fisso di $f$ in $V_0$.
:::

## Esercizi

::: solution exr:jul-escape-3i
$R = 3$. Allora $|f(0)| = |3i| = 3$, che non supera $R$, e $f^2(0) = -9 + 3i$ ha modulo $\sqrt{90} = 9.4868 > 3$. Quindi $n = 2$ e $3i \notin M$. Per il @thm:jul-dichotomy, $K_{3i} = J_{3i}$ è un insieme di Cantor, e poiché $3 \ge 2.7247$ vale la dimostrazione del @thm:jul-cantor. Per $c = -2.1$, $R = 2.1$, $|f(0)| = 2.1$ non supera $R$, e $f^2(0) = 4.41 - 2.1 = 2.31 > 2.1$. Quindi di nuovo $n = 2$, $-2.1 \notin M$ e $K_{-2.1}$ è un insieme di Cantor. Qui $2.1 < 2.368034$, quindi non basta la dimostrazione del @thm:jul-cantor, nemmeno con l'estensione dell'@exr:jul-cantor-extend, ma il @thm:jul-dichotomy sì.
:::

::: solution exr:jul-orbit-i
$0 \mapsto i \mapsto -1 + i \mapsto -i \mapsto -1 + i$, poiché $(-1 + i)^2 = -2i$ e $(-i)^2 = -1$. L'orbita è limitata, quindi $0 \in K_i$ e $i \in M$. I punti fissi $z_\pm = \frac12 \pm \sqrt{\frac14 - i}$ hanno moltiplicatori $2z_\pm = 1 \pm \sqrt{1 - 4i}$. Il pacchetto Go dà i moduli $2.885147$ e $1.386411$. Sono maggiori di $1$, quindi i due punti fissi sono repulsivi e appartengono a $J_i$ per la @prop:jul-repelling.
:::

::: solution exr:jul-fixed-chebyshev
$z^2 - z - 2 = (z - 2)(z + 1)$. I moltiplicatori sono $f'(2) = 4$ e $f'(-1) = -2$, di modulo maggiore di $1$, quindi i due punti sono repulsivi e appartengono a $J_{-2}$ per la @prop:jul-repelling. $2 = 2\cos 0$ e $-1 = 2\cos(2\pi/3)$; in termini di angoli, $t = 0$ e $t = 2\pi/3$ sono fissi per $t \mapsto 2t$, a meno del segno.
:::

::: solution exr:jul-conjugacy
1. La @prop:jul-normal-form con $\alpha = 1$, $\beta = a$, $\gamma = b$ dà $h(z) = z + a/2$ e $c = b + a/2 - a^2/4$.
2. $\mu x(1 - x) = -\mu x^2 + \mu x$, quindi $\alpha = -\mu$, $\beta = \mu$, $\gamma = 0$, e $c = \mu/2 - \mu^2/4$. Allora $h(x) = -\mu x + \mu/2 = \mu(\frac12 - x)$.
3. $\mu$ e $2 - \mu$ danno lo stesso $c$. Quindi $f_\mu$ e $f_{2 - \mu}$ sono coniugate a $f_c$, e quindi tra loro, con l'applicazione affine $y = \frac12 - \mu(\frac12 - x)/(2 - \mu)$ per $\mu \ne 0, 2$.
4. $c = 1.6 - 2.56 = -0.96$, e $|c + 1| = 0.04 < 1/4$. Quindi $f_c$ ha un ciclo attrattivo di periodo $2$, e per la coniugazione lo ha anche l'applicazione logistica con $\mu = 3.2$, che sta tra $3$ e $1 + \sqrt6$.
:::

::: solution exr:jul-period-two
1. I due membri valgono $z^4 + 2cz^2 - z + c^2 + c$.
2. $c = -1$: $z^2 + z = 0$, il ciclo $0, -1$. $c = 0$: $z^2 + z + 1 = 0$, il ciclo $e^{2\pi i/3}, e^{4\pi i/3}$.
3. Una radice comune dei due fattori è radice della loro differenza $2z + 1$, quindi $z = -\frac12$ e $c = z - z^2 = -3/4$. Lì il secondo fattore è $(z + \frac12)^2$, e il punto fisso $-\frac12$ ha moltiplicatore $2 \cdot (-\frac12) = -1$.
4. Per $c = -2$ il secondo fattore è $z^2 + z - 1$, con radici $(-1 \pm \sqrt5)/2$, circa $0.618$ e $-1.618$. Tutte e due appartengono a $[-2, 2]$, come vuole il @thm:jul-chebyshev. In termini di angoli sono $2\cos(2\pi/5)$ e $2\cos(4\pi/5)$, scambiate da $t \mapsto 2t$, a meno del segno.
:::

::: solution exr:jul-disc-boundary
Il moltiplicatore è $4z_1 z_2 = 4(c + 1) = e^{i\theta}$. I valori reali sono $\theta = 0$, $c = -3/4$, dove il moltiplicatore è $1$ e il ciclo si fonde con il punto fisso $-\frac12$, e $\theta = \pi$, $c = -5/4$, dove il moltiplicatore è $-1$ e il ciclo raddoppia il periodo e passa a $4$. I due punti corrispondono a $\mu = 3$ e $\mu = 1 + \sqrt6$ della famiglia logistica.
:::

::: solution exr:jul-real-steps
Per la dimostrazione della @prop:jul-real-line, $x_n \ge n(c - \frac14)$, quindi $x_n > 2$ appena $n > 2/(c - \frac14)$. Per $c = 0.26$ la stima è di $201$ passi, mentre all'orbita ne bastano $30$. Per $c = \frac14 + 10^{-4}$ la stima è di $20001$ passi, contro $312$. La stima cresce come $1/\varepsilon$ e il numero effettivo come $\pi/\sqrt\varepsilon$. L'orbita passa quasi tutto il tempo vicino a $x = \frac12$, dove i passi sono vicini a $c - \frac14$.
:::

::: solution exr:jul-cardioid-third
Con $\lambda = e^{2\pi i/3}$, $c = \lambda/2 - \lambda^2/4 = -\frac18 + \frac{3\sqrt3}{8} i = -0.1250 + 0.6495 i$. Il coniglio sta sopra questo punto, nella parte di $M$ attaccata qui alla cardioide (@fig:jul-mandelbrot). Il suo punto fisso $\alpha$ ha perso la stabilità, ma il suo moltiplicatore ruota ancora di $0.333176$ di giro, vicino a $\frac13$. Questo si accorda con le tre parti di $K_c$ che si incontrano in $\alpha$ e che $f$ permuta.
:::

::: solution exr:jul-misiurewicz
Per l'@exr:jul-orbit-i l'orbita di $0$ arriva a $-1 + i$ al passo $2$ e poi alterna $-1 + i$ e $-i$. Il moltiplicatore di questo ciclo è $4(-1 + i)(-i) = 4(1 + i)$, di modulo $4\sqrt2 = 5.657$, quindi il ciclo è repulsivo. Se $f_i$ avesse un ciclo attrattivo, l'orbita di $0$ tenderebbe a questo ciclo per l'@rem:jul-one-cycle. Ma l'orbita di $0$ resta su un ciclo repulsivo.
:::

::: solution exr:jul-escape-sharp
1. Sia $\varphi(s) = s^2 - s - |c|$, che è positiva e crescente per $s > r_0$. Se $|z| > r_0$, allora $|f(z)| - |z| \ge |z|^2 - |c| - |z| = \varphi(|z|) > 0$. Per induzione a ogni passo il modulo aumenta almeno di $\varphi(|z|)$, quindi tendono a $\infty$.
2. Se $|c| \le 2$, allora $r_0 \le \frac12 + \frac32 = 2$, con l'uguaglianza solo per $|c| = 2$. Se $|c| > 2$, allora $r_0 < |c|$ equivale a $\frac14 + |c| < (|c| - \frac12)^2$, cioè $|c| > 2$.
3. Per $c = -|c|$ il punto $r_0$ è un punto fisso reale, poiché $r_0^2 - r_0 = |c|$, quindi $r_0 \in K_c$.
4. Per $c = i$, $r_0 = \frac12 + \sqrt{5/4} = (1 + \sqrt5)/2$, circa $1.618$, ben minore di $R = 2$.
:::

::: solution exr:jul-chebyshev-cycles
Con $z = 2\cos t$ e $t \in [0, \pi]$, $f^n(z) = z$ significa $2^n t \equiv \pm t \pmod{2\pi}$, quindi $t = 2\pi k/(2^n - 1)$ oppure $t = 2\pi k/(2^n + 1)$. In $[0, \pi]$ ci sono $2^{n-1}$ valori del primo tipo e $2^{n-1} + 1$ del secondo, e solo $t = 0$ è di entrambi i tipi. Ci sono quindi $2^n$ punti, tutte le radici di $f^n(z) - z$, che ha grado $2^n$. Deriva $f^n(2\cos t) = 2\cos(2^n t)$: vale $(f^n)'(z) = 2^n \sin(2^n t)/\sin t = \pm 2^n$ quando $\sin t \ne 0$. Il punto $z = -2$ non è periodico, e in $z = 2$ la derivata è $4^n$. Quindi ogni ciclo è repulsivo, e gli angoli $2\pi k/(2^n - 1)$ sono densi in $[0, \pi]$.
:::

::: solution exr:jul-circle-two
Sia $|c| = 2$, quindi $R = 2$. Allora $|f^2(0)| = |c|\,|c + 1| = 2|c + 1|$, e $|c + 1| \ge |c| - 1 = 1$, con l'uguaglianza solo quando $c$ è reale negativo, cioè $c = -2$. Per $c \ne -2$, $|f^2(0)| > 2$, e $c \notin M$ per il @thm:jul-mandelbrot-disc. Per $c = -2$ l'orbita $0, -2, 2, 2, \ldots$ è limitata.
:::

::: solution exr:jul-cantor-extend
Il più piccolo $r$ tale che $r^2 - r \ge |c|$ è $r_* = \frac12 + \sqrt{\frac14 + |c|}$. La condizione $r_* < |c| - \frac14$ è $\frac14 + |c| < (|c| - \frac34)^2$, cioè $|c|^2 - \frac52 |c| + \frac{5}{16} > 0$, che vale per $|c| > (5 + 2\sqrt5)/4$. Prendi un $r$ in $[r_*, |c| - \frac14)$. Il passo 1 della dimostrazione usa solo $r^2 - r \ge |c|$, il passo 2 solo $r < |c|$, e il passo 4 dà $\kappa = 1/(2\sqrt{|c| - r}) < 1$, quindi valgono anche i passi da 5 a 7. Per $|c| = 2.5$, $r_* = 2.1583$, e $r = 2.2$ dà $r^2 - r = 2.64 \ge 2.5$ e $\kappa = 1/(2\sqrt{0.3}) = 0.9129$.
:::

::: solution exr:jul-area-compute
Il pacchetto Go dà:

| $h$ | $n_{\max} = 100$ | $10^3$ | $10^4$ | bordo con $10^4$ |
|---|---|---|---|---|
| $0.01$ | $1.54580$ | $1.51120$ | $1.50660$ | $0.17820$ |
| $0.005$ | $1.54630$ | $1.51130$ | $1.50790$ | $0.11005$ |
| $0.0025$ | $1.54670$ | $1.51032$ | $1.50683$ | $0.06506$ |

Una cella che supera il test con $n_{\max}$ passi potrebbe non superarlo con più passi, come nel @pit:jul-slow, quindi le stime diminuiscono. Il termine di bordo misura le celle tagliate da $\partial M$, che dipende da $h$, non da $n_{\max}$. Se fosse proporzionale a $h$, basterebbe $h = 0.0025 \cdot 0.065^{-1} \cdot 0.01 = 0.00038$. I rapporti misurati $0.62$ e $0.59$ per raddoppio di $h$ sono maggiori di $\frac12$, quindi serve un $h$ più piccolo.
:::

::: solution exr:jul-two-methods-compute
Il tempo di fuga raggiunge ogni cella di bordo della griglia, poiché verifica ogni cella, ma non riesce a distinguere una cella vicina a $J_c$ da una cella che contiene un punto di $J_c$. L'iterazione inversa mette ogni punto su $J_c$, a meno degli errori di arrotondamento, ma la frazione di celle di bordo raggiunte cresce lentamente con il numero di punti, come verifica il programma della @fig:jul-inverse. Per $c = -1$ e per il coniglio, gli ultimi a essere raggiunti sono i passaggi stretti dove le parti di $K_c$ si incontrano: il punto fisso $\alpha$ dove due o tre parti si toccano, e le sue controimmagini. Per $c = -1$ vale $\alpha = (1 - \sqrt5)/2$.
:::

::: solution exr:jul-lean
```lean
import Mathlib.Analysis.Complex.Norm
import Mathlib.Dynamics.FixedPoints.Basic

open Function

/-- The map `z ↦ z ^ 2 - 2` on `ℂ`. -/
def g (z : ℂ) : ℂ := z ^ 2 - 2

theorem fixed_two : IsFixedPt g 2 := by
  unfold IsFixedPt g
  norm_num

theorem orbit_bounded (n : ℕ) : ‖g^[n] 0‖ ≤ 2 := by
  rcases n with _ | _ | n
  · simp
  · show ‖g 0‖ ≤ 2
    norm_num [g]
  · show ‖g^[n + 2] 0‖ ≤ 2
    rw [iterate_add_apply]
    have h2 : g^[2] 0 = 2 := by
      show g (g 0) = 2
      norm_num [g]
    have h3 : g^[n] 2 = 2 := fixed_two.iterate n
    rw [h2, h3]
    norm_num
```
L'orbita è $0, -2, 2, 2, \ldots$. Dopo due passi arriva al punto fisso, e per `IsFixedPt.iterate` ci resta. Il file è verificato con la Mathlib del manuale.
:::

::: solution exr:jul-dense-cycles
1. $h_n(z) = 0$ significa $f^n(z) = g_1(z)$ e $h_n(z) = 1$ significa $f^n(z) = g_2(z)$.
2. Le $h_n$ sono olomorfe su $U$ ed evitano $0$ e $1$, quindi formano una famiglia normale. Poiché $f^n = g_1 + (g_2 - g_1) h_n$ con $g_2 - g_1$ mai $0$, ogni successione di $f^n$ ha una sottosuccessione che converge in modo localmente uniforme, a una funzione o a $\infty$. Quindi $U \subseteq F_c$, e questo contraddice $U \cap J_c \ne \emptyset$ e la @prop:jul-fatou.
3. Quindi $f^n(z) = g_i(z)$ per qualche $z \in U$ e $n \ge 1$, e allora $f^{n+1}(z) = f(g_i(z)) = z$. Ogni aperto che incontra $J_c$ contiene un disco più piccolo che incontra $J_c$ e non contiene $c$, poiché $J_c$ non ha punti isolati (fatto 1). Quindi i punti periodici si avvicinano quanto vuoi a ogni punto di $J_c$. Solo un numero finito di cicli non è repulsivo, per l'@rem:jul-one-cycle per quelli attrattivi e per un altro ragionamento di Fatou nel caso di quelli indifferenti [@milnor2006], quindi anche i cicli repulsivi sono densi.
:::

::: solution exr:jul-full
1. Scrivi $P(c_0 + u) = \sum_k a_k u^k$. Come nella dimostrazione del @lem:jul-coefficient, la media di $P(c_0 + re^{it})$ rispetto a $t$ è $a_0 = P(c_0)$, e la media di $|P(c_0 + re^{it})|^2$ è $\sum_k |a_k|^2 r^{2k}$. Se $|P|$ avesse il suo massimo $m$ su $\overline{W}$ in $c_0 \in W$, allora per $r$ piccolo sarebbe $\sum_k |a_k|^2 r^{2k} \le m^2 = |a_0|^2$, quindi $a_k = 0$ per $k \ge 1$. Allora $P$ è costante, e $|P| = m$ anche su $\partial W$.
2. $W$ è aperto, poiché $M$ è chiuso, e $\partial W \subseteq M$. Su $M$, $|P_n| \le 2$ per il @thm:jul-mandelbrot-disc, quindi $|P_n| \le 2$ su $W$ per ogni $n$, e $W \subseteq M$ per lo stesso teorema. Questo contraddice $W \cap M = \emptyset$.
:::
