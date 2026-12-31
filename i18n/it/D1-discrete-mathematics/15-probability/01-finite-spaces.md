---
title: Spazi di probabilità finiti
source: content/D1-discrete-mathematics/15-probability/01-finite-spaces.md
source_hash: "69d09954"
translator: agent
reviewed_by: ""
---

Un esperimento casuale ha un insieme di esiti possibili, e una probabilità dice quanto è probabile ciascun esito. In questo capitolo l'insieme degli esiti è finito. Allora una probabilità è un elenco di pesi la cui somma è 1, e ogni domanda su di essa diventa una somma finita.

## Risultati ed eventi

Lancia due dadi, uno rosso e uno blu. Un esito dell'esperimento è una coppia $(r, b)$ con $r, b \in \{1, \dots, 6\}$, quindi ci sono 36 esiti possibili, come mostra la @fig:sample-space-dice. Con dadi equilibrati ogni coppia ha probabilità $1/36$.

::: definition def:finite-probability-space (Spazio di probabilità finito)
Uno **spazio di probabilità finito** è un insieme finito non vuoto $\Omega$ insieme a una funzione $p \colon \Omega \to \mathbb{R}$ tale che $p(\omega) \ge 0$ per ogni $\omega \in \Omega$ e

$$ \sum_{\omega \in \Omega} p(\omega) = 1 . $$

Gli elementi di $\Omega$ sono gli esiti, $\Omega$ è lo spazio campionario e $p(\omega)$ è il peso dell'esito $\omega$.
:::

::: lean def:finite-probability-space
:::

::: definition def:event (Evento)
Un **evento** è un sottoinsieme $A \subseteq \Omega$. La sua probabilità è la somma dei pesi dei suoi esiti:

$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
:::

::: lean def:event
:::

L'evento $A$ si verifica quando l'esito dell'esperimento appartiene ad $A$. Nella @fig:sample-space-dice l'evento «la somma è 7» è l'insieme $\{(1, 6), (2, 5), \dots, (6, 1)\}$ di sei esiti, quindi la sua probabilità è $6/36 = 1/6$. Un singolo esito $\omega$ dà l'evento $\{\omega\}$ con $\mathbb{P}(\{\omega\}) = p(\omega)$.

Il linguaggio degli eventi è il linguaggio degli insiemi. «$A$ oppure $B$» è l'unione $A \cup B$, «$A$ e $B$» è l'intersezione $A \cap B$ e «non $A$» è il complementare $A^c = \Omega \setminus A$. Due eventi sono disgiunti, o incompatibili, quando $A \cap B = \emptyset$, cioè non possono verificarsi insieme.

## Lo spazio uniforme

Quando tutti gli esiti hanno lo stesso peso, il peso è $1/\lvert \Omega \rvert$ e la probabilità di un evento è un rapporto tra due cardinalità:

$$ \mathbb{P}(A) = \frac{\lvert A \rvert}{\lvert \Omega \rvert} . $$ {#eq:dp-uniform}

Questo è lo spazio uniforme su $\Omega$. Qui una probabilità si calcola contando, con gli strumenti dei Capitoli da 1 a 5.

::: example ex:dp-counting (Probabilità contando)
1. Si lancia una moneta equilibrata 10 volte. Gli esiti sono le $2^{10}$ parole di lunghezza 10 su $\{H, T\}$, tutte con lo stesso peso. Si hanno esattamente 5 teste in $\binom{10}{5} = 252$ di esse, per il @thm:count-subsets, quindi la probabilità è $252/1024 \approx 0.246$.
2. Si distribuiscono 5 carte da un mazzo di 52. Gli esiti sono le $\binom{52}{5} = 2\,598\,960$ mani. Un colore, cioè cinque carte dello stesso seme, si può avere in $4 \binom{13}{5} = 5148$ modi, quindi la sua probabilità è circa $0.00198$.
3. Gli 8 membri di un club si siedono a caso in fila. La probabilità che due persone date si siedano una accanto all'altra è $2 \cdot 7! / 8! = 1/4$: incolla le due persone in un blocco: ci sono $7!$ ordini dei 7 blocchi, e la coppia ha 2 ordini interni.
:::

::: pitfall pit:dp-not-uniform (Risultati non equiprobabili)
La somma di due dadi assume gli 11 valori $2, \dots, 12$, ma questi valori non sono equiprobabili: la somma 2 deriva da un solo esito e la somma 7 da sei. Prima di dividere un conteggio per un altro, controlla di contare gli esiti di uno spazio uniforme. Qui lo spazio uniforme è formato dalle 36 coppie della @fig:sample-space-dice, non dagli 11 valori della somma.
:::

## Le regole della probabilità

Tutte le regole della probabilità in uno spazio finito derivano dal fatto che una somma su un'unione di due insiemi disgiunti si spezza in due somme.

::: proposition prop:dp-rules (Le regole per gli eventi)
Siano $A$ e $B$ eventi in uno spazio di probabilità finito.

1. $\mathbb{P}(\emptyset) = 0$, $\mathbb{P}(\Omega) = 1$ e $0 \le \mathbb{P}(A) \le 1$.
2. Se $A$ e $B$ sono disgiunti, allora $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$.
3. $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
4. Se $A \subseteq B$, allora $\mathbb{P}(A) \le \mathbb{P}(B)$.
5. $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
6. La stima dell'unione: $\mathbb{P}(A_1 \cup \dots \cup A_k) \le \mathbb{P}(A_1) + \dots + \mathbb{P}(A_k)$ per eventi qualsiasi $A_1, \dots, A_k$.
:::

::: proof
Parte 1: la somma vuota è 0, la somma su $\Omega$ è 1 per la @def:finite-probability-space, e una somma di pesi non negativi su $A \subseteq \Omega$ è compresa tra 0 e la somma su $\Omega$. Parte 2: quando $A \cap B = \emptyset$, ogni esito di $A \cup B$ appartiene esattamente a uno tra $A$ e $B$, quindi la somma su $A \cup B$ si spezza nella somma su $A$ e nella somma su $B$. La parte 3 è la parte 2 applicata ad $A$ e $A^c$, la cui unione è $\Omega$. Parte 4: $B$ è l'unione disgiunta di $A$ e $B \setminus A$, e $\mathbb{P}(B \setminus A) \ge 0$.

Parte 5: $A \cup B$ è l'unione disgiunta di $A$ e $B \setminus A$, e $B$ è l'unione disgiunta di $A \cap B$ e $B \setminus A$. Per la parte 2, $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$ e $\mathbb{P}(B) = \mathbb{P}(A \cap B) + \mathbb{P}(B \setminus A)$. Sottrai la seconda equazione dalla prima. La parte 6 segue dalla parte 5 per induzione su $k$, poiché $\mathbb{P}(A \cap B) \ge 0$.
:::

::: lean prop:dp-rules
:::

La parte 5 è la forma probabilistica della @prop:ie-two-sets, e la formula completa di inclusione-esclusione del @thm:inclusion-exclusion vale per le probabilità con la stessa dimostrazione. La stima dell'unione sembra debole, ma la Sezione 7 mostra che può dimostrare l'esistenza di un oggetto.

::: example ex:dp-complement (Il complementare)
Qual è la probabilità di ottenere almeno un 6 in quattro lanci di un dado? Il complementare, nessun 6, si ha in $5^4$ dei $6^4$ esiti equiprobabili. Quindi la risposta è $1 - (5/6)^4 \approx 0.518$. Contare gli esiti con almeno un 6 richiederebbe il principio di inclusione-esclusione; il complementare la evita.
:::

::: check chk:dp-spaces
1. Si lanciano due dadi. Trova la probabilità che i due numeri siano diversi e la probabilità che la somma sia al più 4.
2. Uno spazio ha $\Omega = \{a, b, c\}$ con $p(a) = 1/2$ e $p(b) = 1/3$. Quanto vale $p(c)$ e quanto vale $\mathbb{P}(\{a, c\})$?
3. Gli eventi $A$ e $B$ hanno $\mathbb{P}(A) = 0.6$ e $\mathbb{P}(B) = 0.7$. Dimostra che $\mathbb{P}(A \cap B) \ge 0.3$.
:::
