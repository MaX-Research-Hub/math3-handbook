---
title: Soluzioni
source: content/P1-probability/02-conditional-probability/solutions.md
source_hash: "a4b571d2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cp-conditioning
1. La somma 8 ha cinque esiti: $(2,6), (3,5), (4,4), (5,3), (6,2)$. Solo $(4,4)$ mostra lo stesso numero due volte, quindi la risposta è $1/5$.
2. La condizione è $\{\mathrm{GB}, \mathrm{GG}\}$, di probabilità $1/2$, e l'evento «tutti e due sono femmine» al suo interno è $\{\mathrm{GG}\}$. La risposta è $(1/4)/(1/2) = 1/2$.
3. Per il @thm:conditional-is-probability, $\mathbb{P}(\cdot \mid B)$ è una misura di probabilità, e ogni misura di probabilità assegna a ogni evento un valore al più $\mathbb{P}(\Omega) = 1$. Una dimostrazione diretta: $A \cap B \subseteq B$, quindi $\mathbb{P}(A \cap B) \le \mathbb{P}(B)$.
:::

::: answer chk:cp-total-bayes
1. Con $U_1$ e $U_2$ le due urne e $R$ «la pallina è rossa», $\mathbb{P}(R) = \frac{2}{5} \cdot \frac{1}{2} + \frac{4}{5} \cdot \frac{1}{2} = \frac{3}{5}$.
2. $\mathbb{P}(U_2 \mid R) = \frac{(4/5)(1/2)}{3/5} = \frac{2}{3}$.
3. $\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.5}{0.95 \cdot 0.5 + 0.05 \cdot 0.5} = 0.95$. Lo stesso test ora dà una risposta molto più affidabile, perché la probabilità a priori è $0.5$ e non $0.02$. Il risultato di un test può solo aggiornare una probabilità a priori; non la sostituisce.
:::

::: answer chk:cp-independence
1. $\mathbb{P}(A \cap B) = 0.4 + 0.5 - 0.7 = 0.2 = 0.4 \cdot 0.5$, quindi sono indipendenti.
2. $A$ è indipendente da se stesso quando $\mathbb{P}(A \cap A) = \mathbb{P}(A)^2$, cioè $\mathbb{P}(A) = \mathbb{P}(A)^2$. Le soluzioni di $x = x^2$ sono $0$ e $1$.
3. No. $B \cap C = \{\mathrm{HH}\}$ ha probabilità $1/4$, e anche $A \cap (B \cap C) = \{\mathrm{HH}\}$ ha probabilità $1/4$, ma $\mathbb{P}(A) \, \mathbb{P}(B \cap C) = 1/8$. L'indipendenza mutua renderebbe $A$ indipendente da $B \cap C$.
:::

::: answer chk:cp-trials
1. I primi tre lanci danno croce e il quarto dà testa: $(1/2)^4 = 1/16$.
2. Servono più di 6 lanci esattamente quando i primi 6 non mostrano nessun 6: $(5/6)^6 \approx 0.335$.
3. Ponendo $p = 1/6$ in $1/(2 - p)$: il primo giocatore vince con probabilità $6/11 \approx 0.545$.
:::

::: answer chk:cp-borel-cantelli
1. No. La serie $\sum n^{-3/2}$ converge (la serie armonica generalizzata di N1, @prop:p-series), quindi per il primo lemma solo un numero finito di eventi si verifica, con probabilità 1. L'indipendenza non è necessaria in questo caso.
2. Sì, se gli eventi sono indipendenti: $\sum 1/\sqrt{n} = \infty$ per la @prop:p-series, quindi si applica il secondo lemma. Senza indipendenza la risposta può essere no. Considera $U$ uniforme su $[0, 1]$ e $A_n = \{U < 1/\sqrt{n}\}$. Allora $\mathbb{P}(A_n) = 1/\sqrt{n}$, ma un punto $U > 0$ appartiene ad $A_n$ solo per $n < 1/U^2$, quindi solo un numero finito di $A_n$ si verifica.
3. $\bigcup_{m=1}^{\infty} \bigcap_{n=m}^{\infty} A_n$: da un certo indice $m$ in poi, ogni $A_n$ si verifica.
:::

::: answer chk:cp-puzzles
1. $2/3$. Il caso è lo stesso dell'@ex:cp-monty-hall con altri nomi per le porte: la porta che scegli nasconde l'automobile con probabilità $1/3$, e il conduttore non cambia mai questo fatto.
2. $1/3$. Questa è la prima storia dell'@ex:cp-two-children con le femmine al posto dei maschi.
3. Ora $N = 100000$ e $Nq = 1$, quindi $\mathbb{P}(\text{colpevole} \mid \text{coincide}) = 1/(1 + 1) = 1/2$.
:::

## Esercizi

::: solution exr:cp-urn-draws
Siano $R_1$ e $R_2$ gli eventi «la prima pallina è rossa» e «la seconda pallina è rossa».

1. Dopo una pallina rossa, l'urna contiene 3 palline rosse e 6 blu, quindi $\mathbb{P}(R_2 \mid R_1) = 3/9 = 1/3$.
2. Per la regola del prodotto, $\mathbb{P}(R_1 \cap R_2) = \frac{4}{10} \cdot \frac{3}{9} = \frac{2}{15}$.
3. $\mathbb{P}(R_2) = \mathbb{P}(R_2 \mid R_1) \, \mathbb{P}(R_1) + \mathbb{P}(R_2 \mid R_1^c) \, \mathbb{P}(R_1^c) = \frac{3}{9} \cdot \frac{4}{10} + \frac{4}{9} \cdot \frac{6}{10} = \frac{36}{90} = \frac{2}{5}$. È uguale a $\mathbb{P}(R_1)$: prima di guardare, la seconda pallina ha la stessa probabilità di essere rossa della prima.
4. $\mathbb{P}(R_1 \mid R_2) = \frac{2/15}{2/5} = \frac{1}{3}$, lo stesso della parte 1. Le due estrazioni hanno ruoli simmetrici.
:::

::: solution exr:cp-cards-given
Ci sono $\binom{52}{2} = 1326$ coppie equiprobabili. Di queste, $\binom{48}{2} = 1128$ non contengono nessun asso e $\binom{4}{2} = 6$ ne contengono due.

1. Almeno un asso: $1326 - 1128 = 198$ coppie. La risposta è $6/198 = 1/33$.
2. Dato che la prima carta è l'asso di picche, la seconda carta è una delle altre 51, ognuna con la stessa probabilità, e 3 di esse sono assi. La risposta è $3/51 = 1/17$.

Le due condizioni sono eventi diversi. «Almeno un asso» vale per molte coppie con un asso e un'altra carta qualsiasi, e queste «diluiscono» le coppie con due assi. «La prima carta è l'asso di picche» fissa una carta e lascia libera l'altra. Questa è la differenza tra le prime due storie dell'@ex:cp-two-children.
:::

::: solution exr:cp-dice-sum
La somma 8 ha i cinque esiti $(2,6), (3,5), (4,4), (5,3), (6,2)$ e due di questi contengono un 6. Quindi la prima risposta è $2/5$. Almeno un 6 ha $36 - 25 = 11$ esiti e due di questi hanno somma 8. Quindi la seconda risposta è $2/11$.
:::

::: solution exr:cp-independent-check
$\mathbb{P}(A \cap B) = 0.3 + 0.5 - 0.65 = 0.15 = 0.3 \cdot 0.5$, quindi $A$ e $B$ sono indipendenti. Per la @prop:cp-independent-complements, $A$ e $B^c$ sono anche loro indipendenti, quindi $\mathbb{P}(A \mid B^c) = \mathbb{P}(A) = 0.3$. Direttamente: $\mathbb{P}(A \cap B^c) = 0.3 - 0.15 = 0.15$ e $\mathbb{P}(B^c) = 0.5$.
:::

::: solution exr:cp-disjoint-not-independent
1. $\mathbb{P}(A \cap B) = \mathbb{P}(\emptyset) = 0$, ma $\mathbb{P}(A) \, \mathbb{P}(B) > 0$. Eventi disgiunti con probabilità positive si escludono a vicenda, quindi sapere che $A$ si è verificato ci dice che $B$ non si è verificato.
2. Se $\mathbb{P}(A) = 0$, allora $A \cap B \subseteq A$ dà $0 \le \mathbb{P}(A \cap B) \le 0$, quindi $\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$. Se $\mathbb{P}(A) = 1$, allora $\mathbb{P}(A^c) = 0$, quindi $A^c$ è indipendente da $B$ per il primo caso, e $A$ è indipendente da $B$ per la @prop:cp-independent-complements.
:::

::: solution exr:cp-test-bayes
Sia $D$ l'evento «la persona ha la malattia» e siano $T_1$, $T_2$ i due risultati positivi.

1. $\mathbb{P}(D \mid T_1) = \frac{0.98 \cdot 0.005}{0.98 \cdot 0.005 + 0.03 \cdot 0.995} = \frac{0.0049}{0.0049 + 0.02985} = \frac{0.0049}{0.03475} \approx 0.141$.
2. Dato $D$, i due risultati sono indipendenti, quindi $\mathbb{P}(T_1 \cap T_2 \mid D) = 0.98^2$, e allo stesso modo $\mathbb{P}(T_1 \cap T_2 \mid D^c) = 0.03^2$. Allora
$$\mathbb{P}(D \mid T_1 \cap T_2) = \frac{0.98^2 \cdot 0.005}{0.98^2 \cdot 0.005 + 0.03^2 \cdot 0.995} = \frac{0.004802}{0.004802 + 0.0008955} \approx 0.843.$$
3. Usa $\mathbb{P}(\cdot \mid T_1)$ come nuova misura di probabilità (@thm:conditional-is-probability). In questa misura $D$ ha probabilità $0.141$, e dato $D$ o $D^c$ il secondo test si comporta come prima. La formula di Bayes con la probabilità a priori $0.0049/0.03475$ dà $\frac{0.98 \cdot 0.0049}{0.98 \cdot 0.0049 + 0.03 \cdot 0.02985}$, lo stesso numero $0.843$.
:::

::: solution exr:cp-gambler
1. Sia $H_n$ l'evento «il lancio $n$ dà testa» e $C = H_1 \cap \dots \cap H_4$. Per la @prop:cp-independent-complements gli eventi $H_1, \dots, H_4, H_5^c$ sono mutuamente indipendenti, quindi $\mathbb{P}(C \cap H_5^c) = \mathbb{P}(C) \, \mathbb{P}(H_5^c)$. Dividi per $\mathbb{P}(C)$: la risposta è $\mathbb{P}(H_5^c) = 1/2$.
2. Il complementare è «cinque teste», di probabilità $1/32$, quindi la risposta è $31/32$.
3. Il giocatore ha calcolato la probabilità di almeno una croce in cinque lanci, vista prima del primo lancio. Ma la domanda era sul quinto lancio dopo quattro teste. Le quattro teste si sono già verificate e non cambiano la moneta.
:::

::: solution exr:cp-alternate
1. Ogni turno è un lancio di Anna e poi uno di Ben. Anna vince al primo turno con probabilità $1/6$, e il gioco passa al turno successivo con probabilità $\frac{5}{6} \cdot \frac{2}{3} = \frac{5}{9}$. I turni sono indipendenti, quindi
$$\mathbb{P}(\text{vince Anna}) = \sum_{j=0}^{\infty} \left(\frac{5}{9}\right)^j \frac{1}{6} = \frac{1/6}{1 - 5/9} = \frac{3}{8}.$$
2. Ben deve sbagliare il primo lancio, con probabilità $2/3$, e allora il gioco diventa quello della parte 1. Quindi Anna vince con probabilità $\frac{2}{3} \cdot \frac{3}{8} = \frac{1}{4}$.
3. Il gioco dura più di $j$ turni con probabilità $(5/9)^j$. L'evento che il gioco non finisca mai è contenuto in ognuno di questi eventi, quindi la sua probabilità è al più $(5/9)^j$ per ogni $j$, e quindi è $0$.
:::

::: solution exr:cp-three-cards
Ci sono sei facce, e ognuna è quella che vedi con probabilità $1/6$. Tre delle sei facce sono rosse: due sulla carta rossa e una sulla carta bicolore. Sapendo che vedi una faccia rossa, ognuna di queste tre ha la stessa probabilità, e per due di queste l'altra faccia è rossa. Quindi la risposta è $2/3$. La risposta $1/2$ nasce dall'argomento «la carta è quella rossa oppure quella bicolore, quindi ognuna ha probabilità $1/2$». Dimentica che la carta rossa mostra il rosso con probabilità 1, mentre la carta bicolore lo mostra solo con probabilità $1/2$. Nella formula di Bayes, $\mathbb{P}(\text{carta rossa} \mid \text{faccia rossa}) = \frac{1 \cdot \frac{1}{3}}{1 \cdot \frac{1}{3} + \frac{1}{2} \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3}$.
:::

::: solution exr:cp-birthdays
1. Sia $A_k$ l'evento «la persona $k$ ha un compleanno diverso da quelli delle persone $1, \dots, k - 1$». Dato $A_1 \cap \dots \cap A_k$, i primi $k$ compleanni sono $k$ giorni diversi, e la persona $k + 1$ li evita con probabilità $1 - k/365$. La regola del prodotto dà il prodotto.
2. Il prodotto è circa $0.524$ per $n = 22$ e circa $0.493$ per $n = 23$. Quindi $n = 23$ è il più piccolo numero per cui un compleanno in comune ha probabilità maggiore di $1/2$.
3. Ogni fattore è al più $e^{-k/365}$, quindi il prodotto è al più $e^{-(1 + 2 + \dots + (n-1))/365} = e^{-n(n-1)/730}$.
:::

::: solution exr:cp-bayes-lean
In Mathlib, `cond_eq_inv_mul_cond_mul hms hmt μ` dimostra `μ[t | s] = (μ s)⁻¹ * μ[s | t] * μ t`. Qui $t$ è $A$ e $s$ è $B$, quindi la dimostrazione della misurabilità di $B$ viene prima:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  exact cond_eq_inv_mul_cond_mul hB hA μ
```

L'enunciato mantiene $\mu(B)$ al denominatore. Il @thm:bayes fa un passo oltre e scrive $\mathbb{P}(B)$ con la formula della probabilità totale, come $\mathbb{P}(B \mid A) \, \mathbb{P}(A) + \mathbb{P}(B \mid A^c) \, \mathbb{P}(A^c)$. L'enunciato in Lean non richiede nemmeno l'ipotesi $\mu(B) > 0$: quando $\mu(B) = 0$, la misura condizionata è la misura nulla, e tutti e due i membri sono $0$.
:::

::: solution exr:cp-secretary-sim
Il programma seguente estrae un ordine casuale con il pacchetto Go `math/rand/v2` e applica la regola. Il rango $n - 1$ rappresenta il candidato migliore. La funzione restituisce la frazione degli ordini in cui la regola accetta il candidato migliore.

```go file=examples/P1/secretary/secretary.go region=simulate
wins := 0
perm := make([]int, n)
for t := 0; t < trials; t++ {
    for i := range perm {
        perm[i] = i // the ranks 0, ..., n-1; n-1 is the best candidate
    }
    rng.Shuffle(n, func(i, j int) { perm[i], perm[j] = perm[j], perm[i] })
    best := -1 // the best rank among the first r candidates
    for i := 0; i < r; i++ {
        best = max(best, perm[i])
    }
    for i := r; i < n; i++ {
        if perm[i] > best { // the first candidate better than each earlier one
            if perm[i] == n-1 {
                wins++
            }
            break
        }
    }
}
return float64(wins) / float64(trials)
```

Con $n = 100$ e $10^6$ ordini per ogni $r$, le stime per $r = 10, 20, \dots, 90$ sono circa $0.23$, $0.33$, $0.36$, $0.37$, $0.35$, $0.31$, $0.25$, $0.18$ e $0.10$. Il migliore tra questi è $r = 40$, vicino a $r = 37$. La formula esatta dell'@exr:cp-secretary dà $P_{100}(37) \approx 0.3710$, il valore massimo su tutti gli $r$, e $P_{100}(40) \approx 0.3695$. Con $10^6$ ordini l'errore di una stima è circa $0.0005$, quindi la simulazione non può distinguere $r = 36$, $37$ e $38$: i loro valori esatti differiscono per meno di $0.0003$.
:::

::: hint exr:cp-blocks
1. Prendi un numero finito di indici $k_1 < \dots < k_m$. L'intersezione $F_{k_1} \cap \dots \cap F_{k_m}$ è l'intersezione degli $E_i$ per $i$ nell'unione degli insiemi $I_{k_j}$. L'unione è disgiunta, quindi la regola del prodotto per gli $E_i$ si spezza in un prodotto per ogni $k_j$, e ognuno di questi è $\mathbb{P}(F_{k_j})$.
2. Gli eventi $\{\text{battuta } i = c\}$ per battute diverse sono mutuamente indipendenti per il modello. Ogni $A_k$ è $F_k$ per il blocco $I_k = \{4k - 3, \dots, 4k\}$.
3. Lancia due monete equilibrate, sia $E_i$ l'evento «la moneta $i$ dà testa», e prendi $I_1 = \{1\}$ e $I_2 = \{1, 2\}$. Allora $F_2 \subseteq F_1$, e $\mathbb{P}(F_1 \cap F_2) = 1/4 \ne 1/8$.
:::

::: hint exr:cp-runs
1. Dividi i lanci in blocchi disgiunti di 10. Gli eventi «il blocco $k$ è fatto di sole teste» sono mutuamente indipendenti per l'@exr:cp-blocks, ognuno con probabilità $2^{-10}$, e la somma delle probabilità è infinita.
2. $\mathbb{P}(B_n) = 2^{-n}$, una serie geometrica convergente. Usa il primo lemma. L'indipendenza non è necessaria.
3. Sì. I blocchi sono disgiunti, perché $n^2 + \log_2 n < (n + 1)^2$. Inoltre $\mathbb{P}(C_n) = 2^{-\lfloor \log_2 n \rfloor} \ge 1/n$, quindi la serie diverge per confronto con la serie armonica.
:::

::: hint exr:cp-triple-product
1. Prova con $A = \{1, 2, 3, 4\}$, $B = \{1, 2, 3, 5\}$ e $C = \{1, 6, 7, 8\}$.
2. Per «se», fissa una sottofamiglia e somma la regola del prodotto sulle scelte $A_i$ o $A_i^c$ per gli indici che non ne fanno parte. Ogni somma di prodotti si fattorizza, e ogni fattore $\mathbb{P}(A_i) + \mathbb{P}(A_i^c)$ è 1. Per «solo se», usa la @prop:cp-independent-complements.
:::

::: hint exr:cp-conditional-independence
1. Per la formula della probabilità totale, $\mathbb{P}(H_1) = \mathbb{P}(H_2) = (p + q)/2$ e $\mathbb{P}(H_1 \cap H_2) = (p^2 + q^2)/2$.
2. $\frac{p^2 + q^2}{2} - \left(\frac{p + q}{2}\right)^2 = \left(\frac{p - q}{2}\right)^2$.
3. $\mathbb{P}(H_2 \mid H_1) = 0.53/0.7 \approx 0.757$, più di $0.7$. Una testa è un indizio a favore della moneta che mostra teste più spesso.
:::

::: hint exr:cp-limsup-bounds
1. $\omega$ appartiene a $\bigcap_{k \ge n} A_k$ quando appartiene a ogni $A_k$ da $n$ in poi. Per il complementare, usa le leggi di De Morgan due volte.
2. $\bigcap_{k \ge n} A_k \subseteq A_n$, e gli insiemi $\bigcap_{k \ge n} A_k$ crescono verso $\liminf A_n$. Usa la continuità dal basso per la prima disuguaglianza, e i complementari per l'ultima.
3. Con $U$ uniforme su $[0, 1]$, poni $A_n = \{U \le 1/2\}$ per $n$ pari e $A_n = \{U \ge 1/4\}$ per $n$ dispari. I quattro numeri sono $1/4$, $1/2$, $3/4$ e $1$.
:::

::: hint exr:cp-secretary
1. La regola accetta il primo candidato dopo la posizione $r$ che batte tutti i precedenti. Se il candidato migliore è in posizione $i > r$, la regola raggiunge la posizione $i$ solo se nessun candidato nelle posizioni da $r + 1$ a $i - 1$ batte tutti quelli precedenti. Questo vale esattamente quando il migliore dei primi $i - 1$ è tra i primi $r$.
2. Il candidato migliore è in posizione $i$ con probabilità $1/n$. Dato questo, il migliore dei primi $i - 1$ si trova in ognuna di quelle $i - 1$ posizioni con la stessa probabilità, quindi è tra i primi $r$ con probabilità $r/(i-1)$.
3. $P_4(1) = \frac{1}{4}(1 + \frac{1}{2} + \frac{1}{3}) = \frac{11}{24}$, $P_4(2) = \frac{10}{24}$, $P_4(3) = \frac{6}{24}$, e la regola con $r = 0$ vince con probabilità $\frac{6}{24}$.
4. La somma $\sum_{i=r+1}^{n} \frac{1}{i-1}$ è una somma di Riemann per $\int_{x}^{1} \frac{dt}{t} = -\ln x$. La derivata di $-x \ln x$ è $-\ln x - 1$, che è zero in $x = 1/e$, e lì il valore è $1/e$.
5. La rassegna di Ferguson [@ferguson1989] dà l'argomento per induzione all'indietro.
:::
