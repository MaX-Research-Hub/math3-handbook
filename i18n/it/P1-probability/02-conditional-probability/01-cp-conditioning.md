---
title: Probabilità condizionata
source: content/P1-probability/02-conditional-probability/01-cp-conditioning.md
source_hash: "dbc0139b"
translator: agent
reviewed_by: ""
---

Lancia due dadi equilibrati, uno rosso e uno blu. Lo spazio campionario è l'insieme delle 36 coppie $(r, b)$ con $r, b \in \{1, \dots, 6\}$, e ogni coppia ha probabilità $1/36$. Sia $A$ l'evento «il dado rosso mostra 6». Allora $\mathbb{P}(A) = 6/36 = 1/6$.

Ora un amico guarda i dadi e ti dice un fatto: la somma è almeno 10. Chiama questo evento $B$. Ha sei esiti: $(4, 6)$, $(5, 5)$, $(6, 4)$, $(5, 6)$, $(6, 5)$ e $(6, 6)$. Gli esiti fuori da $B$ non sono più possibili, e i sei esiti in $B$ sono ancora equiprobabili. Tre di questi hanno il 6 rosso. Quindi con la nuova informazione, la probabilità di un 6 rosso è $3/6 = 1/2$, tre volte quella di prima.

La @fig:cp-conditioning-zoom mostra che cosa è successo. Abbiamo scartato gli esiti fuori da $B$, e abbiamo riscalato le probabilità dentro $B$ in modo che la somma torni a essere 1. La probabilità di $A$ nel nuovo spazio è la quota di $B$ che $A$ copre: $\mathbb{P}(A \cap B)/\mathbb{P}(B) = (3/36)/(6/36) = 1/2$.

::: figure fig:cp-conditioning-zoom {fig=p1-conditioning-zoom width=1}
Il condizionamento come zoom. (a) I 36 esiti di due dadi, con l'evento $B$ (somma almeno 10) in grigio e l'evento $A$ (dado rosso 6) incorniciato. (b) Resta solo $B$, e ognuno dei suoi sei esiti ha probabilità $1/6$. I tre esiti di $A \cap B$ hanno probabilità $1/2$.
:::

::: definition def:conditional-probability (Probabilità condizionata)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità e sia $B$ un evento con $\mathbb{P}(B) > 0$. Per ogni evento $A$, la **probabilità condizionata** di $A$ dato $B$ è
$$\mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)}.$$
:::

::: lean def:conditional-probability
:::

Leggi $\mathbb{P}(A \mid B)$ come «la probabilità di $A$ dato $B$». L'evento $B$ è ciò che sappiamo. La definizione non dice che $B$ venga prima di $A$ nel tempo; dice solo che calcoliamo dentro $B$.

::: example ex:cp-cards (Una carta da un mazzo)
Pesca una carta da un mazzo di 52 ben mescolato. Sia $K$ «la carta è un re» e $F$ «la carta è una figura» (un fante, una donna o un re). Ci sono 12 figure e 4 re, e ogni re è una figura. Quindi $\mathbb{P}(K \cap F) = 4/52$, $\mathbb{P}(F) = 12/52$ e
$$\mathbb{P}(K \mid F) = \frac{4/52}{12/52} = \frac{1}{3}.$$
Nell'altro ordine, $\mathbb{P}(F \mid K) = (4/52)/(4/52) = 1$: ogni re è una figura.
:::

La definizione richiede $\mathbb{P}(B) > 0$. Quando $\mathbb{P}(B) = 0$ la frazione è $0/0$, e la definizione non dice niente.

::: example ex:cp-zero-condition (Una condizione di probabilità zero)
Scegli un punto $U$ uniforme in $[0, 1]$, come nel Capitolo 1. L'evento $B = \{U = 1/2\}$ ha probabilità $0$, quindi $\mathbb{P}(U \le 1/4 \mid U = 1/2)$ non è definito dalla @def:conditional-probability. La domanda ha comunque senso: se sappiamo che $U = 1/2$, allora $U \le 1/4$ è falso. Il Capitolo 8 dà un significato a condizioni di questo tipo con le distribuzioni condizionate. In questo capitolo ogni condizione ha probabilità positiva.
:::

Il fatto più importante sulla probabilità condizionata è che è di nuovo una misura di probabilità. Quindi tutto ciò che il Capitolo 1 ha dimostrato per $\mathbb{P}$ vale anche per $\mathbb{P}(\,\cdot \mid B)$.

::: theorem thm:conditional-is-probability (Il condizionamento dà una misura di probabilità)
Sia $B$ un evento con $\mathbb{P}(B) > 0$. La funzione $Q$ su $\mathcal{F}$ data da $Q(A) = \mathbb{P}(A \mid B)$ è una misura di probabilità su $(\Omega, \mathcal{F})$, e $Q(B) = 1$.
:::

::: proof
Verifichiamo gli assiomi del Capitolo 1. Per ogni evento $A$ abbiamo $\mathbb{P}(A \cap B) \ge 0$, quindi $Q(A) \ge 0$. Inoltre, $Q(\Omega) = \mathbb{P}(\Omega \cap B)/\mathbb{P}(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$.

Per l'additività numerabile, siano $A_1, A_2, \dots$ eventi a due a due disgiunti. Allora gli eventi $A_1 \cap B, A_2 \cap B, \dots$ sono anche loro a due a due disgiunti, e la loro unione è $\left(\bigcup_i A_i\right) \cap B$. Per l'additività numerabile di $\mathbb{P}$,
$$Q\Big(\bigcup_{i=1}^{\infty} A_i\Big) = \frac{\mathbb{P}\big(\bigcup_i (A_i \cap B)\big)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} \frac{\mathbb{P}(A_i \cap B)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} Q(A_i).$$
Quindi $Q$ è una misura di probabilità. Infine $Q(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$.
:::

::: lean thm:conditional-is-probability
:::

Quindi le regole del Capitolo 1 valgono dato $B$. Per esempio $\mathbb{P}(A^c \mid B) = 1 - \mathbb{P}(A \mid B)$, e $\mathbb{P}(A_1 \cup A_2 \mid B) \le \mathbb{P}(A_1 \mid B) + \mathbb{P}(A_2 \mid B)$. Possiamo anche condizionare una seconda volta. Se $C$ è un evento con $\mathbb{P}(B \cap C) > 0$, allora condizionare $Q$ a $C$ dà
$$Q(A \mid C) = \frac{Q(A \cap C)}{Q(C)} = \frac{\mathbb{P}(A \cap C \cap B)/\mathbb{P}(B)}{\mathbb{P}(C \cap B)/\mathbb{P}(B)} = \mathbb{P}(A \mid B \cap C).$$
Sapere prima $B$ e poi $C$ è come sapere $B \cap C$ in una volta sola.

::: example ex:cp-urn (Due estrazioni da un'urna)
Un'urna contiene 3 palline rosse e 2 palline blu. Estraiamo due palline, una dopo l'altra, senza rimettere dentro la prima. Qual è la probabilità che la seconda pallina sia rossa, sapendo che la prima è rossa?

Numeriamo le palline da 1 a 5, con le palline 1, 2 e 3 rosse. Un esito è una coppia ordinata di due palline distinte, quindi ci sono $5 \cdot 4 = 20$ esiti, tutti equiprobabili. Sia $R_1$ «la prima pallina è rossa» e $R_2$ «la seconda pallina è rossa». L'evento $R_1$ ha $3 \cdot 4 = 12$ esiti, e $R_1 \cap R_2$ ne ha $3 \cdot 2 = 6$. Quindi
$$\mathbb{P}(R_2 \mid R_1) = \frac{6/20}{12/20} = \frac{1}{2}.$$
È quello che si vede anche direttamente: uscita una pallina rossa, l'urna contiene 2 palline rosse e 2 blu, e metà sono rosse. In pratica spesso conosciamo una probabilità condizionata come questa dalla descrizione dell'esperimento, e la usiamo per calcolare altre probabilità. La sezione seguente fa proprio questo.
:::

::: pitfall
$\mathbb{P}(A \mid B)$ e $\mathbb{P}(B \mid A)$ sono numeri diversi. Nell'@ex:cp-cards, $\mathbb{P}(K \mid F) = 1/3$ e $\mathbb{P}(F \mid K) = 1$. Nel test di screening dell'introduzione, la probabilità di un test positivo data la malattia è $0.95$, e la probabilità della malattia dato un test positivo è circa $0.28$. Confondere le due è l'errore più comune con la probabilità condizionata, e la @sec:cp-puzzles mostra quanto può costare in tribunale.
:::

::: check chk:cp-conditioning
1. Si lanciano due dadi equilibrati. Trova la probabilità che tutti e due mostrino lo stesso numero, sapendo che la somma è 8.
2. Una famiglia ha due figli. Scrivi B per un maschio e G per una femmina (dall'inglese *boy* e *girl*), con il figlio maggiore per primo. Ognuna delle quattro sequenze $\mathrm{BB}, \mathrm{BG}, \mathrm{GB}, \mathrm{GG}$ ha probabilità $1/4$. Trova la probabilità che tutti e due siano femmine, sapendo che il primo figlio è una femmina.
3. Spiega con il @thm:conditional-is-probability perché $\mathbb{P}(A \mid B) \le 1$ per ogni evento $A$.
:::
