---
title: Il problema dell'arresto
source: content/F5-computability/06-halting-problem/04-halt-halting.md
source_hash: "6ad7845f"
translator: agent
reviewed_by: ""
---

Il programma universale esegue $P_e$ su $x$ e aspetta. Se l'esecuzione si ferma, lo viene a sapere dopo un numero finito di passi. Se l'esecuzione prosegue all'infinito, l'attesa non dà mai informazioni. Il **problema dell'arresto** chiede di più: un algoritmo che, dati $e$ e $x$, risponda sempre «sì» se $P_e$ si ferma su $x$ e «no» se non si ferma. Questa sezione dimostra che un tale algoritmo non esiste.

::: definition def:halt-halting-set (Insiemi di arresto)
L'**insieme di arresto** è $K = \{ e \in \mathbb{N} : \varphi_e(e) \downarrow \}$, l'insieme dei programmi che si fermano sul proprio numero. L'insieme di arresto per le coppie è
$$ K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}. $$
:::

::: lean def:halt-halting-set
:::

$K_0$ è il problema dell'arresto come enunciato sopra, codificato come insieme di numeri. $K$ è la sua diagonale, dove l'ingresso è il numero del programma stesso. Dagli esempi della @sec:halt-indices, $2 \in K$ e $56 \in K$, mentre $22 \notin K$ e $3566 \notin K$.

::: theorem thm:halt-halting (Insolubilità del problema dell'arresto)
$K$ non è decidibile.
:::

::: proof
Supponiamo che $K$ sia decidibile, così la sua funzione caratteristica $\chi_K$ è calcolabile (@def:rgm-decidable). Sia $D$ il programma che con ingresso $e$ calcola $\chi_K(e)$ e poi
- se $\chi_K(e) = 1$, esegue un ciclo che non si ferma mai;
- se $\chi_K(e) = 0$, si ferma con uscita $0$.

$D$ è un programma, quindi $D = P_d$ per un certo $d$, e $P_d$ si ferma su $e$ esattamente quando $e \notin K$. Prendiamo $e = d$: $P_d$ si ferma su $d$ esattamente quando $d \notin K$, cioè quando $P_d$ non si ferma su $d$. Questa è una contraddizione, quindi $K$ non è decidibile.
:::

::: lean thm:halt-halting
:::

La @fig:halt-diagonal rappresenta $D$ e la sua esecuzione sul proprio numero. La dimostrazione è il ragionamento diagonale del @thm:rgm-uncomputable-exists, applicato alla tabella della @fig:halt-opening. $D$ trasforma la diagonale della tabella nella propria riga, con ogni cella invertita, quindi la sua riga non è nella tabella. La novità è che $D$ sarebbe un programma, se $K$ fosse decidibile. Quindi la contraddizione cade sul decisore, non su $D$.

::: figure fig:halt-diagonal {fig=f5-halt-diagonal width=1.0}
Il programma $D$ della dimostrazione. Esso interroga il supposto decisore per sapere se $P_e$ si ferma su $e$, e fa l'opposto: va in ciclo su «sì» e si ferma su «no». Dato il proprio numero $d$, entrambe le risposte del decisore sono sbagliate.
:::

::: proposition prop:halt-pairs (Il problema dell'arresto per le coppie)
$K_0$ non è decidibile. Quindi nessun programma decide, per ogni $e$ e $x$, se $P_e$ si ferma su $x$.
:::

::: proof
$e \in K$ esattamente quando $\pi(e, e) \in K_0$. Se $\chi_{K_0}$ fosse calcolabile, lo sarebbe anche $\chi_K(e) = \chi_{K_0}(\pi(e, e))$, per il @thm:rgm-pairing-computable e per composizione. Questo contraddice il @thm:halt-halting.
:::

::: lean prop:halt-pairs
:::

Questa è la prima riduzione del volume: una funzione calcolabile trasforma una questione su $K$ in una questione su $K_0$. Il Capitolo 7 sviluppa questa idea in una teoria delle riduzioni.

Per il @thm:turm-equivalence e la tesi di Church-Turing, nessun algoritmo decide se una macchina di Turing si ferma su un nastro dato. Per un $e$ fisso, l'insieme $W_e$ può benissimo essere decidibile, per esempio quando $P_e$ non ha salti all'indietro. Il teorema esclude un metodo valido per tutti gli $e$, benché ogni singola esecuzione o si ferma o non si ferma.

Mathlib dimostra la forma per i codici e l'ingresso fisso $n$: `ComputablePred.halting_problem n` afferma che il predicato «il codice $c$ si ferma su $n$» non è calcolabile.

::: check chk:halt-halting
1. È $0 \in K$? È $22 \in K$? È $\pi(56, 0) \in K_0$?
2. Nella dimostrazione del @thm:halt-halting, che cosa succede se $D$ si ferma in entrambi i casi, con uscita $1 - \chi_K(e)$?
3. Dimostra che $\{ e : P_e \text{ si ferma su } 0 \}$ è decidibile se lo è $K_0$.
:::
