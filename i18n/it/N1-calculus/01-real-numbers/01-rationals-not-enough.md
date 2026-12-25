---
title: Perché i razionali non bastano
source: content/N1-calculus/01-real-numbers/01-rationals-not-enough.md
source_hash: "1f9d7b7b"
translator: agent
reviewed_by: ""
---

I numeri razionali sono le frazioni $p/q$ con $p$ e $q \neq 0$ numeri interi. Formano l'insieme $\mathbb{Q}$. Puoi sommarli, sottrarli, moltiplicarli e dividerli (tranne che per 0), e di due numeri razionali puoi sempre dire qual è il più grande. Tra due razionali $a < b$ ne esiste un terzo, la loro media $(a + b)/2$, quindi tra due numeri razionali diversi ce ne sono infiniti. Per il disegno e per la misura i razionali sembrano bastare: ogni lunghezza che un righello indica è un numero razionale di millimetri.

Ma i razionali hanno un buco dove dovrebbe stare la radice quadrata di 2. F1, Capitolo 3 dimostra che nessun numero razionale ha quadrato 2, e F1, Capitolo 11 esamina l'insieme
$$ A = \{ q \in \mathbb{Q} : q > 0 \text{ e } q^2 < 2 \} . $$ {#eq:reals-set-a}
L'insieme $A$ contiene 1, $1.4$ e $1.41$, perché $1.41^2 = 1.9881$. Ciascuno dei suoi elementi è minore di 2, poiché da $q \ge 2$ segue $q^2 \ge 4$. Quindi $A$ è maggiorato in $\mathbb{Q}$. La domanda è se $A$ ha un estremo superiore in $\mathbb{Q}$: un numero razionale che è un maggiorante di $A$ ed è minore di ogni altro maggiorante. Mostriamo che non c'è.

## Una mappa che migliora un'approssimazione

Prendi un razionale $q > 0$ e forma
$$ p = \frac{2q + 2}{q + 2} . $$ {#eq:reals-improve}
Due righe di algebra danno
$$ p - q = \frac{2 - q^2}{q + 2}, \qquad p^2 - 2 = \frac{2(q^2 - 2)}{(q + 2)^2} . $$ {#eq:reals-improve-facts}
La prima identità dice che $p$ sta a destra di $q$ quando $q^2 < 2$, e a sinistra quando $q^2 > 2$. La seconda dice che $p^2 - 2$ ha lo stesso segno di $q^2 - 2$. Quindi la mappa $q \mapsto p$ sposta un razionale verso il buco, senza mai oltrepassarlo.

::: example ex:reals-improve-numbers (La mappa in azione)
Parti da $q = 1$, che appartiene ad $A$. La mappa dà $4/3$, poi $7/5$, poi $24/17$, poi $41/29$:
$$ 1 < \tfrac{4}{3} < \tfrac{7}{5} < \tfrac{24}{17} < \tfrac{41}{29} \approx 1.41379, \qquad \Bigl(\tfrac{41}{29}\Bigr)^2 - 2 = -\tfrac{1}{841} . $$
Parti da $q = 2$, dove $q^2 > 2$. La mappa dà $3/2$, poi $10/7$, poi $17/12$, poi $58/41$:
$$ 2 > \tfrac{3}{2} > \tfrac{10}{7} > \tfrac{17}{12} > \tfrac{58}{41} \approx 1.41463, \qquad \Bigl(\tfrac{58}{41}\Bigr)^2 - 2 = \tfrac{2}{1681} . $$
Le due catene si avvicinano allo stesso buco dai due lati. Dopo quattro passi distano $58/41 - 41/29 = 1/1189$.
:::

::: proposition prop:reals-rationals-gap (Il buco nei razionali)
L'insieme $A$ dell'@eq:reals-set-a non ha elemento massimo, e l'insieme dei suoi maggioranti in $\mathbb{Q}$ non ha elemento minimo. Quindi $A$ non ha estremo superiore in $\mathbb{Q}$.
:::

::: proof
Sia $q \in A$. Allora $q^2 < 2$, e l'@eq:reals-improve-facts dà un razionale $p$ con $p > q$ e $p^2 < 2$. Quindi $p \in A$ e $q$ non è l'elemento massimo di $A$.

Ora sia $b$ un maggiorante razionale di $A$. Allora $b > 0$, poiché $1 \in A$. Affermiamo che $b^2 > 2$. Il caso $b^2 = 2$ è impossibile, perché nessun numero razionale ha quadrato uguale a 2. Se $b^2 < 2$, allora $b \in A$, e la prima parte fornisce un elemento di $A$ più grande di $b$, il che contraddice la scelta di $b$. Quindi $b^2 > 2$. Sia $p$ l'immagine di $b$ tramite l'@eq:reals-improve. Per l'@eq:reals-improve-facts, $p < b$ e $p^2 > 2$. Ogni $q \in A$ soddisfa $q^2 < 2 < p^2$, e quindi $q < p$, perché $0 < p \le q$ comporterebbe $p^2 \le q^2$. Quindi $p$ è un maggiorante di $A$ più piccolo di $b$, e $b$ non è l'estremo superiore.
:::

::: lean prop:reals-rationals-gap
:::

A parole: gli elementi di $A$ salgono verso $\sqrt{2}$ senza mai raggiungerlo, e i maggioranti scendono verso $\sqrt{2}$ senza mai raggiungerlo. Il punto in cui i due si incontrerebbero manca da $\mathbb{Q}$.

## Che cosa devono fare i numeri reali

Lo stesso vuoto appare ovunque un processo dovrebbe terminare con un numero irrazionale. Le lunghezze $1$, $1.4$, $1.41$, $1.414$ e così via dello sviluppo decimale di $\sqrt{2}$ sono razionali, e lo stesso vale per le aree dei poligoni che Archimede disegnava dentro un cerchio. L'analisi è costruita su processi di questo tipo, e quindi ha bisogno di un sistema numerico in cui ogni processo abbia un punto di arrivo. I numeri reali sono quel sistema. Essi conservano tutte le regole dell'aritmetica e dell'ordine di $\mathbb{Q}$ e aggiungono una regola: ogni insieme non vuoto limitato superiormente ha un estremo superiore. Le due sezioni seguenti enunciano queste regole come assiomi.

::: pitfall pit:reals-decimal-is-not-a-proof
«Il numero $1.41421356\ldots$ ha quadrato 2» non è ancora una dimostrazione che $\sqrt{2}$ esista. I punti indicano infinite cifre, e un decimale infinito è un limite di numeri razionali. Senza l'assioma di completezza non sappiamo che un tale limite esiste, né qual è il suo quadrato. La @sec:real-roots fornisce la dimostrazione.
:::

::: check chk:rationals-not-enough
1. Applica la mappa dell'@eq:reals-improve a $q = 41/29$. Il risultato appartiene ad $A$?
2. $1.415$ è un maggiorante di $A$? Trova un maggiorante razionale più piccolo.
3. L'insieme $\{q \in \mathbb{Q} : q^2 < 4\}$ ha un estremo superiore in $\mathbb{Q}$?
:::
