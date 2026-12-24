---
title: Soluzioni
source: content/S21-counting-and-probability/09-independent-events/solutions.md
source_hash: "336d6998"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:idp-definition
1. «Pari» è $\{2, 4, 6\}$ e «almeno 5» è $\{5, 6\}$. L'intersezione $\{6\}$ ha probabilità $\frac{1}{6} = \frac{1}{2} \cdot \frac{1}{3}$. Sono indipendenti.
2. «Re» e «nero»: $\frac{2}{52} = \frac{1}{26} = \frac{1}{13} \cdot \frac{1}{2}$, indipendenti. «Re» e «figura»: ogni re è una figura, quindi l'intersezione ha probabilità $\frac{4}{52} = \frac{1}{13}$, ma $\frac{1}{13} \cdot \frac{12}{52} = \frac{3}{169}$. Sono dipendenti.
3. $P(A \cap B) = 0.18$, $P(A \cup B) = 0.3 + 0.6 - 0.18 = 0.72$, e $P(A \cap B^{c}) = 0.3 \cdot 0.4 = 0.12$.
4. $P(\text{entrambi}) = \frac{2}{25} = 0.08$, ma $\frac{10}{25} \cdot \frac{10}{25} = 0.16$. Sono dipendenti.
:::

::: answer chk:idp-disjoint
1. Incompatibili: $0.3 + 0.4 = 0.7$. Indipendenti: $0.3 + 0.4 - 0.12 = 0.58$.
2. No. Sono incompatibili, con probabilità $\frac{1}{4}$ ciascuno, quindi $P(\text{cuori} \cap \text{picche}) = 0$, ma il prodotto è $\frac{1}{16}$.
3. No. Se fossero indipendenti, $P(A \cap B) = 0.42 > 0$, quindi possono verificarsi insieme. Inoltre, se fossero incompatibili, $P(A \cup B)$ sarebbe $0.6 + 0.7 = 1.3 > 1$.
:::

::: answer chk:idp-repeat
1. $1 - \left(\frac{1}{2}\right)^6 = \frac{63}{64}$.
2. Tutti pari: $\left(\frac{1}{2}\right)^3 = \frac{1}{8}$. Esattamente un sei: tre cammini, ciascuno con probabilità $\frac{1}{6} \cdot \left(\frac{5}{6}\right)^2$, quindi $3 \cdot \frac{25}{216} = \frac{75}{216} = \frac{25}{72}$.
3. No. L'@ex:idp-pairwise mostra tre eventi che sono indipendenti a due a due ma non mutuamente indipendenti.
:::

::: answer chk:idp-systems
1. $0.95^4 \approx 0.815$.
2. $1 - 0.3 \cdot 0.4 = 0.88$.
3. Serve $0.5^n \le 0.01$. Poiché $0.5^6 = \frac{1}{64} \approx 0.016$ e $0.5^7 = \frac{1}{128} \approx 0.0078$, servono 7 componenti.
:::

## Esercizi

::: solution exr:idp-test-die
(a) «Pari» $\cap$ «primo» $= \{2\}$, con probabilità $\frac{1}{6}$, ma $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$: dipendenti. (b) $\{1, 3, 5\} \cap \{3, 4, 5, 6\} = \{3, 5\}$, con probabilità $\frac{1}{3} = \frac{1}{2} \cdot \frac{2}{3}$: indipendenti. (c) $\{3, 6\} \cap \{1, 2, 3, 4\} = \{3\}$, con probabilità $\frac{1}{6}$, ma $\frac{1}{3} \cdot \frac{2}{3} = \frac{2}{9}$: dipendenti.
:::

::: solution exr:idp-cards
(a) $\frac{1}{52} = \frac{1}{13} \cdot \frac{1}{4}$: indipendenti. (b) Ci sono 3 figure di cuori: $\frac{3}{52} = \frac{12}{52} \cdot \frac{1}{4}$, indipendenti. (c) Ogni carta di picche è nera, quindi $P(\text{picche} \cap \text{nero}) = \frac{1}{4}$, ma $\frac{1}{4} \cdot \frac{1}{2} = \frac{1}{8}$: dipendenti.
:::

::: solution exr:idp-numbers
$P(A \cap B) = 0.2$, $P(A \cup B) = 0.4 + 0.5 - 0.2 = 0.7$, $P(A^{c} \cap B) = 0.6 \cdot 0.5 = 0.3$ per il @thm:idp-complement, e $P(A \mid B) = P(A) = 0.4$ per il @thm:idp-news.
:::

::: solution exr:idp-check-table
I gruppi sono: tutti e due 12, solo strumento 28, solo sport 18, nessuno dei due 42. Poiché $P(\text{entrambi}) = 0.12 = 0.4 \cdot 0.3$, gli eventi sono indipendenti. Inoltre $P(\text{sport} \mid \text{strumento}) = \frac{12}{40} = 0.3$ e $P(\text{sport} \mid \text{nessuno strumento}) = \frac{18}{60} = 0.3$. Tutti e due sono uguali a $P(\text{sport})$, come afferma il @thm:idp-news.
:::

::: solution exr:idp-three-coins
(a) $\left(\frac{1}{2}\right)^3 = \frac{1}{8}$. (b) $1 - \frac{1}{8} = \frac{7}{8}$. (c) Gli esiti TTC, TCT e CTT hanno ciascuno probabilità $\frac{1}{8}$, quindi la risposta è $\frac{3}{8}$.
:::

::: solution exr:idp-exclusive-or
(a) $0.4 + 0.3 = 0.7$. (b) $0.4 + 0.3 - 0.12 = 0.58$. La prima è maggiore. Due eventi indipendenti con probabilità positive si sovrappongono, e la parte comune va contata una volta sola, non due.
:::

::: solution exr:idp-series
$0.98^{20} \approx 0.668$, quindi la fila non funziona circa una volta su tre. Con lampadine migliori, $0.999^{20} \approx 0.980$.
:::

::: solution exr:idp-de-mere
(a) Serve $\left(\frac{5}{6}\right)^n < \frac{1}{2}$. Poiché $\left(\frac{5}{6}\right)^3 \approx 0.579$ e $\left(\frac{5}{6}\right)^4 \approx 0.482$, la risposta è 4. (b) Serve $\left(\frac{35}{36}\right)^n < \frac{1}{2}$. Poiché $\left(\frac{35}{36}\right)^{24} \approx 0.509$ e $\left(\frac{35}{36}\right)^{25} \approx 0.494$, la risposta è 25.
:::

::: solution exr:idp-complement-proof
$P(A^{c} \cap B^{c}) = 1 - P(A \cup B) = 1 - P(A) - P(B) + P(A) P(B) = (1 - P(A))(1 - P(B)) = P(A^{c}) \cdot P(B^{c})$.
:::

::: solution exr:idp-pairwise
Ogni evento ha probabilità $\frac{2}{4} = \frac{1}{2}$. Ogni coppia ha come intersezione $\{1\}$, quindi ogni coppia ha $P = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2}$. Ma $A \cap B \cap C = \{1\}$ ha probabilità $\frac{1}{4}$, non $\frac{1}{8}$. Quindi i tre eventi non sono mutuamente indipendenti.
:::

::: solution exr:idp-trivial
Poiché $A \cap A = A$, la condizione diventa $P(A) = P(A)^2$, cioè $P(A)(1 - P(A)) = 0$. Questo vale esattamente quando $P(A) = 0$ oppure $P(A) = 1$.
:::

::: solution exr:idp-exam
Ogni risposta è sbagliata con probabilità $\frac{3}{4}$. (a) $\left(\frac{3}{4}\right)^{10} \approx 0.056$. (b) $\left(\frac{1}{4}\right)^{10} = \frac{1}{1\,048\,576} \approx 0.000\,000\,95$. (c) $1 - 0.056 = 0.944$, per il @thm:idp-at-least-one.
:::

::: solution exr:idp-parallel
Con $n$ sensori, non ne scatta nessuno con probabilità $0.2^n$. Serve $0.2^n \le 0.001$. Poiché $0.2^4 = 0.0016$ e $0.2^5 = 0.00032$, servono 5 sensori.
:::

::: solution exr:idp-dice-sum
Sia $N_s$ il numero di esiti con somma $s$, e sia $A$ l'evento «rosso 6», con $P(A) = \frac{1}{6}$. Se $s \le 6$, allora $A$ e «somma $s$» non possono verificarsi insieme, e $P(\text{somma } s) > 0$, quindi sono dipendenti per il @thm:idp-disjoint. Se $7 \le s \le 12$, l'intersezione è l'unico esito $(6, s - 6)$, quindi l'indipendenza significa $\frac{1}{36} = \frac{1}{6} \cdot \frac{N_s}{36}$, cioè $N_s = 6$. Solo $s = 7$ ha 6 esiti. Quindi l'unica somma è 7.
:::

::: hint exr:idp-system
Calcola prima la probabilità di ogni blocco: una catena di due componenti, o una coppia di componenti in parallelo.
:::

::: solution exr:idp-system
Sistema 1: ogni catena funziona con probabilità $0.9^2 = 0.81$, quindi il sistema funziona con probabilità $1 - 0.19^2 = 1 - 0.0361 = 0.9639$. Sistema 2: ogni coppia funziona con probabilità $1 - 0.1^2 = 0.99$, quindi il sistema funziona con probabilità $0.99^2 = 0.9801$. Il sistema 2 è più affidabile: ha una riserva per ogni singolo componente.
:::

::: hint exr:idp-first-six
Sia $a$ la risposta. Se nessuno dei due giocatori fa sei nel primo turno, il gioco ricomincia, con Ana che tira per prima.
:::

::: solution exr:idp-first-six
Ana vince al primo lancio con probabilità $\frac{1}{6}$. Nel primo turno nessuno dei due fa sei con probabilità $\frac{5}{6} \cdot \frac{5}{6} = \frac{25}{36}$, e allora il gioco è come all'inizio, per indipendenza. Quindi
$$ a = \frac{1}{6} + \frac{25}{36} a, \quad \text{quindi} \quad \frac{11}{36} a = \frac{6}{36}, \quad a = \frac{6}{11} \approx 0.545. $$
Ana ha un vantaggio perché tira per prima.
:::

::: hint exr:idp-best-of-five
Dividi le vittorie della squadra A in base al numero di partite. L'ultima partita della serie è sempre una vittoria di A.
:::

::: solution exr:idp-best-of-five
Sia $p = 0.6$ e $q = 0.4$. In 3 partite: $p^3 = 0.216$. In 4 partite: A vince due delle prime tre e poi la quarta, in 3 modi, quindi $3 p^3 q = 0.2592$. In 5 partite: A vince due delle prime quattro e poi la quinta. Ci sono 6 modi per scegliere le due vittorie tra quattro partite, quindi $6 p^3 q^2 = 0.20736$. In totale, $0.216 + 0.2592 + 0.20736 = 0.68256$. La serie avvantaggia la squadra migliore più di una singola partita.
:::

::: hint exr:idp-mutual-n
Per (a), prendi un gruppo di eventi che contiene $A_1^{c}$, e indica con $B$ l'intersezione degli altri nel gruppo. Poi usa $P(A_1^{c} \cap B) = P(B) - P(A_1 \cap B)$. Per (b), ripeti (a) un evento alla volta.
:::

::: solution exr:idp-mutual-n
(a) I gruppi senza $A_1^{c}$ soddisfano già la regola del prodotto. Prendi un gruppo $A_1^{c}, A_{i_1}, \ldots, A_{i_k}$ con $k \ge 1$, e sia $B = A_{i_1} \cap \cdots \cap A_{i_k}$. Per l'indipendenza, $P(B) = P(A_{i_1}) \cdots P(A_{i_k})$ e $P(A_1 \cap B) = P(A_1) P(B)$. Quindi
$$ P(A_1^{c} \cap B) = P(B) - P(A_1) P(B) = P(A_1^{c}) \cdot P(A_{i_1}) \cdots P(A_{i_k}). $$
(b) L'ordine degli eventi non conta, quindi (a) ci permette di sostituire un evento qualsiasi con il suo complementare. Li cambiamo uno alla volta. (c) Nessun evento si verifica esattamente quando tutti i complementari si verificano. Per (b) questo ha probabilità $(1 - P(A_1)) \cdots (1 - P(A_n))$. Prendiamo il complementare.
:::
