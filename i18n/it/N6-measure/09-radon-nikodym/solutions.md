---
title: Soluzioni
source: content/N6-measure/09-radon-nikodym/solutions.md
source_hash: "87d7ee30"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:radn-signed
1. L'insieme $P = \mathbb{R} \setminus \{1\}$ è positivo, poiché un sottoinsieme assume il valore $1$ oppure $0$. L'insieme $N = \{1\}$ è negativo.
2. $\nu([2, 3]) = F(3) - F(2) = \frac32 - 1 = \frac12$. Non è un insieme positivo: $f < 0$ su $(2 + x_0, 3]$, quindi questo sottoinsieme ha valore negativo.
3. Per $A_1, \dots, A_n$ disgiunti, poniamo $A_k = \emptyset$ per $k > n$. L'additività numerabile e $\nu(\emptyset) = 0$ danno $\nu(A_1 \cup \dots \cup A_n) = \sum_{k \le n} \nu(A_k)$.
:::

::: answer chk:radn-hahn
1. $P = \mathbb{R} \setminus \{1\}$ e $N = \{1\}$. Il valore massimo è $\nu(P) = 1 + \frac12 = \frac32$.
2. L'insieme positivo è $P = [0, x_0] \cup [2 - x_0, 2 + x_0]$, con $\nu(P) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$.
3. Nella continuità dall'alto, per $\nu(B_n)$, e in quella dal basso, per $\nu(P)$. Entrambe si basano sull'additività numerabile. La usa anche la dimostrazione di $s < \infty$ nell'@exr:radn-hahn-proof.
:::

::: answer chk:radn-jordan
1. Con $P = \mathbb{R} \setminus \{1\}$, si ha $\nu^+ = \delta_0$, $\nu^- = 2\delta_1$ e $|\nu| = \delta_0 + 2\delta_1$.
2. Sì. Se $|\nu|(X) = 0$, allora $\nu^+ = \nu^- = 0$. Per $c < 0$ gli insiemi $P$ e $N$ si scambiano di ruolo, quindi $|c\nu| = |c| \, |\nu|$. Poiché $\nu_1 + \nu_2 = (\nu_1^+ + \nu_2^+) - (\nu_1^- + \nu_2^-)$, l'ultima parte del @thm:radn-jordan dà $|\nu_1 + \nu_2| \le |\nu_1| + |\nu_2|$.
3. Per la @prop:radn-density-parts, $|\nu|([0, 1]) = \int_0^1 |2x - 1| \, dx = \frac12$.
:::

::: answer chk:radn-absolute
1. No: $\delta_0([1, 2]) = 0$ ma $m([1, 2]) = 1$. Ancora no: $m(\{0\}) = 0$ ma la misura di conteggio assegna a $\{0\}$ il valore $1$.
2. Se $m(A) = 0$, allora $\int_A f \, dm = 0$ per la @prop:lint-zero-ae, quindi $\nu \ll m$. Poiché $f \ge 0$, $\nu$ è una misura. Con $E = C$, si ha $\nu(C) = 0$ poiché $m(C) = 0$, e $\mu_c(\mathbb{R} \setminus C) = 0$. Quindi $\nu \perp \mu_c$.
3. L'insieme di Cantor $C$ porta $\mu_c$, e $m(C) = 0$. Il suo complementare porta $m$, e $\mu_c(\mathbb{R} \setminus C) = 0$.
:::

::: answer chk:radn-theorem
1. $\frac{d\nu}{dm} = e^{-x}$. Poiché $e^{-x} > 0$, si ha $m \ll \nu$, e $\frac{dm}{d\nu} = e^x$ per la regola della catena con $1 = \frac{dm}{d\nu} \frac{d\nu}{dm}$.
2. Se $f = f'$ tranne che su un insieme di misura $\rho$ nulla, quell'insieme ha anche misura $\nu$ nulla, poiché $\nu \le \rho$. Quindi $\int f \, d\nu = \int f' \, d\nu$.
3. Sia $g = \frac{d\nu}{d\mu} \ge 0$ e $A = \{g > 1\}$. Allora $\int_A g \, d\mu = \nu(A) \le \mu(A)$, quindi $\int_A (g - 1) \, d\mu \le 0$ con $g - 1 > 0$ su $A$. Per la @prop:lint-zero-ae, $\mu(A) = 0$.
:::

::: answer chk:radn-lebesgue-decomposition
1. Un insieme di misura $\mu$ nulla non contiene $0$, quindi $\delta_0 \ll \mu$. Inoltre $\mu(\{1\}) = 0$ e $\delta_1$ è concentrata su $\{1\}$, quindi $\delta_1 \perp \mu$. Dunque $\nu_a = \delta_0$ e $\nu_s = \delta_1$.
2. $\nu_{ac}([0, \frac12]) = 0.4 \cdot \frac14 = 0.1$, $\nu_{sc}([0, \frac12]) = 0.35 \, c(\frac12) = 0.175$ e $\nu_d([0, \frac12]) = 0.15$.
3. Perché $\nu(A) \le \mu(A) + \nu(A) = \rho(A)$ per ogni $A$.
:::

::: answer chk:radn-conditional
1. Vale $2 \int_0^{1/2} x^2 \, dx = \frac{1}{12}$ su $[0, \frac12)$ e $2 \int_{1/2}^1 x^2 \, dx = \frac{7}{12}$ su $[\frac12, 1]$.
2. $\mathbb{E}[f \mid \mathcal{A}] = f$, per la @prop:radn-tower. Per $\mathcal{G} = \{\emptyset, X\}$ è la costante $\int f \, d\mu$.
3. Prendi $G = X$ nell'@eq:radn-conditional.
:::

::: answer chk:radn-link-p1
1. $\nu(\{1\}) = \mathbb{E}[3 \cdot \mathbf{1}_{\{X = 1\}}] = \frac32$. Poiché $\mu_X(\{1\}) = \frac12$, si ha $g(1) = 3$, e nello stesso modo $g(0) = 1$. Quindi $g(x) = 2x + 1$ e $Z = Y$.
2. $F_X(t) = \mathbb{P}(U \ge e^{-t}) = 1 - e^{-t}$ per $t \ge 0$, quindi $\frac{d\mu_X}{dm} = e^{-t}$ su $[0, \infty)$ e $0$ altrove.
3. No. $\mu_X(\{0\}) = \frac12$ mentre $m(\{0\}) = 0$, quindi $\mu_X$ non è assolutamente continua rispetto a $m$.
:::

## Esercizi

::: solution exr:radn-hahn-line
$P = [1, 3]$ e $N = [0, 1)$. Per la @prop:radn-density-parts, $\nu^+([0, 3]) = \int_1^3 (x - 1) \, dx = 2$, $\nu^-([0, 3]) = \int_0^1 (1 - x) \, dx = \frac12$ e $|\nu|([0, 3]) = \frac52$. Per verifica, $\nu([0, 3]) = 2 - \frac12 = \frac32$.
:::

::: solution exr:radn-dirac-lebesgue
No: $m(\{0\}) = 0 < \delta_0(\{0\})$. No: $\delta_0((1, 2)) = 0 < m((1, 2))$. Sì: con $E = \{0\}$, $m(E) = 0$ e $\delta_0(\mathbb{R} \setminus E) = 0$.
:::

::: solution exr:radn-twice
$2\mu(A) = \int_A 2 \, d\mu$, quindi $\frac{d(2\mu)}{d\mu} = 2$, e per l'unicità nel @thm:radn-radon-nikodym ogni altra versione è uguale a $2$ quasi ovunque. Nello stesso modo $\mu(A) = \int_A \frac12 \, d(2\mu)$, quindi $\frac{d\mu}{d(2\mu)} = \frac12$.
:::

::: solution exr:radn-variation-sup
Per una partizione $A_1, \dots, A_k$ di $A$, $\sum_i |\nu(A_i)| \le \sum_i |\nu|(A_i) = |\nu|(A)$. La partizione $A \cap P$, $A \cap N$ dà $\nu^+(A) + \nu^-(A) = |\nu|(A)$, quindi il valore massimo è raggiunto. Per $\nu = f \cdot \mu$, la @prop:radn-density-parts dà $|\nu|(A) = \int_A |f| \, d\mu$.
:::

::: solution exr:radn-chain-three
Tutte e tre le misure sono σ-finite, e $\frac{d\nu}{d\mu} = e^{-x}$, $\frac{d\lambda}{d\mu} = x e^{-x}$. Poiché $e^{-x} > 0$, gli insiemi di misura $\nu$ nulla coincidono con quelli di misura $m$ nulla, quindi $\lambda \ll \nu$. Per la @prop:radn-chain-rule, $x e^{-x} = \frac{d\lambda}{d\nu} e^{-x}$ quasi ovunque, quindi $\frac{d\lambda}{d\nu} = x$.

Inoltre $\mu \ll \nu$. La regola della catena per $\mu \ll \nu \ll \mu$ dà $1 = \frac{d\mu}{d\mu} = \frac{d\mu}{d\nu} \frac{d\nu}{d\mu}$ quasi ovunque, quindi $\frac{d\mu}{d\nu} = e^x = 1 / \frac{d\nu}{d\mu}$.
:::

::: solution exr:radn-dirac-plus-lebesgue
Sia $\nu = \delta_0 + m$. Allora $m \ll m$ e $\delta_0 \perp m$, poiché $m(\{0\}) = 0$ e $\delta_0(\mathbb{R} \setminus \{0\}) = 0$. Per l'unicità nel @thm:radn-lebesgue-decomposition, $\nu_a = m$, con densità $1$, e $\nu_s = \delta_0$.

Se $\delta_0(A) + m(A) = 0$, allora $m(A) = 0$, quindi $m \ll \delta_0 + m$. Sia $g = \mathbf{1}_{\mathbb{R} \setminus \{0\}}$. Allora $\int_A g \, d(\delta_0 + m) = \delta_0(A \setminus \{0\}) + m(A \setminus \{0\}) = 0 + m(A)$. Quindi $\frac{dm}{d(\delta_0 + m)} = g$. Questa funzione vale $0$ nell'atomo di $\delta_0$.
:::

::: solution exr:radn-partition
Una funzione $\mathcal{G}$-misurabile è costante su $\{1, 2, 3\}$ e su $\{4, 5, 6\}$. Le medie danno $\mathbb{E}[f \mid \mathcal{G}] = \frac{1 + 4 + 9}{3} = \frac{14}{3}$ su $\{1, 2, 3\}$ e $\frac{16 + 25 + 36}{3} = \frac{77}{3}$ su $\{4, 5, 6\}$. Con $\mathcal{H} = \{\emptyset, \Omega\}$, $\mathbb{E}[\, \cdot \mid \mathcal{H}]$ è la media. Entrambi i membri della @prop:radn-tower valgono $\frac12 \big( \frac{14}{3} + \frac{77}{3} \big) = \frac{91}{6} = \frac{1 + 4 + 9 + 16 + 25 + 36}{6}$.
:::

::: solution exr:radn-hahn-proof
Chiamiamo $E \in \mathcal{A}$ grande se $\sup \{\nu(F) : F \subseteq E\} = \infty$. Supponi che $X$ sia grande. Per un $E$ grande, scegli $F \subseteq E$ con $\nu(F) \ge |\nu(E)| + 1$. Allora $|\nu(F)| \ge 1$ e $\nu(E \setminus F) = \nu(E) - \nu(F) \le -1$. Ogni $G \subseteq E$ soddisfa $\nu(G) = \nu(G \cap F) + \nu(G \setminus F)$, quindi uno tra $F$ e $E \setminus F$ è grande.

Comincia con $E_0 = X$. Dato un insieme grande $E_{k-1}$, dividilo come sopra, e siano $E_k$ un pezzo grande e $D_k$ l'altro pezzo. Gli insiemi $D_1, D_2, \dots$ sono disgiunti, poiché $D_j$ ed $E_j$ sono disgiunti e $D_k \subseteq E_{k-1} \subseteq E_j$ per $k > j$. Ognuno soddisfa $|\nu(D_k)| \ge 1$, quindi la serie $\sum_k \nu(D_k)$ non converge. Questo contraddice la @def:radn-signed. Dunque $\sup \nu < \infty$ e, scambiando $\nu$ con $-\nu$, $\inf \nu > -\infty$.
:::

::: solution exr:radn-jordan-proof
Sia $\lambda_1(E) = 0$ e $\lambda_2(X \setminus E) = 0$, e poni $P' = X \setminus E$ e $N' = E$. Per $A \subseteq P'$, $\nu(A) = \lambda_1(A) \ge 0$, e per $A \subseteq N'$, $\nu(A) = -\lambda_2(A) \le 0$. Quindi $(P', N')$ è una decomposizione di Hahn, e $\lambda_1(A) = \lambda_1(A \cap P') = \nu(A \cap P')$.

Per il @thm:radn-hahn, gli insiemi $P \setminus P'$ e $P' \setminus P$ sono di misura nulla per $\nu$. Quindi $\nu(A \cap P') - \nu(A \cap P) = \nu(A \cap (P' \setminus P)) - \nu(A \cap (P \setminus P')) = 0$, e $\lambda_1 = \nu^+$. Allora $\lambda_2 = \lambda_1 - \nu = \nu^-$.
:::

::: solution exr:radn-rn-proof
Unicità: siano $g, g' \ge 0$ due funzioni che soddisfano l'@eq:radn-rn, e siano $X_k$ insiemi di misura $\nu$ finita con unione $X$. Per $A = X_k \cap \{g > g'\}$, $\int_A g \, d\mu = \nu(A) = \int_A g' \, d\mu \le \nu(X_k) < \infty$. Quindi $\int_A (g - g') \, d\mu = 0$ con $g - g' > 0$ su $A$, e $\mu(A) = 0$ per la @prop:lint-zero-ae. L'unione su $k$ dà $\mu\{g > g'\} = 0$, e nello stesso modo $\mu\{g' > g\} = 0$.

Il caso con segno: $\nu \ll \mu$ implica $\nu^\pm \ll \mu$ (@sec:radn-absolute). Sono misure finite, quindi ammettono derivate $g_\pm \ge 0$ con $\int g_\pm \, d\mu = \nu^\pm(X) < \infty$. Allora $g = g_+ - g_-$ è integrabile e $\int_A g \, d\mu = \nu^+(A) - \nu^-(A) = \nu(A)$. Se $g'$ è un'altra derivata, allora per $A = \{g > g'\}$, $\int_A (g - g') \, d\mu = \nu(A) - \nu(A) = 0$, quindi $\mu(A) = 0$ come prima.
:::

::: solution exr:radn-epsilon-delta-proof
Supponi che l'affermazione non valga per qualche $\varepsilon > 0$. Allora per ogni $n$ esiste $A_n$ con $\mu(A_n) < 2^{-n}$ e $|\nu|(A_n) \ge \varepsilon$. Sia $U_n = \bigcup_{k \ge n} A_k$ e $B = \bigcap_n U_n = \limsup_n A_n$. Poiché $\sum_n \mu(A_n) < \infty$, la @prop:mct-borel-cantelli dà $\mu(B) = 0$, quindi $|\nu|(B) = 0$, poiché $|\nu| \ll \mu$. Ma gli $U_n$ decrescono verso $B$, $|\nu|(U_n) \ge |\nu|(A_n) \ge \varepsilon$ e $|\nu|$ è finita. Quindi la continuità dall'alto dà $|\nu|(B) \ge \varepsilon$, una contraddizione.

La misura $\nu(A) = \int_A \frac{dx}{x}$ è assolutamente continua rispetto a $m$ per la @prop:mct-density-measure. Ma $\nu((0, \delta)) = \infty$ mentre $m((0, \delta)) = \delta$, per ogni $\delta$. La dimostrazione si ferma alla continuità dall'alto, che richiede $|\nu|(U_1) < \infty$.
:::

::: solution exr:radn-radon1913
Se $\nu = g \cdot m$ con $0 \le g \le K$, allora $\nu(I) = \int_I g \, dm \le K m(I)$.

Viceversa, un insieme aperto di $\mathbb{R}$ è un'unione numerabile e disgiunta di intervalli aperti. Quindi per ogni $U \subseteq [0, 1]$ relativamente aperto, sommando su intervalli di questo tipo si ottiene $\nu(U) \le K m(U)$. Per un insieme di Borel $A$ e $\varepsilon > 0$, il @thm:omeas-regularity dà un aperto $U \supseteq A$ con $m(U \cap [0, 1]) < m(A) + \varepsilon$. Allora $\nu(A) \le \nu(U \cap [0, 1]) \le K m(A) + K \varepsilon$. Quindi $\nu(A) \le K m(A)$ per ogni $A$ di Borel, e $\nu \ll m$.

Sia $g = \frac{d\nu}{dm}$ e $A = \{g > K\}$. Allora $\int_A g \, dm = \nu(A) \le K m(A)$, quindi $\int_A (g - K) \, dm \le 0$ con $g - K > 0$ su $A$. Dunque $m(A) = 0$, e si può supporre $0 \le g \le K$.
:::

::: solution exr:radn-nikodym1930
Sia $\mathcal{C}$ la classe degli insiemi $C \in \mathcal{A}$ che sono unioni numerabili di insiemi di misura $\nu$ finita. È chiusa per unioni numerabili. Sia $s = \sup \{\mu(C) : C \in \mathcal{C}\} \le \mu(X)$. Scegli $C_j \in \mathcal{C}$ con $\mu(C_j) \to s$. Allora $C_0 = \bigcup_j C_j \in \mathcal{C}$ e $\mu(C_0) = s$.

Se $A \subseteq X \setminus C_0$ ha $\nu(A) < \infty$, allora $C_0 \cup A \in \mathcal{C}$, quindi $s + \mu(A) \le s$ e $\mu(A) = 0$. Perciò ogni insieme misurabile $A \subseteq X \setminus C_0$ ha $\nu(A) = \infty$ oppure $\mu(A) = 0$, e in questo secondo caso $\nu(A) = 0$.

Su $C_0$ le restrizioni di $\mu$ e $\nu$ sono σ-finite, quindi il @thm:radn-radon-nikodym dà lì una densità $g_0$. Poni $g = g_0$ su $C_0$ e $g = \infty$ su $X \setminus C_0$. Per $A \subseteq X \setminus C_0$, $\int_A \infty \, d\mu$ vale $\infty$ se $\mu(A) > 0$ e $0$ se $\mu(A) = 0$, cioè $\nu(A)$ in entrambi i casi. Sommando le parti su $C_0$ e fuori da $C_0$ si ottiene $\nu = g \cdot \mu$. Per esempio, la misura che vale $\infty$ su ogni insieme di lunghezza positiva e $0$ sugli insiemi di misura $m$ nulla è $\infty \cdot m$.
:::

::: solution exr:radn-compute
Per $F(x) = x^2$ il rapporto su $(s, s + w]$ è $\frac{(s + w)^2 - s^2}{w} = 2s + w$. In $0.3$ i rapporti sono $0.5625$, $0.5977$, $0.599991$ e $0.59999996$ per $n = 4$, $8$, $16$ e $24$. Tendono a $2 \cdot 0.3 = 0.6$. Il punto $0.5$ è l'estremo destro del suo intervallo, quindi il rapporto è $1 - 2^{-n}$: $0.9375$, $0.99609$, $0.999985$ e $0.99999994$. Tendono a $1$, la densità in $0.5$.

Per la misura di Cantor in $0.5$, ogni rapporto è $0$: gli intervalli di livello $n \ge 3$ che contengono $0.5$ sono contenuti in $(\frac13, \frac23)$, dove $c$ è costante. In $\frac14$, che appartiene a $C$, i rapporti sono $1.333$, $5.333$, $21.33$ e $341.3$. A meno di un fattore limitato, crescono come $2^{n (1 - \log 2 / \log 3)}$, poiché $c(\frac14) - c(\frac14 - h)$ diventa $4$ volte più piccola quando $h$ diventa $9$ volte più piccolo. Quindi lì la derivata è $\infty$, come suggerisce $\mu_c \perp m$.
:::

::: solution exr:radn-lean
La misura con densità $f$ è `μ.withDensity f`, con `(μ.withDensity f) s = ∫⁻ a in s, f a ∂μ`. La densità costante $2$ usa `MeasureTheory.withDensity_const`.

```lean
import Mathlib.MeasureTheory.Measure.WithDensity

open MeasureTheory
open scoped ENNReal

theorem withDensity_one_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity 1 = μ :=
  withDensity_one

theorem withDensity_two_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity (fun _ ↦ (2 : ℝ≥0∞)) = (2 : ℝ≥0∞) • μ :=
  withDensity_const 2
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
