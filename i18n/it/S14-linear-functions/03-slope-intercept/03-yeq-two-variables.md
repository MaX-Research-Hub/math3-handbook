---
title: Equazioni come 2x + 3y = 6
source: content/S14-linear-functions/03-slope-intercept/03-yeq-two-variables.md
source_hash: "e8c3a3a8"
translator: agent
reviewed_by: ""
---

Un negozio vende penne a 2 ciascuna e quaderni a 3 ciascuno. Mai spende esattamente 12. Quante penne e quanti quaderni può comprare? Sia $x$ il numero di penne e $y$ il numero di quaderni. Allora
$$2x + 3y = 12.$$
Questa equazione ha due incognite. Ha più di una soluzione: 6 penne e nessun quaderno, 3 penne e 2 quaderni, oppure nessuna penna e 4 quaderni. Sul piano queste soluzioni sono i punti $(6, 0)$, $(3, 2)$ e $(0, 4)$. Si trovano tutti su una retta. In questa sezione vediamo perché.

## Equazioni lineari in due variabili

::: definition def:yeq-two-var (Equazione lineare in due variabili) {lean="none: the school name for an equation p x + q y = r in the unknowns x and y, with the numbers p and q not both 0"}
Siano $p$, $q$ e $r$ dei numeri, con $p$ e $q$ non entrambi nulli. L'equazione $px + qy = r$ nelle incognite $x$ e $y$ è un'**equazione lineare in due variabili**. Una [[solution|soluzione]] è una coppia di numeri $(x, y)$ che la rende vera.
:::

Usiamo qui le lettere $p$, $q$ e $r$, così non si confondono con la pendenza $m$ e con l'intercetta $b$. Altri libri scrivono $ax + by = c$.

Alcuni esempi: $2x + 3y = 12$ con $p = 2$, $q = 3$, $r = 12$; $x - y = 0$ con $p = 1$, $q = -1$, $r = 0$; $y = 5$, cioè $0x + 1y = 5$; e $x = -2$, cioè $1x + 0y = -2$. Anche l'equazione $y = mx + b$ è di questo tipo, perché equivale a $-mx + y = b$.

Le equazioni $xy = 6$ e $x^{2} + y = 3$ non sono lineari. Nella prima, $x$ moltiplica $y$. Nella seconda, $x$ è elevato al quadrato. I loro grafici sono curve, non rette.

Una soluzione è una coppia, e una coppia è un punto del piano. Quindi le soluzioni di un'equazione in due variabili formano un insieme di punti: tutti i punti $(x, y)$ che rendono vera l'equazione. Lo chiamiamo grafico dell'equazione, come per una regola.

## Il grafico è una retta

::: theorem thm:yeq-two-var-line (Il grafico di px + qy = r)
Sia $px + qy = r$ un'equazione lineare in due variabili.

1. Se $q \neq 0$, le sue soluzioni sono i punti della retta $y = -\tfrac{p}{q}x + \tfrac{r}{q}$, con pendenza $-\tfrac{p}{q}$ e intercetta $\tfrac{r}{q}$.
2. Se $q = 0$, le sue soluzioni sono i punti della retta verticale $x = \tfrac{r}{p}$.
:::

::: proof
1. Sia $q \neq 0$. Trasformiamo l'equazione con le mosse di S11, come quando si [[change-the-subject|ricava una lettera]] da una formula. Sottrai $px$ da entrambi i membri: $qy = -px + r$. Dividi ogni termine per $q$, che non è 0: $y = -\tfrac{p}{q}x + \tfrac{r}{q}$. Ogni mossa è invertibile, con una moltiplicazione per $q$ e un'addizione di $px$. Quindi una coppia $(x, y)$ rende vera la prima equazione esattamente quando rende vera l'ultima. Le due equazioni hanno le stesse soluzioni. Per il Capitolo 2, le soluzioni dell'ultima equazione sono i punti di una retta con pendenza $-\tfrac{p}{q}$.
2. Sia $q = 0$. Allora $p \neq 0$ e l'equazione è $px = r$. Le sue soluzioni sono le coppie con $x = \tfrac{r}{p}$ e $y$ qualsiasi. Sono i punti della retta verticale per $(\tfrac{r}{p}, 0)$.
:::

Quindi ogni equazione lineare in due variabili ha come grafico una retta. Vale anche il viceversa. Una retta verticale $x = k$ è il grafico di $1x + 0y = k$. Una retta non verticale è il grafico di un'equazione $y = mx + b$, per il @thm:yeq-unique, e questa equivale a $-mx + 1y = b$. Quindi le rette del piano e le equazioni lineari in due variabili corrispondono.

Torniamo al negozio. L'equazione $2x + 3y = 12$ dà $3y = -2x + 12$ e $y = -\tfrac{2}{3}x + 4$. Il suo grafico è la retta con pendenza $-\tfrac{2}{3}$ e intercetta 4. Ogni penna in più significa $\tfrac{2}{3}$ di quaderno in meno. Nella situazione reale hanno senso solo i numeri interi, quindi Mai può scegliere tra le tre soluzioni $(0, 4)$, $(3, 2)$ e $(6, 0)$ sulla retta.

## Disegnare con le due intercette

Per un'equazione $px + qy = r$, le intercette sono facili da trovare. Poni $x = 0$ per trovare quella verticale, e poni $y = 0$ per trovare quella orizzontale.

::: example ex:yeq-intercept-method (Disegnare 2x + 3y = 6)
Disegna la retta $2x + 3y = 6$, come nella @fig:yeq-two-intercepts.

Passo 1. Poni $x = 0$: $3y = 6$, quindi $y = 2$. La retta passa per $(0, 2)$.

Passo 2. Poni $y = 0$: $2x = 6$, quindi $x = 3$. La retta passa per $(3, 0)$.

Passo 3. Disegna la retta per $(0, 2)$ e $(3, 0)$.

Passo 4. Verifica con una terza soluzione. Per $x = 6$: $12 + 3y = 6$, quindi $3y = -6$ e $y = -2$. Il punto $(6, -2)$ sta sulla retta nel disegno.
:::

::: figure fig:yeq-two-intercepts {fig=s14-yeq-two-intercepts width=0.55}
La retta $2x + 3y = 6$ tracciata con le sue due intercette, $(0, 2)$ e $(3, 0)$. Una terza soluzione, $(6, -2)$, appartiene anche lei alla retta. La pendenza è $-\tfrac{2}{3}$.
:::

Questo metodo è veloce quando le intercette sono numeri interi. Non funziona per una retta per l'origine, come $x - y = 0$, perché le due intercette danno lo stesso punto $(0, 0)$. In quel caso serve un secondo punto, come $(1, 1)$.

## Rette orizzontali e rette verticali

I due casi particolari hanno equazioni semplici.

- La retta orizzontale per $(a, k)$ è $y = k$. Ogni suo punto ha seconda coordinata $k$, qualunque sia la prima. La sua pendenza è 0.
- La retta verticale per $(k, a)$ è $x = k$. Ogni suo punto ha prima coordinata $k$. Non ha pendenza e non è il grafico di una funzione, ma è il grafico dell'equazione $x = k$.

Per esempio, l'asse orizzontale è la retta $y = 0$, e l'asse verticale è la retta $x = 0$.

::: example ex:yeq-rewrite (Riscrivere in forma esplicita)
Scrivi $4x - 2y = 10$ in forma esplicita e indica la pendenza e l'intercetta.

Passo 1. Sottrai $4x$ da entrambi i membri: $-2y = -4x + 10$.

Passo 2. Dividi ogni termine per $-2$: $y = 2x - 5$.

Passo 3. La pendenza è 2 e l'intercetta è $-5$.

Passo 4. Verifica con un punto. Per $x = 0$, $y = -5$, e $4 \times 0 - 2 \times (-5) = 10$. Corretto.
:::

::: pitfall pit:yeq-divide-all (Dividi ogni termine)
Leo risolve $3y = -2x + 6$ rispetto a $y$ e scrive $y = -2x + 2$. Ha diviso il 6 per 3, ma non il $-2x$. Quando dividi un membro di un'equazione per 3, devi dividere tutto il membro, quindi ogni termine: $y = -\tfrac{2}{3}x + 2$. Una verifica rivela l'errore: la retta di Leo passa per $(1, 0)$, ma $2 \times 1 + 3 \times 0 = 2$, non 6.
:::

::: check chk:yeq-two-var
1. Quali di queste sono equazioni lineari in due variabili: $3x - y = 7$, $xy = 4$, $y = 9$, $x^{2} - y = 1$?
2. Scrivi $x + 2y = 8$ in forma esplicita. Indica la pendenza ed entrambe le intercette.
3. Disegna la retta $3x - 4y = 12$ con le sue due intercette.
4. Scrivi le equazioni della retta orizzontale e della retta verticale per $(-3, 5)$.
:::
