---
title: Esercizi
source: content/D1-discrete-mathematics/15-probability/exercises.md
source_hash: "cc3c9436"
translator: agent
reviewed_by: ""
---

::: exercise exr:dp-counting {level=1}
Calcola ciascuna probabilità contando in uno spazio uniforme. Di' quali sono gli esiti.

1. Tre dadi equilibrati mostrano tre numeri diversi.
2. Una mano di 5 carte da un mazzo di 52 contiene esattamente due assi.
3. Una parola casuale di lunghezza 6 su $\{a, b, c\}$ usa ogni lettera due volte.
4. Una permutazione casuale di $1, \dots, 10$ mette 1 prima di 2.
:::

::: exercise exr:dp-dice-events {level=1}
Si lanciano due dadi equilibrati. Sia $A$ l'evento «il dado rosso è pari», $B$ l'evento «la somma è pari» e $C$ l'evento «la somma è almeno 10».

1. Calcola $\mathbb{P}(A)$, $\mathbb{P}(B)$, $\mathbb{P}(C)$, $\mathbb{P}(C \mid A)$ e $\mathbb{P}(A \mid C)$.
2. Quali delle coppie $A, B$ e $A, C$ e $B, C$ sono indipendenti?
3. Sia $D$ l'evento «il dado blu è pari». Gli eventi $A$, $B$ e $D$ sono a due a due indipendenti? Sono indipendenti?
:::

::: exercise exr:dp-expectation-small {level=1}
1. Si lancia una moneta equilibrata finché non esce testa o finché non è stata lanciata 3 volte. Calcola la distribuzione e la media del numero di lanci.
2. Sia $M$ il maggiore dei due numeri su due dadi equilibrati. Calcola $\mathbb{P}(M \le k)$ per $k = 1, \dots, 6$, poi $\mathbb{E}[M]$ con la @prop:dp-tail-sum.
3. Calcola la varianza della somma di due dadi equilibrati.
:::

::: exercise exr:dp-binomial-small {level=1}
Un test a scelta multipla ha 10 domande, ciascuna con 4 risposte di cui una è corretta. Uno studente indovina ogni risposta a caso.

1. Calcola la probabilità di avere almeno 8 risposte corrette.
2. Calcola la media e la varianza del numero di risposte corrette.
3. Usa la disuguaglianza di Chebyshev per stimare dall'alto la probabilità di avere almeno 8 risposte corrette, e confronta con la parte 1.
:::

::: exercise exr:dp-bayes-tests {level=2}
Nell'@ex:dp-test, una persona con un risultato positivo ripete il test una seconda volta, e i due risultati sono indipendenti dato lo stato di salute.

1. Calcola la probabilità che la persona sia malata, dati due risultati positivi.
2. Dimostra che la probabilità di malattia dopo il primo risultato positivo è la probabilità a priori giusta per il secondo test: la formula di Bayes con $\mathbb{P}(I \mid T) \approx 0.161$ al posto di $0.01$ dà la risposta della parte 1.
3. Quanti risultati positivi consecutivi sono necessari prima che la probabilità di malattia superi $0.99$?
:::

::: exercise exr:dp-monty-random {level=2}
Modifica il gioco di Monty Hall: il conduttore non sa dove sia l'automobile. Apre una delle due porte che non hai scelto a caso, con probabilità $1/2$ ciascuna. Dato che apre una porta con una capra, calcola la probabilità che cambiare vinca. Spiega la differenza rispetto alla @fig:monty-hall.
:::

::: exercise exr:dp-fixed-points {level=2}
Sia $\sigma$ una permutazione di $\{1, \dots, n\}$ scelta uniformemente a caso. Un punto fisso è un $i$ con $\sigma(i) = i$.

1. Dimostra che il numero atteso di punti fissi è 1 per ogni $n \ge 1$.
2. Dimostra che la sua varianza è 1 per $n \ge 2$. (Suggerimento: scrivi il quadrato di una somma di indicatrici come somma doppia.)
3. Usa la disuguaglianza di Chebyshev per dimostrare che la probabilità di avere almeno 4 punti fissi è al più $1/9$.
4. Per la @prop:ie-derangement-limit, la probabilità di non avere punti fissi tende a $1/e \approx 0.368$. È coerente con le parti 1 e 2?
:::

::: exercise exr:dp-chebyshev-dice {level=2}
Sia $S$ la somma di 100 dadi equilibrati.

1. Calcola $\mathbb{E}[S]$ e $\operatorname{Var}(S)$.
2. Usa la disuguaglianza di Chebyshev per stimare dall'alto $\mathbb{P}(\lvert S - 350 \rvert \ge 50)$.
3. Dimostra che per $n$ dadi, la probabilità che la media $S/n$ differisca da $7/2$ di almeno $\varepsilon$ è al più $35/(12 n \varepsilon^2)$.
:::

::: exercise exr:dp-simulate {level=2 compute=true}
Usa `examples/D1/simulate`, oppure scrivi il tuo programma con un generatore pseudocasuale.

1. Stima la probabilità di un compleanno in comune per $n = 10, 20, 23, 30, 40, 50$ persone con $T = 100\,000$ esecuzioni ciascuna, e confronta con l'@eq:dp-birthday.
2. Stima $\mathbb{E}[T]$ per il problema del collezionista con $n = 10, 50, 100$, e confronta con $n H_n$.
3. Per l'@eq:dp-simulation-error, quale errore ti aspetti nella parte 1? Le tue stime sono coerenti?
:::

::: exercise exr:dp-lean-linearity {level=2 lean=true}
Modella uno spazio di probabilità finito in Lean come un tipo `Ω` con `[Fintype Ω]` e una funzione di peso `p : Ω → ℚ`, e definisci

```lean
def expect {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X : Ω → ℚ) : ℚ := ∑ ω, p ω * X ω
```

1. Dimostra `expect p (X + Y) = expect p X + expect p Y`. (Usa `Finset.sum_add_distrib` e `mul_add`.)
2. Dimostra `expect p (fun ω => c * X ω) = c * expect p X`. (Usa `Finset.mul_sum`.)
3. Per `A : Finset Ω`, dimostra che il valore atteso dell'indicatrice `fun ω => if ω ∈ A then 1 else 0` è `∑ ω ∈ A, p ω`.
4. Quale delle tre dimostrazioni usa le condizioni $p \ge 0$ e $\sum p = 1$?
:::

::: lean exr:dp-lean-linearity
:::

::: exercise exr:dp-coupon-tail {level=3}
Nel problema del collezionista con $n$ tipi, sia $t = \lceil n \ln n + c n \rceil$ per un numero $c > 0$.

1. Dimostra che la probabilità che il tipo $i$ manchi ancora dopo $t$ scatole è $(1 - 1/n)^t \le e^{-t/n}$.
2. Usa la stima dell'unione per dimostrare che la probabilità che qualche tipo manchi ancora dopo $t$ scatole è al più $e^{-c}$.
3. Per $n = 100$, quante scatole rendono la probabilità che manchi un tipo al più $0.01$? Confronta con $\mathbb{E}[T] = 100 H_{100} \approx 519$.
:::

::: exercise exr:dp-cut-greedy {level=3}
1. Parti da un insieme $S$ di vertici di un grafo $G$. Finché qualche vertice ha più vicini dal proprio lato che dall'altro lato, spostalo dall'altra parte. Dimostra che questo processo termina, e che finisce con un taglio che contiene almeno la metà degli archi.
2. Deduci che ogni grafo ha un sottografo bipartito con almeno la metà dei suoi archi.
3. Dimostra che $K_{2k}$ ha un taglio con $k^2$ archi, e che $k^2 / \binom{2k}{2} \to 1/2$. Quindi la costante $1/2$ nella @prop:large-cut non può essere migliorata.
:::

::: exercise exr:dp-independent-order {level=3}
Sia $G$ un grafo su $n$ vertici con gradi $d(v)$. Ordina i vertici uniformemente a caso, e sia $I$ l'insieme dei vertici che vengono prima di tutti i loro vicini.

1. Dimostra che $I$ è un insieme indipendente.
2. Dimostra che $\mathbb{P}(v \in I) = 1/(d(v) + 1)$, e deduci che $G$ ha un insieme indipendente con almeno $\sum_v 1/(d(v) + 1)$ vertici.
3. Deduci che un grafo con $n$ vertici e grado medio $d$ ha un insieme indipendente con almeno $n/(d + 1)$ vertici. (Usa che $\sum_v 1/(d(v) + 1) \ge n^2 / \sum_v (d(v) + 1)$, una disuguaglianza di Cauchy e Schwarz.)
:::

::: exercise exr:dp-quicksort {level=4}
Il quicksort con scelte casuali ordina $n$ numeri distinti $z_1 < z_2 < \dots < z_n$, dati in qualsiasi ordine. Sceglie un perno uniformemente a caso nella sua lista, confronta il perno con ogni altro elemento, e ordina gli elementi minori e maggiori nello stesso modo, con nuovi perni scelti a caso. Sia $C$ il numero di confronti.

1. Spiega perché $z_i$ e $z_j$, con $i < j$, sono confrontati al più una volta, e perché sono confrontati esattamente quando il primo perno scelto in $\{z_i, z_{i+1}, \dots, z_j\}$ è $z_i$ o $z_j$.
2. Deduci che $z_i$ e $z_j$ sono confrontati con probabilità $2/(j - i + 1)$.
3. Dimostra che $\mathbb{E}[C] = 2(n + 1) H_n - 4n$, e verifica per $n = 2$ e $n = 3$.
4. Deduci che $\mathbb{E}[C] = 2n \ln n + O(n)$, con le stime per $H_n$ del Capitolo 16, e confronta con la simulazione `QuickCompares` in `examples/D1/simulate`.
:::

## Parliamone

- Un test accurato al 95 per cento può dare un risultato positivo che indica davvero la malattia solo una volta su sei (@ex:dp-test). Discuti come un medico dovrebbe spiegare un risultato così a un paziente, e di quali altre informazioni il paziente ha bisogno.
- Il metodo probabilistico dimostra che esistono grafi buoni ma non ne mostra nessuno. Discuti se una dimostrazione di esistenza senza una costruzione sia soddisfacente, con la @prop:dp-random-graph come esempio.
- Una simulazione dà un numero con un errore, e una formula dà un numero esatto. Discuti quando ciascuna è più utile, con il problema del compleanno e il problema del collezionista come esempi.
