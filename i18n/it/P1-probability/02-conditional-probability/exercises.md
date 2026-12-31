---
title: Esercizi
source: content/P1-probability/02-conditional-probability/exercises.md
source_hash: "2eedf42c"
translator: agent
reviewed_by: ""
---

::: exercise exr:cp-urn-draws {level=1}
Un'urna contiene 4 palline rosse e 6 palline blu. Estrai due palline, una dopo l'altra, senza reimmissione.

1. Trova la probabilità che la seconda pallina sia rossa, sapendo che la prima è rossa.
2. Trova la probabilità che tutte e due le palline siano rosse.
3. Trova la probabilità che la seconda pallina sia rossa. Usa la formula della probabilità totale rispetto al colore della prima pallina.
4. Trova la probabilità che la prima pallina sia rossa, sapendo che la seconda è rossa. Confronta il risultato con la risposta alla parte 1.
:::

::: exercise exr:cp-cards-given {level=1}
Estrai due carte da un mazzo mescolato di 52 carte, che contiene 4 assi.

1. Trova la probabilità che tutte e due le carte siano assi, sapendo che almeno una lo è.
2. Trova la probabilità che tutte e due le carte siano assi, sapendo che la prima è l'asso di picche.

Spiega a parole perché le due risposte non sono uguali. Confronta con l'@ex:cp-two-children.
:::

::: exercise exr:cp-dice-sum {level=1}
Lancia due dadi equilibrati. Trova la probabilità che almeno un dado mostri un 6, sapendo che la somma è 8. Poi trova la probabilità che la somma sia 8, sapendo che almeno un dado mostra un 6.
:::

::: exercise exr:cp-independent-check {level=1}
Gli eventi $A$ e $B$ soddisfano $\mathbb{P}(A) = 0.3$, $\mathbb{P}(B) = 0.5$ e $\mathbb{P}(A \cup B) = 0.65$. Sono $A$ e $B$ indipendenti? Trova $\mathbb{P}(A \mid B^c)$.
:::

::: exercise exr:cp-disjoint-not-independent {level=1}
1. Siano $A$ e $B$ eventi disgiunti con $\mathbb{P}(A) > 0$ e $\mathbb{P}(B) > 0$. Dimostra che $A$ e $B$ non sono indipendenti.
2. Sia $A$ un evento con $\mathbb{P}(A) = 0$ oppure $\mathbb{P}(A) = 1$. Dimostra che $A$ è indipendente da ogni evento $B$.
:::

::: exercise exr:cp-test-bayes {level=2}
Una malattia rara colpisce 5 persone su 1000. Un test individua la malattia nel 98% delle persone che ne sono affette e dà un falso allarme nel 3% delle persone che non ne sono affette.

1. Trova la probabilità che una persona con un test positivo sia malata. Disegna l'albero della @fig:cp-bayes-tree per questi numeri.
2. La persona fa un secondo test dello stesso tipo, positivo anche questo. Supponi che, nota la condizione di salute della persona, i due risultati siano indipendenti. Trova ora la probabilità che la persona sia malata.
3. Spiega perché la seconda risposta è quella della parte 1 con la prima risposta come nuova probabilità a priori.
:::

::: exercise exr:cp-gambler {level=2}
Un giocatore d'azzardo osserva una moneta equilibrata. Escono quattro teste di fila, e il giocatore dice: «Cinque teste di fila hanno probabilità $1/32$, quindi il prossimo lancio dà croce con probabilità $31/32$.»

1. Nel modello della @sec:cp-coin-model, trova la probabilità che il quinto lancio dia croce, sapendo che i primi quattro lanci danno testa.
2. Trova la probabilità che almeno uno dei primi cinque lanci dia croce.
3. Spiega a quale domanda ha risposto il giocatore, e quale si era posto.
:::

::: exercise exr:cp-alternate {level=2}
Anna e Ben lanciano un dado equilibrato a turno. Anna vince se esce un 6, e Ben vince se esce un 5 o un 6. Il gioco finisce appena uno dei due vince. I lanci sono indipendenti.

1. Anna lancia per prima. Trova la probabilità che Anna vinca. Usa il metodo dell'@ex:cp-taking-turns.
2. Ben lancia per primo. Trova la probabilità che Anna vinca.
3. Dimostra che il gioco termina con probabilità 1.
:::

::: exercise exr:cp-three-cards {level=2}
Un cappello contiene tre carte. Una carta è rossa su tutte e due le facce, una è bianca su tutte e due e una è rossa su una faccia e bianca sull'altra. Prendi una carta a caso e guardane una faccia, scelta a caso. È rossa. Trova la probabilità che anche l'altra faccia sia rossa. Molti rispondono $1/2$. Spiega l'errore.
:::

::: exercise exr:cp-birthdays {level=2}
In una stanza ci sono $n$ persone. I loro compleanni sono indipendenti e ognuno cade in uno dei 365 giorni, con probabilità $1/365$ per ogni giorno.

1. Usa la @prop:cp-multiplication-rule per dimostrare che la probabilità che tutti gli $n$ compleanni siano distinti è
$$\prod_{k=1}^{n-1} \left(1 - \frac{k}{365}\right).$$
2. Trova il più piccolo $n$ per cui due persone compiono gli anni lo stesso giorno con probabilità maggiore di $1/2$.
3. Usa $1 - x \le e^{-x}$ per dimostrare che il prodotto della parte 1 è al più $e^{-n(n-1)/730}$.
:::

::: exercise exr:cp-bayes-lean {level=2 lean=true}
In Mathlib, `ProbabilityTheory.cond μ s` è la misura $\mu$ condizionata all'insieme $s$, e la notazione `μ[t | s]` è la probabilità condizionata di $t$ dato $s$. Dimostra la formula di Bayes nella forma seguente. Il teorema `ProbabilityTheory.cond_eq_inv_mul_cond_mul` contiene il risultato principale; leggi prima il suo enunciato e stabilisci quale insieme è quale.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  sorry
```

Confronta l'enunciato con il @thm:bayes per la partizione $A, A^c$. Quale parte del @thm:bayes non compare nell'enunciato di Lean?
:::

::: lean exr:cp-bayes-lean
:::

::: exercise exr:cp-secretary-sim {level=2 compute=true}
Una direttrice fa un colloquio a $n$ candidati per un posto, in ordine casuale con tutti gli $n!$ ordini equiprobabili. Dopo ogni colloquio deve subito accettare o rifiutare il candidato, e di ogni candidato vede solo la posizione in graduatoria rispetto a quelli già visti. Usa questa regola: rifiuta i primi $r$ candidati, poi accetta il primo candidato che è migliore di tutti i precedenti.

1. Scrivi un programma che simuli la regola per $n = 100$ e un dato $r$, e stimi la probabilità che la direttrice accetti il candidato migliore. Usa almeno $10^5$ ordini casuali.
2. Esegui il programma per $r = 10, 20, \dots, 90$. Quale $r$ dà la stima più alta?
3. Confronta le tue stime con la formula esatta dell'@exr:cp-secretary.
:::

::: exercise exr:cp-blocks {level=3}
Siano $E_1, E_2, \dots$ eventi mutuamente indipendenti. Siano $I_1, I_2, \dots$ insiemi finiti di indici, a due a due disgiunti, e poni $F_k = \bigcap_{i \in I_k} E_i$.

1. Dimostra che gli eventi $F_1, F_2, \dots$ sono mutuamente indipendenti.
2. Usa la parte 1 per completare l'argomento dell'@ex:cp-monkey. Prendi come $E_i$ l'evento «l'$i$-esima lettera è quella che MATH richiede in quella posizione del suo blocco». L'$i$-esima lettera si trova nella posizione $i - 4(k - 1)$ del blocco $k$.
3. Mostra che la parte 1 può non valere quando due degli insiemi $I_k$ si incontrano.
:::

::: exercise exr:cp-runs {level=3}
Lancia una moneta equilibrata all'infinito, come nella @sec:cp-coin-model.

1. Dimostra che con probabilità 1 una serie di 10 teste di fila si verifica infinite volte. Usa l'@exr:cp-blocks e il secondo lemma di Borel e Cantelli.
2. Sia $B_n$ l'evento che i lanci da $2^n + 1$ a $2^n + n$ diano tutti testa. Dimostra che con probabilità 1 solo un numero finito di eventi $B_n$ si verifica.
3. Sia $C_n$ l'evento che i lanci da $n^2 + 1$ a $n^2 + \lfloor \log_2 n \rfloor$ diano tutti testa, per $n \ge 2$. Con probabilità 1, si verificano infiniti eventi $C_n$?
:::

::: exercise exr:cp-triple-product {level=3}
L'indipendenza mutua di $A, B, C$ richiede quattro regole del prodotto. Questo esercizio mostra che la regola per tutti e tre gli eventi non implica le regole per le coppie.

1. Sia $\Omega = \{1, 2, \dots, 8\}$ con la probabilità uniforme. Trova eventi $A, B, C$, ognuno di probabilità $1/2$, tali che $\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$, ma con $A$ e $B$ non indipendenti.
2. Dimostra che $n$ eventi $A_1, \dots, A_n$ sono mutuamente indipendenti se e solo se la regola del prodotto vale per ogni famiglia $B_1, \dots, B_n$ in cui ogni $B_i$ è $A_i$ o $A_i^c$.
:::

::: exercise exr:cp-conditional-independence {level=3}
Un sacchetto contiene due monete. La prima moneta mostra testa con probabilità $p$, la seconda con probabilità $q$. Prendi una moneta a caso e lanciala due volte. Fissata la moneta, i due lanci sono indipendenti. Siano $H_1$ e $H_2$ gli eventi «il primo lancio dà testa» e «il secondo lancio dà testa».

1. Trova $\mathbb{P}(H_1)$, $\mathbb{P}(H_2)$ e $\mathbb{P}(H_1 \cap H_2)$.
2. Dimostra che $\mathbb{P}(H_1 \cap H_2) \ge \mathbb{P}(H_1) \, \mathbb{P}(H_2)$, con uguaglianza solo quando $p = q$.
3. Per $p = 1/2$ e $q = 9/10$, trova $\mathbb{P}(H_2 \mid H_1)$. Spiega a parole perché una testa al primo lancio rende più probabile una testa al secondo lancio.
:::

::: exercise exr:cp-limsup-bounds {level=3}
Per una successione di eventi $A_1, A_2, \dots$, il limite inferiore è l'evento
$$\liminf_{n \to \infty} A_n = \bigcup_{n=1}^{\infty} \bigcap_{k=n}^{\infty} A_k.$$

1. Mostra che $\liminf A_n$ è l'evento «tutti gli $A_n$ tranne un numero finito si verificano» e che il suo complementare è $\limsup A_n^c$.
2. Dimostra che
$$\mathbb{P}\Big(\liminf_{n \to \infty} A_n\Big) \le \liminf_{n \to \infty} \mathbb{P}(A_n) \le \limsup_{n \to \infty} \mathbb{P}(A_n) \le \mathbb{P}\Big(\limsup_{n \to \infty} A_n\Big).$$
3. Dai un esempio in cui tutte e tre le disuguaglianze sono strette.
:::

::: exercise exr:cp-secretary {level=4 source=ferguson1989}
Questo è il problema della segretaria dell'@exr:cp-secretary-sim, risolto in modo esatto. Numera i candidati $1, \dots, n$ nell'ordine dei colloqui e sia $r$ il numero di candidati che la direttrice rifiuta all'inizio.

1. Per $1 \le r < n$, mostra che la regola accetta il candidato migliore esattamente quando il candidato migliore è il candidato $i$ per qualche $i > r$, e il migliore tra i candidati $1, \dots, i - 1$ è tra i primi $r$.
2. Deduci che la regola vince con probabilità
$$P_n(r) = \frac{r}{n} \sum_{i=r+1}^{n} \frac{1}{i - 1}.$$
3. Mostra che il valore ottimo di $r$ per $n = 4$ è $r = 1$, con $P_4(1) = 11/24$.
4. Sia $n \to \infty$ con $r/n \to x$, dove $0 < x < 1$. Mostra che $P_n(r) \to -x \ln x$. Trova il valore di $x$ che massimizza questo limite e mostra che il massimo è $1/e$.
5. Dimostra che nessun'altra regola fa meglio della migliore regola di questa forma. Questa parte è più difficile. Mostra che un candidato in posizione $i$ che è il migliore fino a quel momento è il migliore in assoluto con probabilità $i/n$. Poi confronta questo valore con la probabilità di vincere aspettando.
:::

## Parliamone

- Un medico dice a un paziente: «Il test è accurato al 95%, quindi hai la malattia con probabilità del 95%.» Spiega al paziente, con i conteggi della @fig:cp-natural-frequencies, che cosa ha confuso il medico.
- L'indipendenza è un fatto del mondo o una proprietà di un modello? Discuti due eventi della vita quotidiana che le persone spesso trattano come indipendenti e decidi se lo sono davvero.
- Nella @sec:cp-two-children la risposta dipende da come si viene a conoscenza del fatto. Trova un altro rompicapo in cui il modo in cui si ottiene l'informazione cambia la risposta.
- Il secondo lemma di Borel e Cantelli dice che una scimmia scrive qualsiasi libro, con probabilità 1. Perché questo risultato non dice niente di utile sulle vere scimmie o sui veri libri?
- A un tribunale dicono che una corrispondenza del DNA ha probabilità uno su un milione per una persona innocente. Quale altro dato serve al tribunale e perché?
