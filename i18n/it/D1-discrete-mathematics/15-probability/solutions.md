---
title: Soluzioni
source: content/D1-discrete-mathematics/15-probability/solutions.md
source_hash: "3b0aff5a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dp-spaces
1. I numeri coincidono in 6 dei 36 esiti, quindi differiscono con probabilità $30/36 = 5/6$. Le somme 2, 3 e 4 derivano da $1 + 2 + 3 = 6$ esiti, con probabilità $1/6$.
2. $p(c) = 1 - 1/2 - 1/3 = 1/6$, e $\mathbb{P}(\{a, c\}) = 1/2 + 1/6 = 2/3$.
3. Per la parte 5 della @prop:dp-rules, $\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge 0.6 + 0.7 - 1 = 0.3$.
:::

::: answer chk:dp-conditional
1. La somma 8 deriva dai 5 esiti $(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$, quindi la risposta è $1/5$.
2. $\mathbb{P}(\text{rossa}_1 \mid \text{rossa}_2) = (6/20) / (3/5) = 1/2$.
3. $\mathbb{P}(I \mid T) = 0.095 / (0.095 + 0.045) \approx 0.679$.
:::

::: answer chk:dp-independence
1. Sì: $\mathbb{P}(\text{cuori}) = 1/4$, $\mathbb{P}(\text{asso}) = 1/13$, e l'asso di cuori ha probabilità $1/52 = \frac{1}{4} \cdot \frac{1}{13}$.
2. $0 \le \mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$, quindi $\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$.
3. No. $\mathbb{P}(A \cap B) = 0$, ma $\mathbb{P}(A) \, \mathbb{P}(B) > 0$.
:::

::: answer chk:dp-expectation
1. $0 \cdot \frac14 + 1 \cdot \frac12 + 2 \cdot \frac14 = 1$.
2. Per linearità, $10 \cdot \frac16 = \frac53$.
3. $\mathbb{E}[X^2] = (1 + 4 + 9 + 16 + 25 + 36)/6 = 91/6 \approx 15.17$, e $\mathbb{E}[X]^2 = 49/4 = 12.25$. Sono diversi; la differenza è la varianza.
:::

::: answer chk:dp-variance
1. $100 \cdot \frac12 \cdot \frac12 = 25$.
2. $\mathbb{P}(X \ge 10) \le 2/10 = 1/5$.
3. Serve $1/(4T \cdot 0.005^2) \le 0.05$, quindi $T \ge 200\,000$.
:::

::: answer chk:dp-trials
1. $\binom{6}{3}/2^6 = 20/64 = 5/16$, e $1 - 2^{-6} = 63/64$.
2. Serve $\binom{n}{2} \ge 365$, quindi $n(n - 1) \ge 730$. Poiché $27 \cdot 26 = 702$ e $28 \cdot 27 = 756$, la risposta è $n = 28$.
3. $4 H_4 = 4 \cdot \frac{25}{12} = \frac{25}{3} \approx 8.33$.
:::

::: answer chk:dp-method
1. $K_4$ ha 6 archi, quindi qualche taglio ne ha almeno 3. L'insieme $S$ di due vertici dà un taglio con 4 archi.
2. $\binom{4}{4} \, 2^{1 - 6} = 1/32$.
3. Se tutti i valori fossero al più 2, la media sarebbe al più 2 per la @def:expectation-finite.
:::

## Esercizi

::: solution exr:dp-counting
1. Gli esiti sono le $6^3 = 216$ terne. Tre numeri diversi si hanno in $6 \cdot 5 \cdot 4 = 120$ di esse, quindi la probabilità è $5/9$.
2. Gli esiti sono le $\binom{52}{5}$ mani. Scegli 2 dei 4 assi e 3 delle 48 altre carte: $\binom{4}{2} \binom{48}{3} / \binom{52}{5} = 103\,776 / 2\,598\,960 \approx 0.040$.
3. Gli esiti sono le $3^6 = 729$ parole. Per il @thm:multinomial-count, $6!/(2!\,2!\,2!) = 90$ parole usano ogni lettera due volte, quindi la probabilità è $90/729 = 10/81$.
4. Lo scambio dei valori 1 e 2 è una biiezione tra le permutazioni con 1 prima di 2 e quelle con 2 prima di 1. Quindi la probabilità è $1/2$.
:::

::: solution exr:dp-dice-events
1. $\mathbb{P}(A) = \mathbb{P}(B) = 1/2$. Le somme 10, 11, 12 derivano da $3 + 2 + 1 = 6$ esiti, quindi $\mathbb{P}(C) = 1/6$. L'evento $A \cap C$ è $\{(4, 6), (6, 4), (6, 5), (6, 6)\}$, quindi $\mathbb{P}(C \mid A) = (4/36)/(1/2) = 2/9$ e $\mathbb{P}(A \mid C) = 4/6 = 2/3$.
2. $A \cap B$ è «entrambi i dadi sono pari», con $9/36 = 1/4 = \mathbb{P}(A) \, \mathbb{P}(B)$: indipendenti. $\mathbb{P}(A \cap C) = 4/36$, ma il prodotto è $3/36$: non indipendenti. $B \cap C$ è «la somma è 10 o 12», con probabilità $4/36$, contro il prodotto $3/36$: non indipendenti.
3. Ciascuno tra $A \cap B$, $A \cap D$ e $B \cap D$ è «entrambi i dadi sono pari», con probabilità $1/4$, quindi i tre eventi sono a due a due indipendenti. $A \cap B \cap D$ è pure «entrambi i dadi sono pari», con $1/4 \ne 1/8$, quindi non sono indipendenti.
:::

::: solution exr:dp-expectation-small
1. Il numero $N$ di lanci ha $\mathbb{P}(N = 1) = 1/2$, $\mathbb{P}(N = 2) = 1/4$ e $\mathbb{P}(N = 3) = 1/4$, poiché il terzo lancio avviene dopo due croci indipendentemente da ciò che mostra. Quindi $\mathbb{E}[N] = 1/2 + 2/4 + 3/4 = 7/4$.
2. $M \le k$ quando entrambi i dadi mostrano al più $k$, quindi $\mathbb{P}(M \le k) = k^2/36$. Per la @prop:dp-tail-sum, $\mathbb{E}[M] = \sum_{k=0}^{5} (1 - k^2/36) = 6 - 55/36 = 161/36 \approx 4.47$.
3. I due dadi sono indipendenti, ciascuno con varianza $35/12$, quindi la somma ha varianza $35/6$ per la @prop:dp-variance-rules.
:::

::: solution exr:dp-binomial-small
1. Il numero $X$ di risposte corrette è binomiale con $n = 10$ e $q = 1/4$. Quindi $\mathbb{P}(X \ge 8) = \bigl(\binom{10}{8} 3^2 + \binom{10}{9} 3 + 1\bigr)/4^{10} = 436/1\,048\,576 \approx 0.00042$.
2. La media è $10/4 = 2.5$ e la varianza è $10 \cdot \frac14 \cdot \frac34 = 1.875$.
3. $X \ge 8$ implica $\lvert X - 2.5 \rvert \ge 5.5$, quindi la disuguaglianza di Chebyshev dà $\mathbb{P}(X \ge 8) \le 1.875/5.5^2 \approx 0.062$. La stima è vera, ma circa 150 volte troppo grande.
:::

::: solution exr:dp-bayes-tests
1. Dato lo stato di salute, i due risultati sono indipendenti, quindi $\mathbb{P}(TT \mid I) = 0.95^2$ e $\mathbb{P}(TT \mid I^c) = 0.05^2$. Per il @thm:bayes-finite, $\mathbb{P}(I \mid TT) = 0.009025/(0.009025 + 0.002475) \approx 0.785$.
2. Con probabilità a priori $0.161$, la formula di Bayes dà $0.95 \cdot 0.161 / (0.95 \cdot 0.161 + 0.05 \cdot 0.839) \approx 0.785$, di nuovo lo stesso valore.
3. Dividi la formula di Bayes per $I$ per la formula di Bayes per $I^c$. Il rapporto di probabilità $\mathbb{P}(I \mid \cdot)/\mathbb{P}(I^c \mid \cdot)$ parte da $1/99$, e ogni risultato positivo lo moltiplica per $0.95/0.05 = 19$. La probabilità supera $0.99$ quando il rapporto supera 99, quindi quando $19^k > 9801$. Poiché $19^3 = 6859$ e $19^4 = 130\,321$, servono quattro risultati positivi.
:::

::: solution exr:dp-monty-random
Supponi di scegliere la porta 1. Ciascuna delle sei coppie (posizione dell'auto, porta aperta) con la porta 2 o 3 aperta ha probabilità $\frac13 \cdot \frac12 = \frac16$. Il conduttore mostra una capra in quattro di esse: l'auto dietro la porta 1 (due casi), dietro la porta 2 con la porta 3 aperta, e dietro la porta 3 con la porta 2 aperta. Cambiare vince in questi ultimi due. Quindi la risposta è $(2/6)/(4/6) = 1/2$. Nella @fig:monty-hall il conduttore non apre mai la porta con l'auto, quindi la sua scelta porta informazione. Qui il conduttore avrebbe potuto mostrare l'auto. La capra dietro la sua porta esclude i due casi in cui l'avrebbe fatto, e in entrambi l'auto non era dietro la tua porta.
:::

::: solution exr:dp-fixed-points
1. Sia $A_i$ l'evento $\sigma(i) = i$. Ci sono $(n - 1)!$ permutazioni che fissano $i$, quindi $\mathbb{P}(A_i) = 1/n$. Per l'@eq:dp-count-mean la media è $n \cdot \frac1n = 1$.
2. Sia $X = \sum_i \chi_{A_i}$. Allora $X^2 = \sum_i \chi_{A_i} + \sum_{i \ne j} \chi_{A_i \cap A_j}$, poiché $\chi_{A_i}^2 = \chi_{A_i}$. Per $i \ne j$ ci sono $(n - 2)!$ permutazioni che fissano $i$ e $j$, quindi $\mathbb{E}[X^2] = 1 + n(n - 1) \cdot \frac{(n-2)!}{n!} = 2$. Per la @prop:dp-variance-rules, $\operatorname{Var}(X) = 2 - 1 = 1$.
3. $X \ge 4$ implica $\lvert X - 1 \rvert \ge 3$, che ha probabilità al più $1/3^2 = 1/9$ per il @thm:chebyshev-finite.
4. Sì. Una variabile aleatoria con media 1 e varianza 1 può valere 0 con probabilità vicina a $0.37$; i valori di $X$ almeno 2 bilanciano gli zeri.
:::

::: solution exr:dp-chebyshev-dice
1. Per linearità $\mathbb{E}[S] = 100 \cdot \frac72 = 350$. I dadi sono indipendenti, quindi $\operatorname{Var}(S) = 100 \cdot \frac{35}{12} \approx 291.7$.
2. $\mathbb{P}(\lvert S - 350 \rvert \ge 50) \le 291.7/2500 \approx 0.117$.
3. $S/n$ ha media $7/2$ e varianza $\frac{1}{n^2} \cdot n \cdot \frac{35}{12} = \frac{35}{12 n}$ per la @prop:dp-variance-rules. Applica il @thm:chebyshev-finite con $t = \varepsilon$.
:::

::: solution exr:dp-simulate
Un'esecuzione con il seme 1 ha dato i seguenti numeri; i tuoi saranno leggermente diversi.

1. Per $n = 10, 20, 23, 30, 40, 50$ le stime sono state $0.1168$, $0.4117$, $0.5078$, $0.7058$, $0.8909$ e $0.9700$. I valori esatti dall'@eq:dp-birthday sono $0.1169$, $0.4114$, $0.5073$, $0.7063$, $0.8912$ e $0.9704$.
2. Con 10000 esecuzioni ciascuna, le medie sono state $29.37$, $224.61$ e $518.04$, contro $n H_n = 29.29$, $224.96$ e $518.74$.
3. La stima ha varianza $p(1 - p)/T \le 1/(4T)$, quindi la sua deviazione standard è al più $0.0016$ per $T = 100\,000$. La disuguaglianza di Chebyshev dice che un errore di $0.007$ o superiore ha probabilità al più $0.052$. Tutti gli errori della parte 1 sono sotto $0.001$.
:::

::: solution exr:dp-lean-linearity
1. Svolgi la definizione, distribuisci il prodotto sulla somma e spezza la somma:

```lean
theorem expect_add {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X Y : Ω → ℚ) :
    expect p (X + Y) = expect p X + expect p Y := by
  simp [expect, mul_add, Finset.sum_add_distrib]
```

2. Porta la costante fuori dalla somma con `Finset.mul_sum` e confronta i termini:

```lean
theorem expect_smul {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (c : ℚ) (X : Ω → ℚ) :
    expect p (fun ω => c * X ω) = c * expect p X := by
  unfold expect
  rw [Finset.mul_sum]
  apply Finset.sum_congr rfl
  intro ω _
  ring
```

3. Il termine $p(\omega) \cdot 1$ sopravvive su $A$ e il termine $p(\omega) \cdot 0$ si annulla fuori da $A$:

```lean
theorem expect_indicator {Ω : Type} [Fintype Ω] [DecidableEq Ω] (p : Ω → ℚ) (A : Finset Ω) :
    expect p (fun ω => if ω ∈ A then 1 else 0) = ∑ ω ∈ A, p ω := by
  unfold expect
  simp only [mul_ite, mul_one, mul_zero]
  rw [Finset.sum_ite_mem, Finset.univ_inter]
```

4. Nessuna di queste condizioni. La linearità è un fatto sulle somme finite e vale per ogni funzione di peso. Le condizioni $p \ge 0$ e $\sum p = 1$ contano per $\mathbb{P}(\Omega) = 1$ e per disuguaglianze come la @prop:dp-markov.
:::

::: hint exr:dp-coupon-tail
Ogni scatola non contiene il tipo $i$ con probabilità $1 - 1/n$, indipendentemente, e $1 - x \le e^{-x}$. Per la parte 2, somma le $n$ stime: $n e^{-t/n} \le n e^{-\ln n - c} = e^{-c}$. Per la parte 3, prendi $c = \ln 100$, che dà $t = \lceil 200 \ln 100 \rceil = 922$ scatole, quasi il doppio della media.
:::

::: hint exr:dp-cut-greedy
Ogni mossa aggiunge almeno un arco al taglio, e il taglio ha al più $m$ archi, quindi il processo termina. Alla fine ogni vertice ha almeno metà dei suoi archi nel taglio. Somma su tutti i vertici: la somma conta ogni arco del taglio due volte e dà $2 \lvert \text{taglio} \rvert \ge \sum_v d(v)/2 = m$. Per la parte 3, un insieme $S$ con $s$ vertici di $K_{2k}$ dà un taglio con $s(2k - s) \le k^2$ archi.
:::

::: hint exr:dp-independent-order
Se $u$ e $v$ sono adiacenti ed entrambi appartengono a $I$, ciascuno viene prima dell'altro. Per la parte 2, tra $v$ e i suoi $d(v)$ vicini, ciascuno è primo con la stessa probabilità. Poi usa l'@eq:dp-count-mean e la parte 1 della @prop:dp-first-moment.
:::

::: hint exr:dp-quicksort
Finché non si sceglie un perno da $\{z_i, \dots, z_j\}$, questi numeri restano insieme in una lista. Se il primo di questi perni cade strettamente tra $z_i$ e $z_j$, li separa definitivamente. Ciascuno dei $j - i + 1$ numeri ha la stessa probabilità di essere questo primo perno. Per la parte 3, raggruppa le coppie per $d = j - i + 1$: ci sono $n - d + 1$ coppie con un dato $d$, e $\sum_{d=2}^{n} (n + 1 - d) \cdot \frac{2}{d} = 2(n + 1)(H_n - 1) - 2(n - 1)$. Un'esecuzione di `QuickCompares` con 2000 prove per $n = 1000$ ha dato la media $10\,987.0$, contro $2 \cdot 1001 \cdot H_{1000} - 4000 \approx 10\,985.9$.
:::
