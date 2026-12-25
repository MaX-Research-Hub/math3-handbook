---
title: Induzione forte
source: content/F1-proofs/07-induction/03-strong-induction.md
source_hash: "ed7ff0f4"
translator: agent
reviewed_by: ""
---

Un ufficio postale vende francobolli da 4 e 5 centesimi. Quali affrancature puoi comporre esattamente? Prova i primi: 8 è $4 + 4$, 9 è $4 + 5$, 10 è $5 + 5$, 12 è $4 + 4 + 4$, 13 è $4 + 4 + 5$, e così via. Gli importi di 11, 7 e 6 centesimi non sono possibili. Da 12 in poi, ogni importo sembra funzionare.

Prova a dimostrarlo per induzione. Per pagare $k + 1$ centesimi, saper pagare $k$ centesimi non aiuta molto: non puoi aggiungere un centesimo. Aiuta invece saper pagare $k - 3$ centesimi: paga $k - 3$ centesimi e aggiungi un francobollo da 4 centesimi. L'induzione ordinaria ti dà solo $P(k)$. Questa sezione mostra che puoi supporre $P$ per tutti i numeri precedenti in una volta sola.

## Il principio

::: theorem thm:strong-induction (Induzione forte)
Sia $P(n)$ un enunciato su un numero naturale $n$. Supponiamo che:

1. $P(0)$ sia vero, e
2. per ogni $k \in \mathbb{N}$, se $P(0), P(1), \dots, P(k)$ sono tutti veri, allora $P(k + 1)$ è vero.

Allora $P(n)$ è vero per ogni $n \in \mathbb{N}$.
:::

::: lean thm:strong-induction
:::

L'ipotesi nella seconda condizione, «$P(j)$ per ogni $j \leq k$», è l'ipotesi induttiva di un'**induzione forte**. È più lunga dell'ipotesi «$P(k)$» dell'induzione ordinaria, quindi ti dà più informazioni su cui lavorare. La @fig:strong-induction-ladder mostra la differenza: nell'induzione ordinaria ogni passo poggia sul passo immediatamente precedente, mentre nell'induzione forte un passo può poggiare su qualsiasi passo precedente.

::: figure fig:strong-induction-ladder {fig=f1-strong-induction-ladder width=1.0}
(a) Induzione ordinaria: $P(k)$ dà $P(k + 1)$. (b) Induzione forte: tutti gli enunciati $P(0), \dots, P(k)$ insieme danno $P(k + 1)$; qui $k = 5$.
:::

Il nome «forte» può trarre in inganno. L'induzione forte non dimostra più dell'induzione ordinaria. La dimostriamo dall'induzione ordinaria, con un trucco che racchiude l'ipotesi lunga in un unico enunciato.

::: proof
Sia $Q(n)$ l'enunciato «$P(j)$ è vero per ogni $j \in \mathbb{N}$ con $j \leq n$». Dimostriamo $Q(n)$ per ogni $n$ per induzione ordinaria (@thm:induction).

Caso base. $Q(0)$ afferma che $P(0)$ è vero, che è la prima ipotesi.

Passo induttivo. Sia $k \in \mathbb{N}$ e supponiamo $Q(k)$, cioè che $P(0), \dots, P(k)$ sono tutti veri. Per la seconda ipotesi, $P(k + 1)$ è vero. Quindi $P(0), \dots, P(k + 1)$ sono tutti veri, cioè $Q(k + 1)$.

Per induzione, $Q(n)$ è vero per ogni $n$. Poiché $Q(n)$ include $P(n)$, l'enunciato $P(n)$ è vero per ogni $n$.
:::

Come per l'induzione ordinaria, l'inizio può essere qualsiasi numero naturale $m$ al posto di 0. Allora l'ipotesi induttiva è «$P(j)$ per ogni $j$ con $m \leq j \leq k$». La dimostrazione è la stessa, con il @cor:ind-start-at-m al posto del @thm:induction.

## Prodotti di primi

Un numero naturale $p \geq 2$ è primo se i suoi unici divisori in $\mathbb{N}$ sono 1 e $p$. Il Capitolo 9 studia i numeri primi. Qui dimostriamo la prima metà del fatto fondamentale che li riguarda.

::: proposition prop:ind-prime-product (Prodotti di primi)
Ogni numero naturale $n \geq 2$ è un prodotto di uno o più primi.
:::

Alcuni esempi: $12 = 2 \cdot 2 \cdot 3$, $35 = 5 \cdot 7$, e $13 = 13$ è un prodotto di un solo primo.

::: proof
Usiamo l'induzione forte da $n = 2$. Sia $P(n)$ l'enunciato che $n$ è un prodotto di primi.

Caso base. $P(2)$ vale perché 2 è primo.

Passo induttivo. Sia $k \geq 2$ e supponiamo $P(j)$ per ogni $j$ con $2 \leq j \leq k$. Consideriamo $n = k + 1$. Se $n$ è primo, è un prodotto di un solo primo. Se $n$ non è primo, allora $n = ab$ con $a$ e $b$ numeri naturali diversi da 1 e da $n$, quindi $2 \leq a < n$ e $2 \leq b < n$. Sia $a$ sia $b$ sono minori o uguali a $k$, quindi per l'ipotesi induttiva ciascuno è un prodotto di primi. Allora anche $n = ab$ è un prodotto di primi.
:::

L'induzione ordinaria non può dare questa dimostrazione. Sapere che $k$ è un prodotto di primi non dice nulla su $k + 1$: i fattori di $k + 1$ sono numeri più piccoli, ma non sappiamo quali. L'induzione forte ci permette di usare i numeri più piccoli che compaiono, quali che siano.

## Francobolli e più casi base

Torniamo ai francobolli.

::: example ex:ind-stamps (Francobolli da 4 e 5 centesimi)
Dimostriamo: per ogni $n \geq 12$, esistono $a, b \in \mathbb{N}$ tali che $n = 4a + 5b$.

Casi base. $12 = 4 \cdot 3$, $13 = 4 \cdot 2 + 5$, $14 = 4 + 5 \cdot 2$ e $15 = 5 \cdot 3$.

Passo induttivo. Sia $k \geq 15$  e supponiamo l'enunciato per ogni $j$ con $12 \leq j \leq k$. Allora $k + 1 - 4 = k - 3$ è compreso tra 12 e $k$, quindi $k - 3 = 4a + 5b$ per certi $a, b \in \mathbb{N}$. Allora $k + 1 = 4(a + 1) + 5b$.

Per induzione forte, l'enunciato vale per ogni $n \geq 12$.
:::

Perché quattro casi base? Il passo induttivo torna indietro di 4 posti, fino a $k - 3$. Per $k + 1 = 13$ avrebbe bisogno di $k - 3 = 9$, che è inferiore a 12, fuori dal campo dell'enunciato. Quindi il passo funziona solo per $k + 1 \geq 16$, e i casi 12, 13, 14 e 15 hanno bisogno di una dimostrazione a parte. In un'induzione forte, il numero di casi base è determinato da quanto lontano il passo torna indietro.

::: pitfall pit:ind-few-base-cases
Ecco una falsa dimostrazione che ogni $n \geq 1$ è una somma di 2. «Per prima cosa, $2 = 2$. Per $k + 1 \geq 3$, scrivi $k + 1 = (k - 1) + 2$, dove $k - 1$ è una somma di 2 per l'ipotesi induttiva.» Il passo torna indietro di 2 posti, quindi richiede due casi base, $n = 1$ e $n = 2$. Il caso $n = 1$ è falso, e con esso ogni numero dispari. Prima di scrivere il passo induttivo, trova il più piccolo $j$ che utilizza e verifica che $j$ rientri nel campo dell'enunciato per ogni $k$ per cui usi il passo. Dimostra come casi base ogni caso che il passo non può raggiungere.
:::

## Rappresentazione binaria

L'esempio seguente mostra che ogni numero naturale ha una scrittura binaria. Il Capitolo 8 tratta le basi in generale.

::: example ex:ind-powers-of-two (Somme di potenze distinte di due)
Dimostriamo che ogni $n \geq 1$ è una somma di potenze distinte di 2. Per esempio, $13 = 8 + 4 + 1$ e $22 = 16 + 4 + 2$.

Usiamo l'induzione forte da $n = 1$. Caso base: $1 = 2^0$.

Passo induttivo. Sia $k \geq 1$, supponiamo l'enunciato per $1, \dots, k$, e sia $n = k + 1$. Se $n$ è pari, allora $n = 2m$ con $1 \leq m \leq k$, e $m$ è una somma di potenze distinte di 2. Raddoppiando ogni potenza si ottengono potenze distinte di 2 la cui somma è $n$. Se $n$ è dispari, allora $n \geq 3$, quindi $n - 1 = 2m$ con $1 \leq m \leq k$, e $m$ è una somma di potenze distinte $2^{e_1}, \dots, 2^{e_r}$, e
$$ n = 2^{e_1 + 1} + \dots + 2^{e_r + 1} + 2^0 . $$
Le potenze $2^{e_i + 1}$ sono almeno 2, quindi $2^0$ è diversa da loro.
:::

La dimostrazione è una ricetta: dimezza il numero, scrivi la metà, e raddoppia di nuovo. È il metodo che un computer usa per scrivere un numero in base 2, un bit alla volta.

::: check chk:ind-strong
1. Quale passo della dimostrazione del @thm:strong-induction usa la seconda ipotesi?
2. Con francobolli da 3 e 5 centesimi, a partire da quale importo si può pagare qualunque importo? Quanti casi base richiede la dimostrazione?
3. Trova l'errore in questa dimostrazione che $2^n = 1$ per ogni $n$: «$2^0 = 1$. Supponi $2^j = 1$ per $j \leq k$. Allora $2^{k+1} = 2^k \cdot 2^k / 2^{k-1} = 1 \cdot 1 / 1 = 1$.»
:::
