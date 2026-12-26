---
title: Soluzioni
source: content/N6-measure/01-riemann-not-enough/solutions.md
source_hash: "2f2bd25c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:riem-limits
1. Dopo $r_8 = \frac15$ vengono $r_9 = \frac25$, $r_{10} = \frac35$, $r_{11} = \frac45$, $r_{12} = \frac16$, $r_{13} = \frac56$.
2. Il limite è $0$ su $[0, 1)$ e $1$ in $1$, ed è integrabile secondo Riemann con integrale $0 = \lim \frac{1}{n+1}$. La convergenza non è uniforme, poiché $\sup_{[0, 1)} x^n = 1$ per ogni $n$.
3. $S_1 = [0, \frac38] \cup [\frac58, 1]$, e le due rampe $[\frac38, \frac12]$ e $[\frac12, \frac58]$ aggiungono ciascuna un triangolo di area $\frac12 \cdot \frac18 = \frac1{16}$. Quindi $d_1(g_1, \varphi_1) = \frac18$.
:::

::: answer chk:riem-n3
1. L'intervallo $(0, \frac1{200})$ contiene $\frac1n$ per $n > 200$. Ricopri ciascuno degli altri $200$ punti con un intervallo di lunghezza $\frac1{50000}$. Il totale è $0.005 + 0.004 < 0.01$.
2. Sì. Sono i numeri $k / 10^n$, un insieme numerabile, quindi si applica la @prop:riem-rationals-null.
3. L'integrale è $0$. La funzione di Thomae è continua negli irrazionali, quindi è integrabile secondo Riemann per il @thm:leb-criterion, e le sue somme inferiori sono $0$ perché ogni pezzo contiene irrazionali.
:::

::: answer chk:riem-slicing
1. $E_1 = \{0 \le f < 2\} = [1, 2) \cup [3, 4]$ e $E_2 = \{2 \le f < 4\} = [0, 1) \cup [2, 3)$, ciascuno di lunghezza $2$. La somma inferiore è $0 \cdot 2 + 2 \cdot 2 = 4$ e quella superiore $2 \cdot 2 + 4 \cdot 2 = 12$, attorno all'integrale $7$.
2. $E_1 = [0, \frac12)$, $E_2 = [\frac12, 1]$, $E_3 = \emptyset$. La somma inferiore è $0 \cdot \frac12 + \frac12 \cdot \frac12 + 1 \cdot 0 = \frac14$. A destra dell'@eq:riem-layer-cake, $\frac12 |\{f \ge \frac12\}| + \frac12 |\{f \ge 1\}| = \frac14 + 0$.
3. No: per $f(x) = x$ l'insieme $\{f \ge 0\} = [0, \infty)$ non è aperto. È chiuso, come complementare dell'aperto $\{f < t\}$.
:::

::: answer chk:riem-length
1. $[0, 1]$ è l'unione disgiunta di $[0, 1] \setminus \mathbb{Q}$ e dell'insieme numerabile $\mathbb{Q} \cap [0, 1]$, quindi $m([0, 1] \setminus \mathbb{Q}) = 1 - 0 = 1$. E $m(\mathbb{Q}) = 0$ per la parte 2 della @prop:riem-wish-consequences.
2. Gli insiemi crescono verso $[0, 1)$, e $m(A_n) = 1 - \frac1n \to 1 = m([0, 1))$.
3. Gli intervalli sono disgiunti, quindi L3 e L1 danno $\sum_{n \ge 1} 2^{-n} = 1$.
:::

::: answer chk:riem-vitali
1. $\frac12 - \frac13 = \frac16$ è razionale, quindi sì. $\frac12 - \frac{\sqrt 2}{2}$ è irrazionale, quindi no.
2. Una traslazione per $q_n \ne 0$ lascia $[0, 1)$. Presi modulo $1$, le copie riempirebbero esattamente $[0, 1)$, ma L2 riguarda le traslazioni di $\mathbb{R}$, e una rotazione della circonferenza sposta due parti di un insieme di quantità diverse. La retta evita questo passaggio.
3. Il ricoprimento non funziona: per $x \in [0, 1)$ il razionale $x - v$ appartiene a $(-1, 1)$, non sempre a $[-\frac12, \frac12]$, quindi si perde la minorazione con $1$.
:::

::: answer chk:riem-paradoxes
1. $a b^{-1} a \, a^{-1} b a = a b^{-1} b a = a a$, con inverso $a^{-1} a^{-1}$.
2. $b W(b^{-1})$ è l'insieme delle parole che non iniziano con $b$; quelle di lunghezza al più $1$ sono $e$, $a$, $a^{-1}$, $b^{-1}$. Nessuna di queste parole inizia con $b$, quindi l'insieme è disgiunto da $W(b)$.
3. $\{e\}$ non viene usato. Questo è lecito: la @def:riem-paradoxical richiede sottoinsiemi disgiunti di $E$, non una partizione.
:::

::: answer chk:riem-plan
1. Per $0 < h \le 1$ la finestra $[1 - h, 1 + h]$ interseca $[0, 1]$ in $[1 - h, 1]$, quindi $A_h f(1) = \frac12$.
2. Limite sotto il segno di integrale: Capitolo 6. Completezza: Capitolo 8. Funzione di Volterra: Capitolo 10.
3. Sì: $\{D > t\}$ è $[0, 1]$ per $t < 0$, $\mathbb{Q} \cap [0, 1]$ per $0 \le t < 1$, ed $\emptyset$ per $t \ge 1$. L'insieme intermedio è un'unione numerabile di punti, che sono chiusi.
:::

::: answer chk:riem-probability
1. Sulla circonferenza le copie ruotate di $V$ riempiono esattamente $[0, 1)$, quindi le loro probabilità sommano a $1$. Sulla retta le traslazioni escono da $[0, 1)$, e restano solo i limiti $1$ e $3$.
2. $\mathbb{P}(X > x)$ è $1$ su $[0, 1)$, $\frac23$ su $[1, 2)$, $\frac13$ su $[2, 3)$ e $0$ dopo, quindi l'integrale è $1 + \frac23 + \frac13 = 2 = \mathbb{E}[X]$.
:::

## Esercizi

::: solution exr:riem-step-sums
1. La somma di Riemann è $3 + 1 + 4 + 1 + 2 = 11$. Con i livelli $0, \dots, 5$: $E_1 = \emptyset$, $E_2 = [1, 2) \cup [3, 4)$, $E_3 = [4, 5]$, $E_4 = [0, 1)$, $E_5 = [2, 3)$, quindi la somma inferiore di Lebesgue è $1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 + 4 \cdot 1 = 11$.
2. $E_1 = \{\varphi < 2.5\}$ ha lunghezza $3$ e $E_2 = \{2.5 \le \varphi < 5\}$ lunghezza $2$. Le somme sono $0 \cdot 3 + 2.5 \cdot 2 = 5$ e $2.5 \cdot 3 + 5 \cdot 2 = 17.5$, attorno a $11$, e differiscono di $12.5 = 2.5 \cdot 5$.
:::

::: solution exr:riem-square-slices
Per $t = -1$: $[-1, 2]$, lunghezza $3$. Per $t = 0$: $[-1, 0) \cup (0, 2]$, lunghezza $3$. Per $t = \frac14$: $[-1, -\frac12) \cup (\frac12, 2]$, lunghezza $2$. Per $t = 1$: $(1, 2]$, lunghezza $1$, poiché $f(-1) = 1$ non è maggiore di $1$. Per $t = 4$: $\emptyset$. Gli insiemi sono aperti rispetto a $[-1, 2]$.
:::

::: solution exr:riem-dirichlet-double-limit
1. $|\cos(m! \pi x)| \le 1$, con uguaglianza esattamente quando $m! x$ è un intero. Quindi il limite è $1$ se $m! x \in \mathbb{Z}$ e $0$ altrimenti.
2. Se $x = p/q$, allora $m! x$ è un intero per ogni $m \ge q$, quindi il limite in $m$ è $1$. Se $x$ è irrazionale, $m! x$ non è mai un intero, e il limite è $0$.
:::

::: solution exr:riem-monotone-limits
L'applicazione $x \mapsto \operatorname{dist}(x, S)$ è di Lipschitz con costante $1$, quindi $\psi_k$ è continua, e vale $1$ su $S$. Per $x \notin S$, $\operatorname{dist}(x, S) > 0$ poiché $S$ è chiuso, e $\psi_k(x) = 0$ appena $k \ge 1/\operatorname{dist}(x, S)$; inoltre $\psi_{k+1} \le \psi_k$. Quindi $\psi_k$ decresce verso $\mathbf 1_S$. Ogni punto di $S$ è limite di punti esterni a $S$, poiché $S$ non contiene intervalli, quindi $\mathbf 1_S$ è discontinua su $S$, che non ha misura nulla (@prop:leb-fat-cantor). Per il @thm:leb-criterion, $\mathbf 1_S$ non è integrabile secondo Riemann.
:::

::: solution exr:riem-countable-null
$\sum_{n \ge 1} \varepsilon 2^{-n-1} = \frac{\varepsilon}{2}$, e ogni punto $x_n$ appartiene al proprio intervallo, quindi un insieme numerabile ammette ricoprimenti di lunghezza totale al più $\varepsilon/2 < \varepsilon$. Per $\varepsilon = \frac1{10}$ gli intervalli sono $(-0.0125, 0.0125)$, $(0.99375, 1.00625)$, $(0.496875, 0.503125)$, $(0.3317708, 0.3348958)$, $(0.6658854, 0.6674479)$, gli ultimi due arrotondati verso l'esterno.
:::

::: solution exr:riem-thomae-slices
$T(x) \ge t > 0$ significa $x = p/q$ con $q \le 1/t$, e c'è solo un numero finito di $x$ di questo tipo in $[0, 1]$. Quindi $E_1 = \{T < \frac1m\}$ è $[0, 1]$ meno un insieme finito, di lunghezza $1$, e ogni altro $E_k$ è finito, di lunghezza $0$. La somma inferiore è $0$ e quella superiore $\frac1m$, ed entrambe tendono a $0$.
:::

::: solution exr:riem-finite-unions
1. Se $E$ è l'unione disgiunta di $I_1, \dots, I_n$, allora $\mathbf 1_E = \sum_j \mathbf 1_{I_j}$ è una funzione a gradini e $\int \mathbf 1_E = \sum_j |I_j|$, quindi $|E| = \int \mathbf 1_E$ dipende solo da $E$.
2. Per $E$ e $F$ disgiunti, $\mathbf 1_{E \cup F} = \mathbf 1_E + \mathbf 1_F$, e l'integrale è lineare. Traslare ogni $I_j$ di $x$ ne mantiene la lunghezza.
3. I punti $r_1, r_2, \dots$ stanno in $\mathcal{E}$, ma la loro unione $\mathbb{Q} \cap [0, 1]$ no: un'unione finita di intervalli è o finita o contiene un intervallo di lunghezza positiva, che contiene irrazionali.
:::

::: solution exr:riem-compute
Il programma dà questi valori.

| $m$ | Lebesgue inferiore | Lebesgue superiore | Riemann a sinistra | Riemann al punto medio |
| --- | --- | --- | --- | --- |
| $10$ | $0.289491$ | $0.389491$ | $0.285$ | $0.3325$ |
| $100$ | $0.328537$ | $0.338537$ | $0.32835$ | $0.333325$ |
| $1000$ | $0.332840$ | $0.333840$ | $0.332834$ | $0.33333325$ |

Per l'@eq:riem-layer-cake con $y_j - y_{j-1} = \frac1m$ e $|\{x^2 \ge j/m\}| = 1 - \sqrt{j/m}$, la somma inferiore è $\frac1m \sum_{j=1}^{m-1} (1 - \sqrt{j/m})$; il termine $j = m$ è $0$. Il suo errore $\frac13 - L_m$ è $0.0438$, $0.0048$, $0.00049$, vicino a $\frac{1}{2m}$, e lo è anche l'errore $\frac{3m - 1}{6m^2}$ della somma di Riemann a sinistra. La somma al punto medio, con errore $\frac{1}{12 m^2}$, è molto migliore. Le somme di Lebesgue non guadagnano nulla per una funzione liscia.
:::

::: solution exr:riem-lean
La funzione indicatrice dei razionali è $0$ fuori da un insieme di misura nulla, quindi il suo integrale è $0$. Il codice è stato verificato con Lean 4.36.0 e Mathlib.

```lean
import Mathlib

open Set MeasureTheory

theorem countable_null {s : Set ℝ} (hs : s.Countable) : volume s = 0 :=
  hs.measure_zero volume

theorem translate_length (s : Set ℝ) (a : ℝ) :
    volume ((fun x => x + a) ⁻¹' s) = volume s :=
  measure_preimage_add_right volume a s

theorem dirichlet_integral :
    ∫ x in Icc (0 : ℝ) 1, (range ((↑) : ℚ → ℝ)).indicator (fun _ => (1 : ℝ)) x = 0 := by
  have h : volume (range ((↑) : ℚ → ℝ)) = 0 := (countable_range _).measure_zero volume
  apply integral_eq_zero_of_ae
  apply ae_restrict_of_ae
  exact indicator_ae_eq_zero.2 (measure_mono_null inter_subset_left h)
```
:::

::: solution exr:riem-vitali-weaker
Sia $c = m([0, 1))$. L3 con tutti gli insiemi vuoti dà $m(\emptyset) \in \{0, \infty\}$, e $m(\emptyset) = \infty$ darebbe $m([0, 1)) = \infty$; quindi $m(\emptyset) = 0$, e ne seguono l'additività finita e la monotonia. $[-1, 2)$ è l'unione disgiunta di tre traslazioni di $[0, 1)$, quindi $m([-1, 2)) = 3c$, e la dimostrazione dà $c \le \sum_n m(V) \le 3c$, impossibile per $0 < c < \infty$. Per la seconda parte, $[0, 1)$ è l'unione disgiunta di $n$ traslazioni di $[0, \frac1n)$, quindi $m([0, \frac1n)) = \frac1n$, e $[a, a + \frac pq)$ è un'unione di $p$ traslazioni di $[0, \frac1q)$. Un punto ha misura $0$, poiché infinite traslazioni di esso stanno in $[0, 1)$, quindi ogni intervallo a estremi razionali ha la propria lunghezza.
:::

::: solution exr:riem-not-complete-direct
1. Per $l > k$, $S_l \subseteq S_k$, quindi $d_1(\varphi_k, \varphi_l) = |S_k| - |S_l| < 2^{-k-1}$.
2. Su un intervallo $J$ rimosso al passo $j$, $\varphi_k = 0$ per $k \ge j$, quindi $\int_J |g| \le d_1(\varphi_k, g) \to 0$. Sia $g$ continua in $x$, con $|g - g(x)| < \varepsilon$ su $(x - \delta, x + \delta)$. Poiché $S$ non contiene intervalli, qualche $J$ rimosso interseca $(x - \delta, x + \delta)$ in un intervallo $J'$ di lunghezza positiva, e $(|g(x)| - \varepsilon) |J'| \le \int_{J'} |g| = 0$. Quindi $g(x) = 0$.
3. Per il @thm:leb-criterion $g$ è continua quasi ovunque, quindi $|g| = 0$ quasi ovunque, e $\int |g| = 0$ per la @prop:leb-ae-zero-integral. Allora $d_1(\varphi_k, g) \ge \int \varphi_k - \int |g| = |S_k| \ge \frac12$, in contraddizione con $d_1(\varphi_k, g) \to 0$.
:::

::: solution exr:riem-vitali-inner
Con i $q_n$ del @thm:riem-vitali, gli insiemi $A + q_n$ sono disgiunti, poiché stanno negli insiemi disgiunti $V + q_n$; appartengono a $\mathcal{A}$, come la loro unione $U$, che sta in $[-1, 2)$. Poiché $[-1, 2) \setminus U \in \mathcal{A}$, l'additività dà $\sum_n m(A) = m(U) \le 3$, quindi $m(A) = 0$. Se $V \in \mathcal{A}$, ciò dà $m(V) = 0$, quindi l'unione delle $V + q_n$ ha misura $0$. Ma l'unione contiene $[0, 1)$, e $[0, 1)$ e il resto dell'unione stanno in $\mathcal{A}$, quindi la sua misura è almeno $1$.
:::

::: solution exr:riem-lebesgue-sums-converge
$\mathbf 1_{E_k}$ è una funzione a gradini, quindi $f \mathbf 1_{E_k}$ è integrabile secondo Riemann, e $\int_a^b f = \sum_k \int_a^b f \mathbf 1_{E_k}$. Su $E_k$, $y_{k-1} \le f < y_k$, quindi $y_{k-1} |E_k| \le \int_a^b f \mathbf 1_{E_k} \le y_k |E_k|$. Sommando si ottengono le due stime, e la differenza è $\sum_k (y_k - y_{k-1}) |E_k| \le \max_k (y_k - y_{k-1}) (b - a)$. La funzione $x \sin(1/x)$, con valore $0$ in $0$, ha insieme degli zeri $\{0\} \cup \{1/(k\pi) : k \ge 1\}$, che è infinito e non contiene intervalli.
:::

::: solution exr:riem-vitali-note
Vitali piega un segmento di lunghezza $1$ a circonferenza, come nella @fig:riem-vitali-circle. Le rotazioni a passo razionale del suo insieme sono disgiunte e riempiono il segmento, quindi infinite misure uguali avrebbero per somma la misura del segmento. Gli basta che questa misura sia positiva e finita, e L2 diventa l'invarianza rispetto alle rotazioni.
:::

::: solution exr:riem-lebesgue-problem
Per l'@exr:riem-vitali-weaker con $m([0, 1)) = 1$, un intervallo a estremi razionali ha la propria lunghezza. Un intervallo a estremi $a < b$ contiene intervalli di questo tipo di lunghezza vicina a $b - a$ e sta in altri, quindi per monotonia ha la propria lunghezza. Lebesgue risolve il problema solo per gli insiemi la cui misura esterna e quella interna coincidono, e lascia aperta la domanda se ogni insieme sia così; il @thm:riem-vitali mostra che non tutti lo sono.
:::
