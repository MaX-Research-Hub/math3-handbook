---
title: Soluzioni
source: content/N5-complex-analysis/12-gamma-zeta/solutions.md
source_hash: "af68638a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gz-continuation
1. La funzione è olomorfa tranne che in $1$, quindi il raggio è $|1 - \frac{i}{2}| = \frac{\sqrt5}{2}$.
2. No. I centri distano $2$ e i raggi sono $1$, quindi i dischi aperti non si intersecano, e la definizione richiede $D \cap E \ne \emptyset$.
3. Qui $f(z) = -\operatorname{Log}(1 - z)$, poiché entrambe hanno derivata $\frac{1}{1 - z}$ e valore $0$ in $0$. La funzione $\log(1 - z)$ si prolunga lungo ogni cammino che evita $1$, quindi ogni prolungamento si arresta solo in $1$.
:::

::: answer chk:gz-monodromy
1. Per l'@eq:gz-log-path il valore è $\int \frac{dz}{z} = 4\pi i$.
2. Il valore è $\exp(\frac12 (\ln 4 + 2\pi i)) = -2$.
3. Sì. Ciascuna tra $\sqrt z$ e $\sqrt{z - 1}$ cambia segno una volta lungo la circonferenza, quindi il prodotto ritorna al valore iniziale.
:::

::: answer chk:gz-natural-boundary
1. Se $f(z) = \sum \frac{z^n}{n^2}$ avesse un prolungamento a un disco centrato in $1$, allora $z f'(z) = \sum \frac{z^n}{n} = -\operatorname{Log}(1 - z)$ rimarrebbe limitata per $z \to 1^-$. Invece non lo è.
2. I punti $i$ e $-i$, dove la funzione ha poli.
3. No. Il rapporto $\frac{(k + 1)^2}{k^2}$ tende a $1$, quindi nessun $\lambda > 1$ fisso funziona.
:::

::: answer chk:gz-gamma
1. $\Gamma(-\frac12) = \Gamma(\frac12) / (-\frac12) = -2\sqrt\pi$ e $\Gamma(-\frac32) = \Gamma(-\frac12) / (-\frac32) = \frac{4\sqrt\pi}{3}$.
2. Per la @prop:gz-gamma-residues è $\frac{(-1)^3}{3!} = -\frac16$.
3. Per $x > 0$ la funzione integranda dell'@eq:gz-euler-integral è positiva. Su $(-3, -2)$, l'@eq:gz-gamma-shift con $n = 2$ dà $\Gamma(x) = \frac{\Gamma(x + 3)}{x (x + 1)(x + 2)}$, con numeratore positivo e tre fattori negativi al denominatore. Quindi lì $\Gamma < 0$.
:::

::: answer chk:gz-gamma-product
1. In $z = 1$ la frazione è $\frac{n! \, n}{(n + 1)!} = \frac{n}{n + 1}$, che tende a $1$.
2. $\Gamma(\frac14) \Gamma(\frac34) = \frac{\pi}{\sin(\pi/4)} = \pi \sqrt2$.
3. $B(3, 4) = \frac{\Gamma(3) \Gamma(4)}{\Gamma(7)} = \frac{2 \cdot 6}{720} = \frac{1}{60}$.
:::

::: answer chk:gz-zeta
1. I fattori sono $\frac43$ e $\frac98$, con prodotto $\frac32$.
2. Ciascun fattore $(1 - p^{-\sigma})^{-1}$ è maggiore di $1$, quindi i prodotti parziali crescono e il limite è almeno il primo fattore $(1 - 2^{-\sigma})^{-1} > 1$.
3. Qui $\zeta(s)^2 = \frac{1}{(s - 1)^2} + \frac{2\gamma}{s - 1} + \dots$, quindi il residuo è $2\gamma$.
:::

::: answer chk:gz-functional-equation
1. $\zeta(8) = (-1)^5 \frac{2^7 \pi^8}{8!} \cdot \big( -\frac{1}{30} \big) = \frac{\pi^8}{9450}$.
2. $\zeta(-7) = (-1)^7 \frac{B_8}{8} = \frac{1}{240}$.
3. Per l'@eq:gz-functional-equation, $\Lambda(\frac12 + it) = \Lambda(\frac12 - it)$. La funzione $\Lambda$ è reale su $(1, \infty)$, quindi per il teorema d'identità $\Lambda(\bar s) = \overline{\Lambda(s)}$. Dunque $\Lambda(\frac12 + it)$ è uguale al proprio coniugato.
:::

::: answer chk:gz-primes
1. Usa $\cos 2\phi = 2 \cos^2 \phi - 1$.
2. In $t = 0$ i punti $1 + it$ e $1 + 2it$ danno il polo di $\zeta$, e $\zeta(1)$ non è definita.
3. La funzione $Z$ è reale e continua, quindi un cambio di segno fornisce un $t_0$ reale con $Z(t_0) = 0$ per il teorema dei valori intermedi. Poiché $|Z(t)| = |\zeta(\frac12 + it)|$, si ha $\zeta(\frac12 + it_0) = 0$. I valori calcolati devono essere maggiori dei rispettivi errori.
:::

## Esercizi

::: solution exr:gz-series-continuation
1. $\frac{1}{1 - z} = \frac{2/3}{1 - \frac23 (z + \frac12)} = \sum_{n \ge 0} (\frac23)^{n + 1} (z + \frac12)^n$, con raggio $\frac32$. Il nuovo disco $D(-\frac12, \frac32)$ contiene i punti di $[-2, -1]$, esterni a $D(0, 1)$.
2. $g(z) = \frac{1}{1 + z^2}$, con poli in $\pm i$. Questi sono i punti singolari sulla circonferenza. Per il @thm:cif-analytic il raggio attorno a $1$ è la distanza $|1 - i| = \sqrt2$.
3. Entrambe le funzioni hanno derivata $\frac{1}{1 - z}$ e valore $0$ in $0$. La funzione $-\operatorname{Log}(1 - z)$ è olomorfa al di fuori di $[1, \infty)$, quindi $(-\operatorname{Log}(1 - z), D(-1, 2))$ è un elemento di funzione. Il suo disco interseca $D(0, 1)$ e contiene $-2$.
:::

::: solution exr:gz-half-integers
1. Per induzione: $\Gamma(n + \frac32) = (n + \frac12) \Gamma(n + \frac12)$, e $\frac{(2n + 2)!}{4^{n + 1} (n + 1)!} = \frac{(2n)!}{4^n n!} \cdot \frac{(2n + 1)(2n + 2)}{4(n + 1)}$, dove l'ultimo fattore è $n + \frac12$.
2. $\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$ e $\Gamma(-\frac52) = \frac{\Gamma(\frac12)}{(-\frac52)(-\frac32)(-\frac12)} = -\frac{8\sqrt\pi}{15}$.
3. In $z = n + \frac12$, $\Gamma(n + \frac12) \, n! = 2^{-2n} \sqrt\pi \, (2n)!$.
:::

::: solution exr:gz-residues
1. I poli sono in $-\frac n2$, con $n \ge 0$. Intorno a $-\frac n2$, $\Gamma(2z) = \frac{(-1)^n / n!}{2z + n} + \dots$, quindi il residuo è $\frac{(-1)^n}{2 \cdot n!}$.
2. I prodotti parziali convergono localmente uniformemente, quindi anche le loro derivate logaritmiche convergono, per il @thm:cif-weierstrass. Si ottiene $-\frac{\Gamma'(z)}{\Gamma(z)} = \frac1z + \gamma + \sum_{k \ge 1} \big( \frac{1}{k + z} - \frac1k \big)$. In $z = 1$ la serie è telescopica e vale $-1$, quindi $-\Gamma'(1) = \gamma$.
3. $\Gamma(z)^2 = \frac{\Gamma(z + 1)^2}{z^2}$, quindi il residuo è la derivata di $\Gamma(z + 1)^2$ in $0$, cioè $2 \Gamma'(1) = -2\gamma$.
:::

::: solution exr:gz-zeta-four
1. Per l'@eq:laur-cot, $\pi \cot \pi z = \frac1z - \frac{\pi^2 z}{3} - \frac{\pi^4 z^3}{45} - \frac{2 \pi^6 z^5}{945} - \cdots$. Il residuo di $\frac{\pi \cot \pi z}{z^4}$ in $0$ è $-\frac{\pi^4}{45}$. Quindi $\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$ e $\zeta(4) = \frac{\pi^4}{90}$.
2. Il residuo è $-\frac{2\pi^6}{945}$, quindi $\zeta(6) = \frac{\pi^6}{945}$. L'@eq:gz-zeta-even dà $\frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{\pi^6}{945}$.
:::

::: solution exr:gz-zeta-values
1. $\zeta(6) = \frac{\pi^6}{945}$, $\zeta(-5) = -\frac{B_6}{6} = -\frac{1}{252}$ e $\zeta(-6) = 0$, uno zero banale.
2. $\zeta(-1) = 2 (2\pi)^{-2} \cos(\pi) \, \Gamma(2) \, \frac{\pi^2}{6} = -\frac{1}{12}$.
3. $\zeta(-2k - 1) = -\frac{B_{2k + 2}}{2k + 2}$ e $B_{2k + 2}$ ha segno $(-1)^k$. Quindi $\zeta(-2k - 1)$ ha segno $(-1)^{k + 1}$: negativo in $-1, -5, -9$ e positivo in $-3, -7$.
:::

::: solution exr:gz-log-paths
1. $\pi i$.
2. Il poligono chiuso aggiunge $2\pi i$ e l'ultimo lato aggiunge $\frac{\pi i}{2}$, quindi il valore è $\frac{5\pi i}{2}$.
3. $1 - 4\pi i$.
4. $\exp(\frac{5\pi i}{4}) = -\frac{1 + i}{\sqrt2}$ per il cammino del punto 2, ed $\exp(\frac12 - 2\pi i) = \sqrt e$ per il cammino del punto 3.
:::

::: solution exr:gz-beta
1. Per $a, b > 0$ reali le funzioni integrande sono positive, quindi il teorema di Fubini si applica a $\Gamma(a) \Gamma(b) = \iint s^{a - 1} t^{b - 1} e^{-s - t} \, ds \, dt$. L'applicazione $(u, v) \mapsto (uv, u(1 - v))$ è una biiezione di $(0, \infty) \times (0, 1)$ su $(0, \infty)^2$, con inversa $u = s + t$, $v = \frac{s}{s + t}$ e determinante jacobiano $-u$. La funzione integranda diventa $u^{a + b - 1} e^{-u} \, v^{a - 1} (1 - v)^{b - 1}$ e l'integrale si separa.
2. Per $b > 0$ reale fisso, entrambi i membri sono olomorfi in $a$ su $\operatorname{Re} a > 0$, per la @prop:cif-integral-holomorphic e il @cor:gz-gamma-no-zeros. Coincidono per $a$ reale, quindi coincidono per ogni $a$. Poi fissa $a$ e ripeti con $b$.
3. Poni $t = \sin^2 \theta$, con $dt = 2 \sin \theta \cos \theta \, d\theta$. Per $\sin^4$, $a = \frac52$ e $b = \frac12$, e l'integrale è $\frac12 \cdot \frac{\Gamma(\frac52) \Gamma(\frac12)}{\Gamma(3)} = \frac{3\pi}{16}$.
:::

::: solution exr:gz-gamma-critical
1. Per $\Gamma(\bar z) = \overline{\Gamma(z)}$, $|\Gamma(\frac12 + it)|^2 = \Gamma(\frac12 + it) \Gamma(\frac12 - it)$. Per l'@eq:gz-reflection in $z = \frac12 + it$ questo è $\frac{\pi}{\sin(\frac\pi2 + i\pi t)} = \frac{\pi}{\cos(i\pi t)} = \frac{\pi}{\cosh \pi t}$.
2. $\Gamma(-it) = \frac{\Gamma(1 - it)}{-it}$, quindi $|\Gamma(it)|^2 = \frac{\pi}{-it \sin(i\pi t)} = \frac{\pi}{t \sinh \pi t}$.
3. $\cosh \pi t \sim \frac12 e^{\pi |t|}$.
:::

::: solution exr:gz-eta
1. Poiché $\frac{d}{dx} x^{-s} = -s x^{-s - 1}$, l'identità è il teorema fondamentale dell'analisi. La coppia ha modulo al più $|s| (2m - 1)^{-\sigma - 1}$. Su un compatto di $\operatorname{Re} s > 0$ si ha $\sigma \ge \sigma_0 > 0$ e $|s| \le R$, e si applica il criterio di Weierstrass.
2. I termini tendono a $0$ uniformemente sul compatto, poiché $|n^{-s}| \le n^{-\sigma_0}$. Quindi anche le somme parziali di indice dispari convergono uniformemente. La somma è olomorfa per il @thm:cif-weierstrass.
3. Entrambi i membri dell'@eq:gz-eta sono olomorfi su $\operatorname{Re} s > 0$ privato di $1$, per il @thm:gz-zeta-continuation. Coincidono per $\operatorname{Re} s > 1$, quindi per il teorema d'identità coincidono ovunque. In $s_k \ne 1$ il fattore si annulla e $\zeta$ è finita.
:::

::: solution exr:gz-prime-sums
1. Sviluppa ogni fattore in serie geometrica e moltiplica, come nella dimostrazione del @thm:gz-euler-product. Il prodotto è la somma di $\frac1n$ sugli $n$ tutti i cui fattori primi sono al più $N$, che includono tutti gli $n \le N$. Inoltre $\sum_{n \le N} \frac1n > \int_1^{N + 1} \frac{dx}{x} > \ln N$.
2. Prendi i logaritmi: $\sum_{p \le N} -\ln(1 - \frac1p) > \ln \ln N$. Il primo membro è al più $\sum_{p \le N} \frac1p + \sum_p \frac{1}{p^2}$, e quest'ultima somma è minore di $1$.
3. Dal testo, $\sum_p p^{-\sigma} = \ln \zeta(\sigma) + O(1)$. Per il @thm:gz-zeta-continuation, $\zeta(\sigma) = \frac{1}{\sigma - 1} (1 + O(\sigma - 1))$.
:::

::: solution exr:gz-hardy-zeros
1. Con $n = 60$ e passo $0.05$ gli zeri sono $40.9187$, $43.3271$, $48.0052$ e $49.7738$.
2. I moduli sono circa $0.031$, $1.5 \cdot 10^{-7}$ e $2 \cdot 10^{-15}$. L'errore diminuisce di un fattore superiore a $10^5$ per ogni dieci termini aggiuntivi, fino a raggiungere l'errore di arrotondamento.
3. La differenza è circa $1.1 \cdot 10^{-3}$. La stima dell'errore contiene $\frac{1}{|\Gamma(s)|} = \sqrt{\cosh(\pi t)/\pi}$, che è circa $10^{9}$ in $t = 14$ e $10^{27}$ in $t = 40$. Quindi $n$ deve crescere in proporzione a $t$.
:::

::: solution exr:gz-lean
1. e 2. Le due dimostrazioni seguenti riscrivono il lemma nel caso che serve.
3. Per $s = -n$, $\Gamma(-n) = 0$ in Mathlib e $\sin(-\pi n) = 0$, quindi entrambi i membri valgono $0$. Per $s = n \ge 1$, $\Gamma(1 - n) = 0$ nello stesso modo. Il terzo esempio qui sotto mostra il primo caso.

```lean
import Mathlib

open Real

example : Complex.Gamma (1 / 2) * Complex.Gamma (1 / 2) = π := by
  have h := Complex.Gamma_mul_Gamma_one_sub (1 / 2)
  rw [show (1 : ℂ) - 1 / 2 = 1 / 2 by norm_num, show (π : ℂ) * (1 / 2) = π / 2 by ring,
    Complex.sin_pi_div_two, div_one] at h
  exact h

example : Real.Gamma (1 / 4) * Real.Gamma (3 / 4) = π * √2 := by
  have h := Real.Gamma_mul_Gamma_one_sub (1 / 4)
  rw [show (1 : ℝ) - 1 / 4 = 3 / 4 by norm_num, show π * (1 / 4) = π / 4 by ring,
    Real.sin_pi_div_four] at h
  rw [h]
  have h2 : √2 ≠ 0 := by positivity
  field_simp
  rw [Real.sq_sqrt (by norm_num : (0 : ℝ) ≤ 2)]

example (n : ℕ) : Complex.Gamma (-n) * Complex.Gamma (1 - (-n)) = 0 := by
  rw [Complex.Gamma_neg_nat_eq_zero, zero_mul]
```
:::

::: solution exr:gz-monodromy-proof
1. Ciascun pezzo $\gamma_t([s_j, s_{j+1}])$ è compatto e contenuto nel disco aperto $D_j$, quindi la sua distanza dal complementare di $D_j$ è positiva. I pezzi sono in numero finito e $\gamma_t(1) \in D_n$; prendi $\varepsilon$ minore del minimo di queste distanze.
2. Se $|\sigma(s) - \gamma_t(s)| < \varepsilon$ per ogni $s$, allora $\sigma([s_j, s_{j+1}]) \subseteq D_j$ e $\sigma(1) \in D_n$. L'altra condizione della @def:gz-continuation-path riguarda solo gli elementi. Quindi gli stessi elementi formano un prolungamento lungo $\sigma$, che termina con $(f_n, D_n)$.
3. L'omotopia $H$ è uniformemente continua, quindi esiste $\delta > 0$ tale che $|\gamma_u(s) - \gamma_t(s)| < \varepsilon$ per $|u - t| < \delta$. Per il punto 2 e il @thm:gz-uniqueness, $g_u = g_t$ in un intorno di $b$ per questi $u$. Quindi sia l'insieme sia il suo complementare sono aperti. L'intervallo è connesso, quindi l'insieme è $[0, 1]$.
4. Su $\mathbb{C} \setminus \{0\}$ l'elemento $(\operatorname{Log}, D(1, 1))$ si prolunga lungo ogni cammino, ma lungo la circonferenza unitaria ritorna come $\operatorname{Log} + 2\pi i$. Nessuna funzione olomorfa su $\mathbb{C} \setminus \{0\}$ lo estende.
:::

::: solution exr:gz-factorial-series
1. I coefficienti sono $0$ e $1$, e infiniti sono $1$, quindi il raggio è $1$ per il @thm:cps-cauchy-hadamard.
2. Per $n \ge q$, $q$ divide $n!$, quindi $w^{n!} = 1$. Come nella dimostrazione della @prop:gz-lacunary, $|f(rw)| \ge \sum_{n = q}^{N} r^{n!} - q$, che tende a $N - q + 1 - q$ per $r \to 1$, per ogni $N$.
3. I punti $w$ sono densi sulla circonferenza, nessuno di essi è regolare, e i punti singolari formano un insieme chiuso. Il teorema delle lacune si applica anche con $\lambda = 2$, poiché $\frac{(k + 1)!}{k!} = k + 1 \ge 2$.
:::

::: solution exr:gz-reflection-product
1. Moltiplica l'@eq:gz-weierstrass in $z$ e in $-z$. I fattori $e^{\pm \gamma z}$ e $e^{\pm z/k}$ si cancellano, e $(1 + \frac zk)(1 - \frac zk) = 1 - \frac{z^2}{k^2}$.
2. Per il punto 1 e il prodotto, $\Gamma(z) \Gamma(-z) = -\frac{\pi}{z \sin \pi z}$. Moltiplica per $-z$.
3. In $z = \frac12$, $1 = \frac\pi2 \prod_{k \ge 1} \frac{4k^2 - 1}{4k^2}$, quindi $\frac\pi2 = \prod_{k \ge 1} \frac{2k \cdot 2k}{(2k - 1)(2k + 1)}$.
:::

::: solution exr:gz-no-zeros
1. La doppia somma converge assolutamente, poiché è al più $\sum_n n^{-\sigma}$. Per ogni $p$, $\exp \sum_k \frac{p^{-ks}}{k} = \frac{1}{1 - p^{-s}}$, poiché $\sum_k \frac{w^k}{k} = -\operatorname{Log}(1 - w)$ per $|w| < 1$. Quindi l'esponenziale della somma su $p \le N$ è il prodotto parziale, e il @thm:gz-euler-product dà il limite.
2. Usa $\cos 2\phi = 2\cos^2 \phi - 1$.
3. Uno zero in $1 + it$ comporta $|\zeta(\sigma + it)| \le C(\sigma - 1)$, e $\zeta(\sigma) \le \frac{2}{\sigma - 1}$. Il prodotto resta limitato, senza contraddizione. La dimostrazione richiede una somma di coseni $a_0 + a_1 \cos \phi + a_2 \cos 2\phi \ge 0$ con $a_1 > a_0$.
:::

::: solution exr:gz-bohr-mollerup
1. Per $0 < \lambda < 1$, scrivi $t^{\lambda x + (1 - \lambda) y - 1} e^{-t} = (t^{x - 1} e^{-t})^\lambda (t^{y - 1} e^{-t})^{1 - \lambda}$ e usa la disuguaglianza di Hölder con $p = \frac1\lambda$. Si ottiene $\Gamma(\lambda x + (1 - \lambda) y) \le \Gamma(x)^\lambda \Gamma(y)^{1 - \lambda}$.
2. Da $f(1) = 1$ segue $f(n) = (n - 1)!$. Le pendenze di una funzione convessa crescono, quindi $\ln(n - 1) \le \frac{\ln f(n + x) - \ln f(n)}{x} \le \ln n$. Dunque $(n - 1)^x (n - 1)! \le f(n + x) \le n^x (n - 1)!$, e $f(n + x) = x (x + 1) \cdots (x + n - 1) f(x)$.
3. La stima dall'alto è $G_n(x) \cdot \frac{x + n}{n}$, dove $G_n$ è la frazione dell'@eq:gz-gauss. La stima dal basso con $n + 1$ al posto di $n$ è $G_n(x)$. Entrambi tendono a $\Gamma(x)$, quindi $f = \Gamma$ su $(0, 1]$, e la relazione di ricorrenza dà $f = \Gamma$ su $(0, \infty)$.
:::

::: solution exr:gz-theta-proof
1. L'integrale della funzione intera $e^{-\pi t z^2}$ lungo il rettangolo è $0$. Sui lati verticali $|e^{-\pi t z^2}| \le e^{-\pi t R^2 + \pi a^2/t}$, che tende a $0$. Quindi l'integrale sulla retta $\operatorname{Im} z = \frac at$ è uguale a $\int e^{-\pi t x^2} \, dx = t^{-1/2}$. Sviluppa $-\pi t (x + \frac{ia}{t})^2 = -\pi t x^2 - 2\pi i a x + \frac{\pi a^2}{t}$.
2. La traslazione $x \mapsto x + 1$ manda $n$ in $n + 1$. La serie e la sua derivata convergono uniformemente su $[0, 1]$ per il criterio di Weierstrass. Poiché $e^{-2\pi i m n} = 1$, il coefficiente è $\sum_n \int_n^{n + 1} e^{-\pi t u^2} e^{-2\pi i m u} \, du$, che è l'integrale del punto 1 con $a = m$.
3. In $x = 0$, $\theta(t) = g(0) = \sum_m t^{-1/2} e^{-\pi m^2/t} = t^{-1/2} \theta(\frac1t)$.
:::
