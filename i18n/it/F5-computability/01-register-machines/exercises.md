---
title: Esercizi
source: content/F5-computability/01-register-machines/exercises.md
source_hash: "2b768edc"
translator: agent
reviewed_by: ""
---

::: exercise exr:rgm-add-trace {level=1}
Esegui il programma Add dell'@eq:rgm-add con ingressi $2, 4$. Scrivi tutta la traccia come tabella nel formato della @fig:rgm-opening e verifica il numero di passi rispetto alla @prop:rgm-add.
:::

::: exercise exr:rgm-double {level=1}
Scrivi un programma che calcoli $x \mapsto 2x$. Conta i passi della sua esecuzione su $x$ e dimostra la formula del conteggio per induzione.
:::

::: exercise exr:rgm-empty-program {level=1}
Il programma vuoto, senza istruzioni, è un programma nel senso della @def:rgm-program? Qual è la sua esecuzione con ingresso $x$, e quale funzione parziale di un argomento calcola? Nomina altri due programmi che calcolano la stessa funzione.
:::

::: exercise exr:rgm-monus-max-even {level=2}
Scrivi dei programmi che calcolino le seguenti funzioni e spiega perché ciascuno funziona.

1. Sottrazione troncata $x \mathbin{\dot -} y$.
2. Il massimo $\max(x, y)$.
3. La funzione indicatrice dei numeri pari.
:::

::: exercise exr:rgm-codes {level=2}
1. Calcola il codice della sequenza $(1, 0, 2)$ per potenze di primi, come nella @def:inc-godel-number, e per accoppiamento iterato, come nel @thm:rgm-sequence-coding.
2. Quali sequenze hanno i codici $3$, $5$ e $20$ per accoppiamento iterato?
3. Dimostra che il numero $10$ non è il codice di nessuna sequenza per potenze di primi.
:::

::: exercise exr:rgm-squares {level=2}
Dimostra che l'insieme dei quadrati perfetti $\{ 0, 1, 4, 9, \dots \}$ è decidibile. Descrivi un programma con macro che lo decida e spiega perché le sue esecuzioni terminano.
:::

::: exercise exr:rgm-halts-even {level=2}
Scrivi un programma che termini con ingresso $x$ esattamente quando $x$ è pari. Poi scrivi un programma che termini esattamente quando $x$ è un multiplo di $3$.
:::

::: exercise exr:rgm-bounded {level=2}
Sia $P$ un programma e $x$ un ingresso.

1. Supponiamo che ogni registro resti al massimo $B$ durante l'esecuzione di $P$ su $x$. Dimostra che l'esecuzione o termina o ripete una configurazione, entro al massimo $n(B + 1)^{m + 1}$ passi, dove $n$ è il numero di istruzioni e $R_0, \dots, R_m$ sono i registri usati dall'esecuzione.
2. Deduci che un programma senza alcuna istruzione $\mathrm{inc}$ termina o ripete una configurazione per ogni ingresso.
3. Dai un programma e un ingresso per cui l'esecuzione né termina né ripete una configurazione.
:::

::: exercise exr:rgm-padding {level=2}
Dimostra che ogni funzione calcolabile di un argomento ha infiniti indici: per ogni $e$ esistono infiniti $e'$ tali che $\varphi_{e'} = \varphi_e$.
:::

::: exercise exr:rgm-pairing-proof {level=3}
Dimostra integralmente il @thm:rgm-pairing-computable. Verifica che il programma con macro per $\pi$ nella sua dimostrazione restituisce $\pi(m, n)$ per ogni $m, n$, mediante un invariante per il ciclo alle sue righe da 3 a 5. Poi dimostra per induzione su $z$ che UnpairFst termina su $z$ con $R_0 = \pi_1(z)$ e $R_2 = \pi_2(z)$.
:::

::: exercise exr:rgm-sequence-proof {level=3}
Dimostra integralmente il @thm:rgm-sequence-coding. Nella parte 3, scrivi il programma con macro per $\operatorname{entry}(z, i)$ e dimostra che termina su ogni ingresso con il valore corretto, inclusi gli ingressi con $i = 0$ oppure $i > \operatorname{lh}(z)$.
:::

::: exercise exr:rgm-closure-proof {level=3}
Dimostra il @thm:rgm-decidable-closure con programmi con macro espliciti che chiamano $P_A$ e $P_B$ e usano test con $\mathrm{dec}$ al posto dell'aritmetica. Poi dimostra che se $A \subseteq \mathbb{N}^2$ è decidibile, allora anche l'insieme $\{ x : (x, y) \in A \text{ per un certo } y \le x \}$ lo è.
:::

::: exercise exr:rgm-nth-prime {level=3}
Siano $p_1 = 2$, $p_2 = 3$, $p_3 = 5$, ... i numeri primi, e sia $p(0) = 0$ e $p(n) = p_n$ per $n \ge 1$. Dimostra che $p$ è calcolabile, mediante un programma con macro che chiama un programma per l'indicatrice dei primi. Spiega perché il tuo programma termina per ogni ingresso.
:::

::: exercise exr:rgm-search {level=3}
Sia $f \colon \mathbb{N}^2 \to \mathbb{N}$ una funzione calcolabile totale e sia $g(x)$ il minimo $y$ tale che $f(x, y) = 0$, non definita quando non esiste tale $y$. Dimostra che $g$ è una funzione parziale calcolabile. Dai un $f$ per cui $g$ è la funzione vuota e un $f$ per cui $g(x) = \lfloor \sqrt{x} \rfloor$.
:::

::: exercise exr:rgm-lambek {level=4 source=lambek1961}
L'articolo di Lambek «How to program an infinite abacus» [@lambek1961] presenta una macchina con contatori su un abaco.

1. Leggi l'articolo ed elenca le sue istruzioni. Come si confrontano con $\mathrm{inc}$, $\mathrm{dec}$ e $\mathrm{halt}$?
2. Lambek rappresenta i programmi come diagrammi. Disegna il programma Mult dell'@eq:rgm-mult nella sua notazione.
3. Lambek dimostra che le sue macchine calcolano ogni funzione in una classe definita per composizione, ricorsione e ricerca. Quali passi della sua dimostrazione sono svolti dalla @prop:rgm-macro di questo capitolo?
:::

::: exercise exr:rgm-shepherdson {level=4 source=shepherdson1963}
Shepherdson e Sturgis definiscono la macchina a registri illimitata in «Computability of recursive functions» [@shepherdson1963].

1. Leggi le loro prime sezioni. La loro macchina ha diversi insiemi di istruzioni. Scrivi ogni istruzione dell'insieme più vicino al nostro come macro su $\mathrm{inc}$, $\mathrm{dec}$ e $\mathrm{halt}$, e ogni nostra istruzione come macro sui loro.
2. Essi mostrano che una macchina con pochi tipi di istruzioni è sufficiente. Confronta la loro riduzione dell'insieme di istruzioni con l'espansione della @alg:rgm-expand.
3. Quali dei loro risultati mostrano che la macchina a registri calcola le funzioni ricorsive parziali? Dove il Capitolo 4 di questo volume dimostra lo stesso risultato?
:::

::: exercise exr:rgm-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/regm`, con `go test ./F5/regm` da `examples`, oppure un tuo simulatore.

1. Esegui Add, Mult, Monus, Div e Rem con gli ingressi del testo e verifica ogni numero di passi e ogni valore indicato nel testo.
2. Conta i passi di Mult per $x, y \le 20$ e verifica la formula della @prop:rgm-mult.
3. Decodifica i programmi $P_e$ per $e = 0, \dots, 30$ con `ProgramOf` e trova quelli che calcolano la funzione costante $1$ di un argomento.
:::

::: exercise exr:rgm-lean {level=2 lean=true}
Mathlib codifica le coppie mediante `Nat.pair` e `Nat.unpair`. Dimostra in Lean che `Nat.unpair (Nat.pair 3 5) = (3, 5)`, con il lemma `Nat.unpair_pair`, e che `Nat.pair 3 5 = 28`, con `decide`. Poi dimostra che `Nat.pair` è una biiezione, a partire da `Nat.unpair_pair` e `Nat.pair_unpair`.
:::

::: lean exr:rgm-lean
:::
