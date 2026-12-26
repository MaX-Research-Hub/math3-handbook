---
title: Soluzioni
source: content/N3-real-analysis/09-baire/solutions.md
source_hash: "3015b309"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:baire-meagre
1. Sì. I numeri $m + 1/n$ si accumulano solo negli interi, e gli interi appartengono all'insieme, poiché $m + 1 = m + 1/1$. Quindi l'insieme è chiuso. È numerabile, quindi non contiene alcun intervallo, e il suo interno è vuoto.
2. L'asse $x$ è chiuso e non contiene alcun disco, quindi è raro in $\mathbb{R}^2$. Un insieme raro è magro, quindi è anche magro.
3. L'intervallo $(0, 1)$ è l'unione degli intervalli chiusi $[\tfrac1n, 1 - \tfrac1n]$ per $n \ge 3$, e $[0, 1]$ è l'intersezione degli intervalli aperti $(-\tfrac1n, 1 + \tfrac1n)$ per $n \ge 1$.
:::

::: answer chk:baire-theorem
1. La dimostrazione usa il teorema dell'intersezione di Cantor, che richiede insiemi chiusi. Palle aperte incapsulate con raggi che tendono a $0$ possono avere intersezione vuota, come mostrano gli intervalli $(0, \tfrac1n)$. La palla aperta $B(c_n, 2r_n)$ in $U_n$ fa sì che anche la palla chiusa $B_n$ stia in $U_n$.
2. Nello spazio $[0, 1]$ l'interno di $[\tfrac1n, 1]$ è $(\tfrac1n, 1]$ per $n \ge 2$. Gli insiemi $F_0 = \{0\}$ e $F_1 = \{1\}$ hanno interno vuoto. Quindi $F_n$ ha interno non vuoto esattamente quando $n \ge 2$.
3. Sì. Una successione di Cauchy di interi è costante a partire da un certo indice, quindi lo spazio è completo. Inoltre ogni punto è isolato, quindi l'unico insieme denso è $\mathbb{N}$ stesso, e ogni intersezione di insiemi densi è $\mathbb{N}$.
:::

::: answer chk:baire-first-uses
1. È completo, come sottoinsieme chiuso di $\mathbb{R}$. Ma ogni punto $1/n$ è isolato, poiché la palla di raggio $\tfrac{1}{n(n+1)}$ centrata in quel punto non contiene alcun altro punto dell'insieme. Solo $0$ non è isolato. Ciò è coerente con la @prop:baire-perfect-uncountable, poiché l'insieme è numerabile.
2. Ogni palla centrata in $0$ contiene punti con valori $0$ e $1$, che differiscono di $1$. Per $x \ne 0$ la funzione è costante sulla palla di raggio $|x|$. Quindi $G_1 = G_2 = \mathbb{R} \setminus \{0\}$, e la funzione è continua esattamente nei punti $x \ne 0$.
3. Sì. L'insieme $\mathbb{Z}$ è chiuso, quindi è un insieme $G_\delta$ per il punto 2 dell'@ex:baire-g-delta: $\mathbb{Z} = \bigcap_n \{ x : d(x, \mathbb{Z}) < \tfrac1n \}$.
:::

::: answer chk:baire-nowhere
1. Lo sviluppo è $\tfrac58 = 0.1010000\ldots_2$, con le prime quattro cifre $1, 0, 1, 0$. Le pendenze contano le cifre $0$ meno le cifre $1$, quindi $D_1 = -1$, $D_2 = 0$, $D_3 = -1$ e $D_4 = 0$.
2. La condizione è $\tfrac{b}{4} > 1 + \tfrac{3\pi}{2} \approx 5.712$, cioè $b > 22.85$. Quindi i numeri interi dispari $b \ge 23$ la soddisfano.
3. Sì. La disuguaglianza triangolare inversa dà $\big| |t - \tfrac12| - |x - \tfrac12| \big| \le |t - x|$ per ogni $x$. Per $\sqrt{x}$ prendi il punto $1$: $|\sqrt{t} - 1| = |t - 1|/(\sqrt{t} + 1) \le |t - 1|$. Quindi $\sqrt{x}$ appartiene a $E_1$, e a ogni $E_n$, poiché $E_1 \subseteq E_n$. Una funzione in $E_n$ può comunque avere una pendenza infinita in un punto, qui in $0$.
:::

::: answer chk:baire-class-one
1. Sia $f_n(x) = \max(0, 1 - n|x|)$. Allora $f_n(0) = 1$ per ogni $n$, e per $x \ne 0$ si ha $f_n(x) = 0$ appena $n > 1/|x|$.
2. L'insieme $\{ x : |f_m(x) - f_k(x)| \le \delta \}$ è la controimmagine dell'insieme chiuso $[-\delta, \delta]$ tramite la funzione continua $f_m - f_k$, quindi è chiuso. L'insieme $F_N$ è l'intersezione di questi insiemi per ogni $m, k \ge N$, e l'intersezione di insiemi chiusi è chiusa.
3. No. La funzione assume i valori $0$ e $1$ su $[0, 1]$, ma non il valore $\tfrac12$. Per la @prop:darboux una derivata su un intervallo assume tutti i valori compresi tra due suoi valori. Osserva che $\mathbf{1}_{\mathbb{Z}}$ è di prima classe di Baire, poiché $\mathbb{Z}$ è chiuso (@ex:baire-class-one). Quindi il @cor:baire-derivative non risolve questa questione.
:::

::: answer chk:baire-uniform-boundedness
1. No. Per $x = 0$ tutti i valori sono $0$, ma per $x \ne 0$ i valori $n x$ non sono limitati. Le norme $\lVert T_n \rVert = n$ non sono limitate e per il punto 2 del @thm:baire-uniform-boundedness i punti in cui la famiglia non è limitata formano un insieme residuale. Qui è l'insieme $\mathbb{R} \setminus \{0\}$.
2. La sua distanza da $x_0$ è $\lVert s u \rVert = s \lVert u \rVert \le s < r$.
3. Qui $D_1(t) = 1 + 2 \cos t$, che è almeno $0$ esattamente quando $|t| \le \tfrac{2\pi}{3}$. Per la parità,
$$ \int_{-\pi}^{\pi} |D_1| = 2 \Big( \int_0^{2\pi/3} (1 + 2 \cos t) \, dt - \int_{2\pi/3}^{\pi} (1 + 2 \cos t) \, dt \Big) = 2 \Big( \tfrac{2\pi}{3} + \sqrt3 - \tfrac{\pi}{3} + \sqrt3 \Big) = \tfrac{2\pi}{3} + 4\sqrt3 . $$
Quindi $L_1 = \tfrac13 + \tfrac{2\sqrt3}{\pi} \approx 1.436$, maggiore della stima dal basso $\tfrac{4}{\pi^2} \log 2 \approx 0.281$ dell'@eq:baire-lebesgue-constants.
:::

## Esercizi

::: solution exr:baire-nowhere-dense-sets
1. È raro. L'insieme è chiuso, poiché il suo unico punto di accumulazione $0$ gli appartiene, ed è numerabile, quindi non contiene alcun intervallo.
2. Non è raro. La sua chiusura è $[0, 1]$, il cui interno $(0, 1)$ non è vuoto.
3. È raro. Usiamo il punto 1 della @prop:baire-nowhere-dense-balls. Sia $U$ un insieme aperto non vuoto e scegliamo un intervallo $[k/10^n, (k + 1)/10^n]$ contenuto in $U$. Ogni numero dell'intervallo aperto $V$ da $k/10^n + 5/10^{n+1}$ a $k/10^n + 6/10^{n+1}$ ha la cifra $5$ nella posizione $n + 1$ in ciascuno dei suoi sviluppi decimali. Quindi $V \subseteq U$ non interseca l'insieme.
4. È raro. Il grafico è chiuso, essendo l'insieme degli zeri della funzione continua $(x, y) \mapsto y - f(x)$. Ogni disco attorno a un punto $(x, f(x))$ del grafico contiene punti $(x, y)$ con $y \ne f(x)$, che non appartengono al grafico. Quindi il grafico non contiene alcun disco.
5. In $\mathbb{R}^2$ la circonferenza è chiusa e non contiene alcun disco, quindi è un insieme raro. In se stessa la circonferenza è tutto lo spazio, il cui interno è l'intera circonferenza, quindi non è un insieme raro.
:::

::: solution exr:baire-meagre-sets
1. L'insieme $\mathbb{Q}$ è l'unione numerabile degli insiemi $\{q\}$, che sono rari, e l'insieme di Cantor $C$ è raro (@ex:baire-nowhere-dense). Quindi $\mathbb{Q} \cup C$ è un'unione numerabile di insiemi rari, ed è magro. È denso, poiché contiene $\mathbb{Q}$, e non numerabile, poiché contiene $C$.
2. Se $[0, 1]$ fosse magro in $\mathbb{R}$, il suo sottoinsieme $(0, 1)$ sarebbe magro. È un insieme aperto non vuoto dello spazio completo $\mathbb{R}$, il che contraddice il punto 2 del @cor:baire-category.
3. L'insieme $\mathbb{R} \times \{0\}$ è una retta, quindi è raro in $\mathbb{R}^2$ (@ex:baire-nowhere-dense), e magro. L'insieme $\mathbb{Q} \times \mathbb{R}$ è l'unione delle rette verticali $\{q\} \times \mathbb{R}$, che sono una quantità numerabile, quindi è magro in $\mathbb{R}^2$, benché sia denso.
:::

::: solution exr:baire-g-delta-forms
1. L'intervallo è chiuso, quindi è già un'unione di insiemi chiusi, e $[0, 1] = \bigcap_n (-\tfrac1n, 1 + \tfrac1n)$.
2. L'intervallo è aperto, quindi è già un'intersezione di insiemi aperti, e $(0, 1) = \bigcup_{n \ge 3} [\tfrac1n, 1 - \tfrac1n]$.
3. Sia $A = \{ 1/n : n \ge 1 \}$. È l'unione degli insiemi chiusi $\{1/n\}$. Non è chiuso, ma $A \cup \{0\}$ lo è. Quindi gli insiemi aperti $U_k = \{ x : d(x, A \cup \{0\}) < \tfrac1k \} \setminus \{0\}$ hanno intersezione $(A \cup \{0\}) \setminus \{0\} = A$.
4. Per de Morgan, $\mathbb{R} \setminus A = \bigcap_n (\mathbb{R} \setminus \{1/n\})$, un'intersezione di insiemi aperti, e $\mathbb{R} \setminus A = \bigcup_k (\mathbb{R} \setminus U_k)$, un'unione di insiemi chiusi. Quindi tutti e quattro gli insiemi sono sia $G_\delta$ sia $F_\sigma$.
:::

::: solution exr:baire-continuity-points-examples
1. In $0$, $|f(x)| \le |x|$, quindi $f$ vi è continua. Per $a \ne 0$, ogni intorno di $a$ contiene razionali, dove $f$ è vicino ad $a$, e irrazionali, dove $f$ vale $0$. Quindi $f$ non è continua in $a$. L'insieme è $\{0\} = \bigcap_n (-\tfrac1n, \tfrac1n)$.
2. Per $x \ne 0$ la funzione è una composizione di funzioni continue vicino a $x$, quindi è continua. Ogni intorno di $0$ contiene punti dove $\sin(1/x)$ vale $1$ e $-1$, quindi non è continua in $0$. L'insieme è l'insieme aperto $\mathbb{R} \setminus \{0\}$, un insieme $G_\delta$ con un solo insieme aperto.
3. La funzione è localmente costante in ogni punto tranne $0$ e $1$, e ha un salto in questi due punti. L'insieme è l'insieme aperto $\mathbb{R} \setminus \{0, 1\}$.
:::

::: solution exr:baire-closed-sets
1. Per un insieme chiuso $A$, $\overline{A} = A$, quindi $\operatorname{int} \overline{A} = \operatorname{int} A$.
2. L'insieme $A = \overline{U} \setminus U$ è chiuso, come intersezione di $\overline{U}$ con l'insieme chiuso $X \setminus U$. Sia $V$ un insieme aperto contenuto in $A$. Se $V$ avesse un punto $x$, allora $x \in \overline{U}$, e l'insieme aperto $V$ intorno a $x$ intersecherebbe $U$. Ma $V \subseteq A$ non incontra $U$. Quindi $V = \varnothing$, e per il punto 1 l'insieme $A$ è raro.
3. La chiusura di $\overline{A}$ è $\overline{A}$, quindi entrambe le condizioni dicono $\operatorname{int} \overline{A} = \varnothing$. L'insieme $\mathbb{Q}$ ha interno vuoto in $\mathbb{R}$, ma non è raro (@ex:baire-nowhere-dense).
:::

::: solution exr:baire-real-line
Siano $A_1, A_2, \dots$ insiemi rari in $\mathbb{R}$ e sia $I_0 = [0, 1]$. Supponiamo che sia stato scelto l'intervallo chiuso $I_{n-1}$ di lunghezza positiva. Il suo interno è un insieme aperto non vuoto, quindi per il punto 1 della @prop:baire-nowhere-dense-balls contiene un insieme aperto non vuoto che non incontra $A_n$, e questo insieme aperto contiene un intervallo aperto $(c, d)$ con $c < d$. Sia $I_n = [c + \tfrac{d - c}{3}, d - \tfrac{d - c}{3}]$. Allora $I_n \subseteq I_{n-1}$, $I_n \cap A_n = \varnothing$ e $I_n$ ha lunghezza positiva.

Per la @prop:reals-nested-intervals gli intervalli $I_n$ hanno un punto comune $x$. Per ogni $n$, $x \in I_n$, quindi $x \notin A_n$. Dunque $x$ non appartiene a nessun $A_n$ e gli insiemi $A_n$ non coprono $\mathbb{R}$.
:::

::: solution exr:baire-irrationals
1. L'insieme degli irrazionali è l'intersezione degli insiemi aperti $\mathbb{R} \setminus \{q\}$ al variare di $q$ nell'insieme numerabile $\mathbb{Q}$, quindi è un $G_\delta$. Supponiamo che sia l'unione di insiemi chiusi $F_1, F_2, \dots$. Ciascun $F_n$ non contiene alcun razionale, quindi non contiene alcun intervallo, ed è raro per il punto 1 dell'@exr:baire-closed-sets. Allora $\mathbb{R} = \bigcup_{q \in \mathbb{Q}} \{q\} \cup \bigcup_n F_n$ è magro in se stesso, il che contraddice il punto 2 del @cor:baire-category.
2. Il numero $x \sqrt2$ è razionale esattamente quando $x = q/\sqrt2$ con $q \in \mathbb{Q}$. Quindi l'insieme è l'intersezione degli insiemi aperti $\mathbb{R} \setminus \{ q/\sqrt2 \}$ al variare di $q \in \mathbb{Q}$. Ciascuno di essi è denso, quindi l'intersezione è un insieme $G_\delta$ denso per il @thm:baire-category.
3. Sia $D = \{ d_1, d_2, \dots \}$ un insieme numerabile denso di $X$, e supponiamo che $D = \bigcap_n U_n$ con ogni $U_n$ aperto. Ciascun $U_n$ contiene l'insieme denso $D$, quindi è denso. Gli insiemi $V_k = X \setminus \{d_k\}$ sono aperti e densi poiché nessun punto di $X$ è isolato. La famiglia numerabile di tutti gli $U_n$ e di tutti i $V_k$ ha intersezione $D \setminus D = \varnothing$. Questo contraddice il @thm:baire-category, poiché $X$ è non vuoto e completo.
:::

::: solution exr:baire-dense-g-delta
1. Sia $G = \bigcap_n U_n$ con ogni $U_n$ aperto. Ogni $U_n$ contiene $G$, quindi è denso. Supponiamo che $G = \{ g_1, g_2, \dots \}$ sia numerabile, con un elenco finito se $G$ è finito. Gli insiemi $X \setminus \{g_k\}$ sono aperti e densi poiché nessun punto è isolato. L'intersezione di tutti gli $U_n$ e di tutti gli insiemi $X \setminus \{g_k\}$ è $G \setminus G = \varnothing$. Questo contraddice il @thm:baire-category. Quindi $G$ è non numerabile.
2. Sia $G = \bigcap_n U_n$ e $H = \bigcap_n V_n$ con tutti gli $U_n$ e $V_n$ aperti. Come nel punto 1 sono densi. L'insieme $G \cap H$ è l'intersezione della famiglia numerabile di tutti gli $U_n$ e $V_n$. Quindi è un insieme $G_\delta$ e denso per il @thm:baire-category.
3. Lo spazio $\mathbb{R}$ è completo e non ha punti isolati, quindi per il punto 1 un insieme $G_\delta$ denso di $\mathbb{R}$ è non numerabile. Sia $J$ un intervallo aperto e sia $G = \bigcap_n U_n$ un insieme $G_\delta$ denso di $\mathbb{R}$. Scegliamo $c < d$ con $[c, d] \subseteq J$. Lo spazio $[c, d]$ è completo e non ha punti isolati. L'insieme $G \cap (c, d)$ è l'intersezione degli insiemi $U_n \cap (c, d)$, che sono aperti in $[c, d]$. È denso in $[c, d]$: un aperto non vuoto di $[c, d]$ contiene un intervallo aperto interno a $(c, d)$, che interseca $G$. Per il punto 1 l'insieme $G \cap (c, d)$ è non numerabile, e lo è anche $G \cap J$.
:::

::: solution exr:baire-quotients-compute
1. Per $b = 3$ il programma dà $Q_4 \approx 18.95$ e $Q_{40} \approx 141631$, e la pendenza di $\log_2 Q_k$ per $k = 4, \dots, 40$ è circa $0.364$, vicina a $1 - \log 2/\log 3 \approx 0.369$. Per $b = 13$ dà $Q_4 \approx 33$ e $Q_{40} \approx 2.78 \cdot 10^9$, con pendenza circa $0.726$, vicina a $1 - \log 2/\log 13 \approx 0.730$. Più $b$ è grande, più in fretta crescono i rapporti. Qui $ab = 6.5$, quindi la @prop:baire-weierstrass-function si applica a $b = 13$.
2. In $0$ il programma dà $Q_k = k + \tfrac{10}{9}$ per ogni $k$, a causa del passo $h = 9/2^{k+4}$. Tutte le cifre binarie di $0$ sono $0$, quindi $D_n = n$. Infatti $s(2^j h) = 2^{j-n}$ per $h = 2^{-n}$ e $j < n$, e $s(2^j h) = 0$ per $j \ge n$, quindi $T(h)/h = n$. I rapporti crescono come $k$, senza limitazioni. Nel punto diadico vicino a $\tfrac{3}{10}$ i valori si ripetono $1.6, 1.6, 2.52, 1.92$ con il periodo $4$ delle cifre. Restano limitati, come le pendenze $D_n$, e non convergono, quindi $T$ non vi ha derivata.
3. I rapporti esatti sono $|(\tfrac12 + h)^2 - \tfrac14|/|h| = |1 + h|$, con valore massimo $1 + 2^{-k}$ in $h = 2^{-k}$. Il programma dà questi valori per $k \le 25$, se ne discosta per $k = 26$ e $k = 27$, e dà esattamente $1$ per $k \ge 28$. Un numero in virgola mobile ha $53$ cifre binarie, quindi $f(x + h)$ vicino a $\tfrac14$ porta un errore di arrotondamento fino a $2^{-55}$. La divisione per $|h| \ge 2^{-k-1}$ lo porta fino a $2^{k-54}$, che supera $2^{-k}$ vicino a $k = 27$. Le stime dell'errore $E_k$ dell'@alg:baire-difference-quotients lo mostrano.
:::

::: solution exr:baire-lean
Il primo enunciato è `dense_iInter_of_isOpen_nat`. Uno spazio metrico completo è uno spazio di Baire per un'istanza di Mathlib, quindi l'enunciato richiede soltanto `CompleteSpace X`. Il secondo e il terzo enunciato sono `IsGδ.setOfPred_irrational` e `IsGδ.setOfPred_continuousAt`. Il quarto è `banach_steinhaus`, per le applicazioni lineari continue `E →L[ℝ] F`.

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {U : ℕ → Set X}
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen_nat ho hd

example : IsGδ {x : ℝ | Irrational x} :=
  IsGδ.setOfPred_irrational

example (f : ℝ → ℝ) : IsGδ {x | ContinuousAt f x} :=
  IsGδ.setOfPred_continuousAt f

example {E F ι : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    [NormedAddCommGroup F] [NormedSpace ℝ F] (T : ι → E →L[ℝ] F)
    (h : ∀ x, ∃ C, ∀ i, ‖T i x‖ ≤ C) : ∃ C', ∀ i, ‖T i‖ ≤ C' :=
  banach_steinhaus h
```
:::

::: solution exr:baire-hamel
1. Lo spazio $V_n$ ha dimensione finita, quindi è chiuso per il @cor:nsp-finite-dim. Sia $Y$ un sottospazio che contiene una palla $B(x, r)$. Per $v \ne 0$ il punto $x + \tfrac{r}{2} v/\lVert v \rVert$ appartiene alla palla, quindi appartiene a $Y$. Sottraiamo $x \in Y$ e moltiplichiamo per $2\lVert v \rVert/r$: allora $v \in Y$. Dunque $Y = V$. Il vettore $e_{n+1}$ non sta in $V_n$, poiché la decomposizione nella base è unica. Quindi $V_n \ne V$ e $V_n$ ha interno vuoto.
2. Supponiamo che la base sia infinita. Ogni vettore è una combinazione finita dei $e_k$, quindi $V = \bigcup_n V_n$. Ciascun $V_n$ è chiuso con interno vuoto per il punto 1, quindi è raro (@exr:baire-closed-sets) e $V$ è magro in se stesso. Ciò contraddice il punto 2 del @cor:baire-category. Dunque la base è finita e $V$ ha dimensione finita.
3. I polinomi $1, x, x^2, \dots$ formano una base di Hamel numerabile dello spazio dei polinomi, e lo spazio ha dimensione infinita. Per il punto 2 nessuna norma lo rende uno spazio di Banach.
:::

::: solution exr:baire-monotone
1. Per $s < t$ in $[c, d]$ l'applicazione $f \mapsto f(t) - f(s)$ è continua su $C[0, 1]$, poiché $|f(t) - g(t)| \le \lVert f - g \rVert_\infty$. Quindi $\{ f : f(s) \le f(t) \}$ è chiuso, e $M_{c,d}$ è l'intersezione di questi insiemi al variare di $s < t$ in $[c, d]$.
2. Sia $f \in M_{c,d}$ e $\varepsilon > 0$. Per la continuità uniforme esistono $t_0 < t_1$ in $[c, d]$ con $f(t_1) - f(t_0) < \tfrac{\varepsilon}{4}$. Sia $\psi$ un singolo dente: la funzione continua che vale $\tfrac{\varepsilon}{2}$ in $t_0$, lineare su $[t_0 - \eta, t_0]$ e su $[t_0, t_0 + \eta]$, e $0$ fuori da $(t_0 - \eta, t_0 + \eta)$, con $0 < \eta < t_1 - t_0$. Sia $g = f + \psi$. Allora $\lVert g - f \rVert_\infty = \tfrac{\varepsilon}{2}$, e $g(t_1) - g(t_0) < \tfrac{\varepsilon}{4} - \tfrac{\varepsilon}{2} < 0$. Quindi $g \notin M_{c,d}$, e nessuna palla intorno a $f$ è contenuta in $M_{c,d}$.
3. Sia $f$ monotona su un intervallo di lunghezza positiva. L'intervallo contiene un $[c, d]$ con $c < d$ razionali. Allora $f \in M_{c,d}$ oppure $-f \in M_{c,d}$. L'applicazione $f \mapsto -f$ è un'isometria di $C[0, 1]$, quindi gli insiemi $-M_{c,d}$ sono anch'essi chiusi con interno vuoto. Quindi queste funzioni appartengono all'unione numerabile degli insiemi rari $M_{c,d}$ e $-M_{c,d}$, che è magra.
:::

::: solution exr:baire-c-one-meagre
1. L'insieme $L_n$ è l'intersezione degli insiemi $\{ f : |f(t) - f(s)| \le n |t - s| \}$, che sono chiusi come nell'@exr:baire-monotone. Sia $f \in C[0, 1]$ e $\varepsilon > 0$. Scegliamo un polinomio $p$ con $\lVert f - p \rVert_\infty < \tfrac{\varepsilon}{2}$, poniamo $M = \max |p'|$ e scegliamo $m$ con $\varepsilon m > n + M$. Sia $g = p + \varepsilon s(mt)$. Allora $\lVert g - f \rVert_\infty < \varepsilon$. Per $s < t$ nell'intervallo $[0, \tfrac{1}{2m}]$, dove la funzione a dente di sega ha pendenza $\varepsilon m$, si ottiene $|g(t) - g(s)| \ge (\varepsilon m - M)(t - s) > n (t - s)$. Quindi $g \notin L_n$ e $L_n$ ha interno vuoto.
2. Sia $f \in C^1[0, 1]$. La funzione $f'$ è continua sull'intervallo compatto $[0, 1]$, quindi $|f'| \le M$ per qualche $M$. Per il teorema di Lagrange $|f(t) - f(s)| \le M |t - s|$, quindi $f \in L_n$ per ogni $n \ge M$. Quindi $C^1[0, 1] \subseteq \bigcup_n L_n$, un insieme magro.
3. Sì. I polinomi appartengono a $C^1[0, 1]$ e sono densi per il @thm:weierstrass-approximation. Quindi $C^1[0, 1]$ è un insieme denso e magro.
:::

::: solution exr:baire-smooth
1. La funzione $f^{(n)}$ è derivabile, quindi è continua, e $A_n$ è la controimmagine dell'insieme chiuso $\{0\}$. Dunque $A_n$ è chiuso. Per ipotesi ogni $x$ appartiene a qualche $A_n$.
2. Lo spazio $\mathbb{R}$ è completo, quindi per il punto 3 del @cor:baire-category qualche $A_n$ ha interno non vuoto, che contiene un intervallo $(c, d)$ con $c < d$. Su $(c, d)$ la funzione $f^{(n)}$ vale $0$. Una funzione con derivata $0$ su un intervallo vi è costante. Dunque $f^{(n-1)}$ è costante su $(c, d)$ e per induzione $f$ è un polinomio di grado minore di $n$ su $(c, d)$.
3. Per il punto 3 del @cor:baire-category l'insieme aperto $\bigcup_n \operatorname{int} A_n$ è denso in $\mathbb{R}$. Dunque ogni intervallo aperto $J$ incontra qualche $\operatorname{int} A_n$, e l'insieme aperto $J \cap \operatorname{int} A_n$ contiene un intervallo di lunghezza positiva. Su questo intervallo $f$ è un polinomio per il punto 2.
:::

::: solution exr:baire-one-sided
1. L'insieme $R_n$ è chiuso. Sia $f_k \in R_n$ con $f_k \to f$ uniformemente, e sia $x_k \in [0, 1 - \tfrac1n]$ un punto per $f_k$. Una sottosuccessione di $(x_k)$ converge a un $x \in [0, 1 - \tfrac1n]$. Per $h \in (0, \tfrac1n]$,
$$ |f(x + h) - f(x)| \le |f(x + h) - f(x_k + h)| + 2 \lVert f - f_k \rVert_\infty + n h + |f(x_k) - f(x)| . $$
Lungo la sottosuccessione il primo, il secondo e il quarto termine tendono a $0$, per la continuità di $f$. Quindi $f \in R_n$ con il punto $x$.

L'insieme $R_n$ ha interno vuoto. Sia $f \in C[0, 1]$ e $\varepsilon > 0$. Scegliamo $p$, $M$ e $g = p + \varepsilon s(mt)$ come nella dimostrazione del @thm:baire-nowhere-differentiable, ora con $\varepsilon m > n + M$ e $m \ge n$. Sia $x \in [0, 1 - \tfrac1n]$ e sia $\tfrac{i+1}{2m}$ il più piccolo multiplo di $\tfrac{1}{2m}$ maggiore di $x$. Sia $h = \tfrac{i+1}{2m} - x$. Allora $0 < h \le \tfrac{1}{2m} \le \tfrac1n$ e $\varepsilon s(mt)$ è lineare su $[x, x + h]$ e il dente di sega vi ha pendenza $\pm \varepsilon m$. Quindi $|g(x + h) - g(x)| \ge (\varepsilon m - M) h > n h$ e $g \notin R_n$.
2. Sia $f$ dotata di derivata destra finita $L$ in $x \in [0, 1)$. Esiste un $\delta > 0$ tale che $|f(x + h) - f(x)| \le (|L| + 1) h$ per $0 < h < \delta$. Per $h \ge \delta$, $|f(x + h) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty/\delta) h$. Scegliamo un intero $n$ con $n \ge |L| + 1$, $n \ge 2 \lVert f \rVert_\infty / \delta$ e $n \ge 1/(1 - x)$. Allora $x \le 1 - \tfrac1n$ e $f \in R_n$.
3. Per il punto 1 ogni $R_n$ è raro, quindi $\bigcup_n R_n$ è magro e il suo complementare è residuale. Per il punto 2 ogni funzione esterna a $\bigcup_n R_n$ non ha derivata destra finita in alcun punto di $[0, 1)$. Un insieme che contiene un insieme residuale è residuale.
:::

::: solution exr:baire-holder
1. Poiché $0 < |h| \le 1$, esiste un intero $m \ge 0$ tale che $b^{-m} \le |h| < b^{1-m}$. Notiamo che $a = b^{-\alpha}$, quindi $a^m = (b^{-m})^\alpha \le |h|^\alpha$. Per $k < m$ il teorema di Lagrange dà $|\cos(b^k \pi (x + h)) - \cos(b^k \pi x)| \le b^k \pi |h|$. Per $k \ge m$ la differenza è al più $2$. Quindi
$$ |W(x + h) - W(x)| \le \pi |h| \sum_{k < m} (ab)^k + 2 \sum_{k \ge m} a^k \le \frac{\pi (ab)^m |h|}{ab - 1} + \frac{2 a^m}{1 - a} . $$
Qui $b^m |h| < b$, quindi $(ab)^m |h| < b a^m$. Entrambi i termini sono al più una costante moltiplicata per $a^m$, e $a^m \le |h|^\alpha$. Dunque la maggiorazione vale con $C = \pi b/(ab - 1) + 2/(1 - a)$.
2. Per l'@eq:baire-weierstrass-quotients, $|W(y_m) - W(x)| > c (ab)^m |y_m - x|$ con $c > 0$, e $|y_m - x| \ge 1/(2b^m)$. Quindi $|W(y_m) - W(x)| > \tfrac{c}{2} a^m = \tfrac{c}{2} b^{-m\alpha}$. Supponiamo che $|W(t) - W(x)| \le C |t - x|^\beta$ per $t$ vicino a $x$, con $\beta > \alpha$. Poiché $|y_m - x| \le 3/(2b^m)$, per ogni $m$ abbastanza grande
$$ \tfrac{c}{2} b^{-m\alpha} < C \big( \tfrac32 \big)^\beta b^{-m\beta} , \qquad \text{quindi} \qquad b^{m(\beta - \alpha)} < \tfrac{2C}{c} \big( \tfrac32 \big)^\beta . $$
Il primo membro tende a $\infty$, una contraddizione. Quindi l'esponente $\alpha$ del punto 1 non può essere aumentato in nessun punto.
:::

::: solution exr:baire-class-one-closed
1. Sia $f_n \to f$ in ogni punto con ogni $f_n$ continua. Le restrizioni delle $f_n$ a $F$ sono continue e convergono alla restrizione di $f$, quindi questa restrizione è di prima classe di Baire su $F$. L'insieme $F$ è chiuso in uno spazio completo, quindi è completo (@thm:cmpl-closed-subspace). Per il @thm:baire-class-one la restrizione è continua nei punti di un insieme denso di $F$, che è non vuoto poiché $F$ è non vuoto.
2. Sia $C$ l'insieme di Cantor, un insieme chiuso non vuoto con $E \subseteq C$. Sia $x \in C$ e $r > 0$, e scegliamo $n$ con $3^{-n} < r$. Il punto $x$ appartiene a un intervallo $I$ di $C_n$ di lunghezza $3^{-n}$, quindi $I \subseteq B(x, r)$. Gli estremi di $I$ appartengono a $E$. L'insieme $C \cap I$ è una copia di $C$ scalata di $3^{-n}$, quindi è non numerabile, e contiene punti che non stanno nell'insieme numerabile $E$. Dunque ogni intorno di un punto di $C$ contiene punti di $C$ in cui $\mathbf{1}_E$ vale $1$ e punti di $C$ in cui vale $0$. La restrizione di $\mathbf{1}_E$ a $C$ non è continua in alcun punto e, per il punto 1, $\mathbf{1}_E$ non è di prima classe di Baire.
3. Sia $F$ un insieme chiuso non vuoto di $\mathbb{R}$. Se $F$ contiene un punto irrazionale $x$, allora la funzione di Thomae è continua in $x$ (@ex:baire-continuity-sets), e lo è anche la sua restrizione a $F$. Altrimenti $F$ è uno spazio completo numerabile e, per la @prop:baire-perfect-uncountable, ha un punto isolato. Ogni funzione su $F$ è continua in un punto isolato. Dunque la restrizione a ogni insieme chiuso non vuoto ha un punto di continuità e, per il viceversa del punto 1, la funzione di Thomae è di prima classe di Baire.
:::
