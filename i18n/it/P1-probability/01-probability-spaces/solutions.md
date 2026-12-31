---
title: Soluzioni
source: content/P1-probability/01-probability-spaces/solutions.md
source_hash: "d2cc2228"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ps-outcomes-events
1. Un esito è una coppia ordinata $(c_1, c_2)$ di due carte diverse. Ci sono $52 \cdot 51 = 2652$ esiti.
2. L'evento è $\{(1, 5), (1, 6), (2, 6), (5, 1), (6, 1), (6, 2)\}$, con 6 esiti, quindi la sua probabilità è $\frac{6}{36} = \frac16$.
3. Esattamente uno tra $A$ e $B$: $(A \cap B^c) \cup (A^c \cap B)$. Almeno due tra $A$, $B$, $C$: $(A \cap B) \cup (A \cap C) \cup (B \cap C)$.
:::

::: answer chk:ps-beyond-finite
1. La prima testa esce dopo il lancio 3 quando i primi tre lanci danno croce, con probabilità $\frac18$. Come somma: $1 - \frac12 - \frac14 - \frac18 = \frac18$.
2. Ogni punto ha probabilità 0, quindi la somma darebbe 0 per ogni insieme, anche per il quadrato intero, che deve avere probabilità 1. Inoltre, una somma su un insieme non numerabile di termini positivi non ha significato come numero.
3. Dividi $[0, 1]$ in $n$ pezzi di lunghezza $\frac1n$. La diagonale sta nell'unione di $n$ quadratini di lato $\frac1n$, con area totale $n \cdot \frac{1}{n^2} = \frac1n$. Quindi la sua probabilità è al più $\frac1n$ per ogni $n$, ed è 0.
:::

::: answer chk:ps-axioms
1. Gli atomi sono $\{1\}$, $\{2\}$ e $\{3, 4\}$, quindi la σ-algebra è $\{\varnothing, \{1\}, \{2\}, \{3, 4\}, \{1, 2\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\}$, con $2^3 = 8$ membri.
2. No. L'insieme $\mathbb{N}$ stesso non è finito, quindi la regola 1 non vale. La regola 2 non vale nemmeno: il complementare di un insieme finito è infinito.
3. No. L'estensione per somma dà $\mathbb{P}(\Omega) = 0.5 + 0.3 + 0.3 = 1.1$, non 1.
:::

::: answer chk:ps-rules
1. $\mathbb{P}(A \cap B) = 0.6 + 0.5 - 0.8 = 0.3$, e $\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.3$.
2. No. Il principio di inclusione-esclusione darebbe $\mathbb{P}(A \cup B) = 0.7 + 0.6 - 0.2 = 1.1 > 1$.
3. Per il principio di inclusione-esclusione e $\mathbb{P}(A \cup B) \le 1$: $\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$.
:::

::: answer chk:ps-continuity
1. L'unione è $(0, 1]$. La continuità dal basso dà $\mathbb{P}((0, 1]) = \lim (1 - \frac1n) = 1$.
2. $\mathbb{P}(D_n) = 2^{-n}$. Gli eventi decrescono e la loro intersezione è l'evento in cui tutta la sequenza è $HTHT\ldots$, un solo esito. La sua probabilità è $\lim 2^{-n} = 0$.
3. Gli eventi non sono monotoni: $A_1 = [0, \frac12]$ non è un sottoinsieme di $A_2 = [\frac12, 1]$, e $A_2$ non è un sottoinsieme di $A_1$. Qui $\mathbb{P}(A_n) = \frac12$ per ogni $n$, ma gli insiemi non tendono a un insieme limite.
:::

::: answer chk:ps-discrete
1. $\sum_{k=1}^{\infty} 2^{-3k} = \frac{1/8}{1 - 1/8} = \frac17$.
2. $\sum_{n=0}^{\infty} 3^{-n} = \frac{1}{1 - 1/3} = \frac32$, quindi $c = \frac23$.
3. Lo spazio campionario $\{H, T\}^{\mathbb{N}}$ non è numerabile e ogni esito ha probabilità 0. La somma di pesi tutti uguali a 0 è 0, non 1.
:::

::: answer chk:ps-uniform-interval
1. $\frac13 + \frac14 = \frac{7}{12}$. La prima cifra è dispari su $[0.1, 0.2)$, $[0.3, 0.4)$, $[0.5, 0.6)$, $[0.7, 0.8)$ e $[0.9, 1)$, quindi la probabilità è $5 \cdot 0.1 = 0.5$.
2. L'intervallo $[3, 3.5]$ ha probabilità $\frac{0.5}{4} = \frac18$, e il punto 5 ha probabilità 0. Il totale è $\frac18$.
3. $\frac{2\ell}{\pi d} = \frac{2}{\pi} \approx 0.637$, che è più di $\frac12$.
:::

::: answer chk:ps-vitali
1. Sì: $\frac56 - \frac13 = \frac12$ è razionale. Sì: $(\sqrt2 - 1) - (\sqrt2 - \frac54) = \frac14$ è razionale.
2. «Al più uno» dà $v = w$ nella dimostrazione che gli insiemi $V_r$ sono disgiunti. «Almeno uno» dà il punto $v$ nella classe di $y$ nella dimostrazione che l'unione è $[0, 1)$.
3. I punti di $[0.7, 0.75)$ vanno in $[0.95, 1)$ e i punti di $[0.75, 0.9)$ vanno in $[0, 0.15)$. L'insieme ruotato è $[0, 0.15) \cup [0.95, 1)$, con lunghezza $0.15 + 0.05 = 0.2$, la stessa di prima.
:::

## Esercizi

::: solution exr:ps-axioms-compute
1. $\mathbb{P}(A \cup B) = 0.5 + 0.4 - 0.1 = 0.8$.
2. Per le leggi di De Morgan, $A^c \cap B^c = (A \cup B)^c$, quindi la sua probabilità è $1 - 0.8 = 0.2$.
3. $\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.4$, per la regola della differenza con $A \cap B \subseteq A$.
4. Esattamente uno si verifica su $(A \cup B) \setminus (A \cap B)$, quindi la probabilità è $0.8 - 0.1 = 0.7$.
:::

::: solution exr:ps-sigma-check
1. Sì. I complementari si accoppiano: $\{1, 2\}$ con $\{3, 4\}$, e $\varnothing$ con $\Omega$. Ogni unione di membri è un membro.
2. No. La regola 2 non vale: manca il complementare $\{3, 4\}$ di $\{1, 2\}$.
3. Sì. I membri sono tutte le unioni dei tre atomi $\{1\}$, $\{2\}$ e $\{3, 4\}$, e ce ne sono $2^3 = 8$. Il complementare di un'unione di atomi è l'unione degli altri atomi.
4. No. La regola 2 non vale: manca $\varnothing = \Omega^c$.
:::

::: solution exr:ps-impossible-values
1. Il principio di inclusione-esclusione darebbe $\mathbb{P}(A \cup B) = 0.6 + 0.7 - 0.2 = 1.1$, ma una probabilità è al più 1.
2. $A \cap B \subseteq A$, quindi per la monotonia $\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0.3$, non $0.4$.
3. $A \subseteq A \cup B$, quindi $\mathbb{P}(A \cup B) \ge \mathbb{P}(A) = 0.5$, non $0.4$.
:::

::: solution exr:ps-dice-events
1. Il più grande dei due numeri è al più 4 per $4 \cdot 4 = 16$ coppie e al più 3 per $9$ coppie. Quindi è esattamente 4 per $16 - 9 = 7$ coppie, con probabilità $\frac{7}{36}$.
2. Il prodotto è dispari solo quando tutti e due i numeri sono dispari, per $3 \cdot 3 = 9$ coppie. Per la regola del complementare, la probabilità di un prodotto pari è $1 - \frac{9}{36} = \frac34$.
3. La somma è 10 per 3 coppie, 11 per 2 coppie e 12 per 1 coppia. La probabilità è $\frac{6}{36} = \frac16$.
4. Le coppie $(i, i + 1)$ per $i = 1, \ldots, 5$ e quelle scambiate: 10 coppie, con probabilità $\frac{10}{36} = \frac{5}{18}$.
:::

::: solution exr:ps-discrete-weights
1. $\sum_{n=1}^{\infty} 4^{-n} = \frac{1/4}{1 - 1/4} = \frac13$, quindi $c = 3$.
2. $\sum_{k=0}^{\infty} 3 \cdot 4^{-(2k+1)} = \frac34 \cdot \frac{1}{1 - 1/16} = \frac34 \cdot \frac{16}{15} = \frac45$.
3. $\sum_{n=3}^{\infty} 3 \cdot 4^{-n} = 3 \cdot \frac{4^{-3}}{1 - 1/4} = \frac{1}{16}$. Verifica: $1 - \frac34 - \frac{3}{16} = \frac{1}{16}$.
:::

::: solution exr:ps-union-bound-use
1. Sia $F_k$ l'evento «il test $k$ dà un falso allarme». Per il @thm:union-bound, $\mathbb{P}(F_1 \cup \cdots \cup F_{20}) \le 20 \cdot 0.002 = 0.04$.
2. Per le leggi di De Morgan, $(A_1 \cap \cdots \cap A_n)^c = A_1^c \cup \cdots \cup A_n^c$. La regola del complementare e la disuguaglianza di Boole danno
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) = 1 - \mathbb{P}(A_1^c \cup \cdots \cup A_n^c) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. Con $A_k = F_k^c$, tutti i test sono superati con probabilità almeno $1 - 0.04 = 0.96$.
:::

::: solution exr:ps-first-head-even
1. L'evento è l'unione disgiunta degli eventi $\{2k\}$, $k \ge 1$. Per l'additività numerabile e la serie geometrica,
$$ \sum_{k=1}^{\infty} (1 - p)^{2k - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{p(1 - p)}{p(2 - p)} = \frac{1 - p}{2 - p} . $$
2. Per $p = \frac12$: $\frac{1/2}{3/2} = \frac13$. Inoltre $\frac{1 - p}{2 - p} < \frac12$ significa $2 - 2p < 2 - p$, cioè $p > 0$, che vale. A parole: raggruppa i lanci a coppie $(1, 2)$, $(3, 4)$ e così via. In ogni coppia la prima testa è più probabile al lancio di posto dispari che a quello di posto pari, poiché $(1 - p)^{2k-2} p > (1 - p)^{2k-1} p$.
3. $\sum_{k=1}^{\infty} (1 - p)^{3k - 1} p = \frac{p (1 - p)^2}{1 - (1 - p)^3}$. Per $p = \frac12$ ottieni $\frac{1/8}{7/8} = \frac17$, come nel @chk:ps-discrete.
:::

::: solution exr:ps-two-sided-bound
La disuguaglianza di destra è la disuguaglianza di Boole per tre eventi. Per quella di sinistra, la formula per tre eventi dà
$$ \mathbb{P}(A \cup B \cup C) = S_1 - S_2 + \mathbb{P}(A \cap B \cap C) \ge S_1 - S_2 , $$
poiché una probabilità è non negativa. Le due stime differiscono di $S_2$, quindi sono vicine quando le intersezioni a due a due hanno probabilità piccole. Allora la somma $S_1$ è una buona stima della probabilità dell'unione.
:::

::: solution exr:ps-uniform-events
1. $x^2 < \frac12$ significa $x < \frac{1}{\sqrt2}$ per $x \ge 0$. L'evento è $[0, \frac{1}{\sqrt2})$, con probabilità $\frac{1}{\sqrt2} \approx 0.707$.
2. L'evento è l'unione dei 10 intervalli disgiunti $[0.00, 0.01)$, $[0.11, 0.12)$, e così via fino a $[0.99, 1)$, ognuno di lunghezza $0.01$. La probabilità è $0.1$.
3. Per $x \in [0, 1]$, $\sin(\pi x) > \frac12$ significa $\frac{\pi}{6} < \pi x < \frac{5\pi}{6}$, quindi l'evento è $(\frac16, \frac56)$, con probabilità $\frac23$.
4. Gli intervalli $[\frac13, \frac12]$, $[\frac15, \frac14]$, e così via, sono a due a due disgiunti. Per l'additività numerabile,
$$ \sum_{k=1}^{\infty} \left(\frac{1}{2k} - \frac{1}{2k + 1}\right) = \frac12 - \frac13 + \frac14 - \frac15 + \cdots = 1 - \ln 2 \approx 0.307 . $$
La serie centrale ha somme parziali $1 - (1 - \frac12 + \frac13 - \cdots + \frac{1}{2N + 1})$, che tendono a $1 - \ln 2$.
:::

::: solution exr:ps-inclusion-exclusion-three
1. Applica la regola per due eventi a $A \cup B$ e $C$:
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A \cup B) + \mathbb{P}(C) - \mathbb{P}((A \cup B) \cap C) . $$
Qui $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$, e la regola per due eventi dà la sua probabilità $\mathbb{P}(A \cap C) + \mathbb{P}(B \cap C) - \mathbb{P}(A \cap B \cap C)$. Sviluppa anche $\mathbb{P}(A \cup B)$ e raccogli i termini.
2. Sia $D_k$ l'evento «divisibile per $k$». Allora $\mathbb{P}(D_k) = \lfloor 1000/k \rfloor / 1000$, e $D_2 \cap D_3 = D_6$, e così via. Il conteggio è
$$ 500 + 333 + 200 - 166 - 100 - 66 + 33 = 734 , $$
quindi la probabilità è $0.734$.
:::

::: solution exr:ps-lean-union-bound
Il teorema di Mathlib si applica direttamente:

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) :=
  measure_iUnion_le A
```

L'enunciato in Lean non richiede che gli insiemi `A n` siano misurabili, cioè eventi. Una misura in Mathlib assegna un valore a ogni sottoinsieme, con la sua misura esterna, e la disuguaglianza di Boole vale per tutti i sottoinsiemi. I valori appartengono a $[0, \infty]$, quindi la somma esiste sempre. Nemmeno l'istanza `IsProbabilityMeasure P` serve.
:::

::: solution exr:ps-buffon-simulation
1. Con $\pi \approx 3.14159$, gli errori sono $0.510$, $0.157$, $0.017$, $0.008$ e $0.004$. Non diminuiscono di un fattore 10 a ogni passo. In quattro passi diminuiscono di un fattore circa 120, vicino a $\sqrt{10}^4 = 100$, quindi l'errore si comporta come $1/\sqrt{n}$, con oscillazioni casuali.
2. Le frazioni sono vicine a $\frac{2}{\pi} \approx 0.6366$, e per $n = 10^6$ se ne scostano di circa $0.0005$, da un seme all'altro.
3. Sostituisci la riga `s := Direction(rng)` con `s := rng.Float64()`. Con $\ell = d = 1$ la frazione tende a $\frac{\ell}{2d} = 0.5$, non a $\frac{2}{\pi}$.
:::

::: hint exr:ps-continuity-full
1. Dati $A_1, A_2, \ldots$ disgiunti, poni $B_n = A_1 \cup \cdots \cup A_n$. Gli eventi $B_n$ crescono verso $\bigcup_k A_k$, e l'additività finita dà $\mathbb{P}(B_n) = \sum_{k \le n} \mathbb{P}(A_k)$.
2. Poni $C_n = \bigcup_{k > n} A_k$. Gli eventi $C_n$ decrescono verso $\varnothing$, e $\mathbb{P}(\bigcup_k A_k) = \sum_{k \le n} \mathbb{P}(A_k) + \mathbb{P}(C_n)$.
:::

::: hint exr:ps-generated-partition
1. Dimostra che la famiglia di tutte le unioni di atomi è una σ-algebra, e che ogni σ-algebra che contiene gli atomi contiene tutte queste unioni. Scelte diverse di atomi danno unioni diverse, poiché gli atomi sono disgiunti e non vuoti.
2. Per una σ-algebra finita $\mathcal{F}$ e $\omega \in \Omega$, poni $C(\omega)$ l'intersezione di tutti i membri di $\mathcal{F}$ che contengono $\omega$. Dimostra che gli insiemi distinti $C(\omega)$ formano una partizione e generano $\mathcal{F}$.
:::

::: hint exr:ps-countable-null
1. Gli intervalli hanno lunghezza totale al più $\sum_k \varepsilon 2^{-k} = \varepsilon$.
2. Dopo $n$ passi restano $2^n$ intervalli chiusi di lunghezza $3^{-n}$; chiama $K_n$ la loro unione. Ogni $K_n$ è un'unione finita di intervalli, quindi è un boreliano, e $K = \bigcap_n K_n$. Usa la continuità dall'alto.
3. Scrivi i punti in base 3. I punti di $K$ sono quelli con uno sviluppo in base 3 che usa solo le cifre 0 e 2. Confronta con le sequenze di monete della @sec:ps-beyond-finite.
:::

::: hint exr:ps-atoms-countable
Per ogni $n \ge 1$, ci sono al più $n$ esiti con $\mathbb{P}(\{\omega\}) > \frac1n$, altrimenti $n + 1$ di questi avrebbero probabilità totale maggiore di 1. L'insieme degli esiti con probabilità positiva è l'unione, al variare di $n$, di questi insiemi finiti.
:::

::: hint exr:ps-buffon
1. Disegna il triangolo rettangolo con l'ago come ipotenusa e la perpendicolare alle linee come cateto. Un ago con $\ell \le d$ tocca due linee solo se è perpendicolare alle linee, con $\theta = \frac{\pi}{2}$ e $x = \frac{d}{2} = \frac{\ell}{2}$, un insieme di area 0.
2. Calcola l'area della regione $x \le \frac{\ell}{2} \sin\theta$ nel rettangolo, come nella @sec:ps-uniform-interval, e dividi per $\frac{\pi d}{4}$.
3. Risolvi $\frac{h}{n} \approx \frac{2\ell}{\pi d}$ rispetto a $\pi$.
4. L'ago attraversa una linea quando $x \le \min(\frac{\ell}{2} \sin\theta, \frac{d}{2})$. Spezza l'integrale in $\theta_0 = \arcsin(d/\ell)$. La risposta è
$$ \frac{2\ell}{\pi d}\left(1 - \sqrt{1 - d^2/\ell^2}\right) + 1 - \frac{2}{\pi} \arcsin\frac{d}{\ell} . $$
:::
