---
title: Le lacune in ℚ
source: content/F1-proofs/11-n-to-q/05-gaps-in-q.md
source_hash: "a5e025d8"
translator: agent
reviewed_by: ""
---

I numeri razionali formano un campo ordinato e sono densi: fra due qualsiasi ce n'è sempre un terzo. Eppure hanno delle lacune. Il @thm:no-rational-square-two afferma che nessun numero razionale ha quadrato 2. Il Capitolo 6 si è servito di questo fatto per affermare, senza una dimostrazione completa, che un insieme di razionali può essere limitato superiormente e non avere estremo superiore in $\mathbb{Q}$. Questa sezione dà la dimostrazione. Sia
$$ A = \{ q \in \mathbb{Q} : q^2 < 2 \} . $$

::: proposition prop:rationals-gap (I razionali di quadrato minore di 2)
1. L'insieme $A$ non è vuoto ed è limitato superiormente in $\mathbb{Q}$.
2. L'insieme $A$ non ha elemento massimo.
3. L'insieme dei maggioranti di $A$ in $\mathbb{Q}$ non ha elemento minimo.

Quindi $A$ non ha estremo superiore in $\mathbb{Q}$.
:::

::: lean prop:rationals-gap
:::

La dimostrazione usa un'unica applicazione. Per un razionale $b > 0$, sia
$$ N(b) = \frac{b^2 + 2}{2b} = \frac12 \left( b + \frac{2}{b} \right) , $$
la media di $b$ e $\frac{2}{b}$. Se $b$ è troppo grande, nel senso che $b^2 > 2$, allora $\frac{2}{b}$ è troppo piccolo, e la media sta fra i due. Due righe di algebra danno
$$ N(b)^2 - 2 = \left( \frac{b^2 - 2}{2b} \right)^2, \qquad b - N(b) = \frac{b^2 - 2}{2b} . $$ {#eq:nq-newton}
La prima identità dice che $N(b)^2 > 2$ per ogni razionale $b > 0$, poiché $b^2 \neq 2$. La seconda dice che $N(b) < b$ quando $b^2 > 2$.

::: proof
1. $0 \in A$. Il numero 2 è un maggiorante di $A$: se $q \geq 2$, allora $q^2 \geq 4$, quindi $q \notin A$.

2. Sia $q \in A$. Se $q \leq 0$, allora $1 \in A$ e $q < 1$. Sia $q > 0$ e sia $p = \frac{2}{N(q)} = \frac{4q}{q^2 + 2}$. Per l'@eq:nq-newton, $N(q)^2 > 2$, quindi $p^2 = \frac{4}{N(q)^2} < 2$ e $p \in A$. Inoltre
$$ p - q = \frac{4q - q^3 - 2q}{q^2 + 2} = \frac{q(2 - q^2)}{q^2 + 2} > 0 , $$
poiché $q > 0$ e $q^2 < 2$. Quindi $p$ è un elemento di $A$ più grande di $q$.

3. Sia $b$ un maggiorante razionale di $A$. Poiché $1 \in A$, si ha $b \geq 1 > 0$. Per il @thm:no-rational-square-two, $b^2 \neq 2$. Se $b^2 < 2$, allora $b \in A$ e il punto 2 dà un elemento di $A$ più grande di $b$, il che contraddice la scelta di $b$. Quindi $b^2 > 2$. Sia $c = N(b)$. Allora $c > 0$, $c^2 > 2$ e $c < b$ per l'@eq:nq-newton. Il numero $c$ è un maggiorante di $A$: se $q \in A$ e $q > c$, allora $q^2 > c^2 > 2$, poiché $c > 0$, il che contraddice $q \in A$. Quindi $c$ è un maggiorante di $A$ più piccolo di $b$.

Un estremo superiore di $A$ sarebbe l'elemento minimo dell'insieme dei maggioranti (@def:least-upper-bound). Per il punto 3, quest'insieme non ha elemento minimo.
:::

La dimostrazione dà qualcosa in più rispetto all'enunciato: dà due modi di avvicinarsi alla lacuna. Parti da $1 \in A$ e applica $q \mapsto \frac{4q}{q^2 + 2}$ del punto 2, e parti dal maggiorante 2 e applica $N$:
$$ 1 < \frac43 < \frac{24}{17} < \frac{816}{577} \qquad \text{e} \qquad 2 > \frac32 > \frac{17}{12} > \frac{577}{408} . $$
Le due catene si chiudono avvicinandosi dai due lati. I quadrati della catena di sinistra sono minori di 2, e i quadrati della catena di destra sono maggiori di 2. Dopo tre passi le catene distano $\frac{577}{408} - \frac{816}{577} = \frac{1}{235416}$, e nessun numero razionale cade nel punto in cui esse si incontrerebbero. La @fig:rationals-gap disegna i primi punti.

::: figure fig:rationals-gap {fig=f1-rationals-gap width=1.0}
La lacuna in $\sqrt2$. I punti colorati $1$, $\frac43$, $\frac{24}{17}$ sono elementi di $A$, e ciascuno si ottiene dal precedente tramite l'applicazione del punto 2. I punti neri $2$, $\frac32$, $\frac{17}{12}$ sono maggioranti, e ciascuno si ottiene dal precedente tramite $N$. La riga inferiore ingrandisce la parte da 1.39 a 1.43. Il cerchio vuoto indica il punto in cui le due catene si incontrerebbero: nessun numero razionale vi si trova.
:::

L'applicazione $N$ è antica. È il metodo babilonese per le radici quadrate e, nell'analisi, è il metodo di Newton per l'equazione $x^2 - 2 = 0$. Ogni passo raddoppia più o meno il numero di cifre esatte: $\frac{577}{408} = 1.4142156\ldots$ coincide con $\sqrt2 = 1.4142135\ldots$ fino alla quinta cifra decimale.

La lacuna non è una particolarità del 2. La stessa dimostrazione vale per $\{q \in \mathbb{Q} : q^2 < 3\}$ (@exr:nq-gap-three) e in effetti per $\{q \in \mathbb{Q} : q^2 < n\}$ per ogni numero naturale $n$ che non è un quadrato. Un insieme del genere, insieme al suo insieme dei maggioranti, divide $\mathbb{Q}$ in una parte inferiore e una superiore. Quando nessun numero razionale si trova nella separazione, c'è una lacuna. Dedekind ha preso queste separazioni come punto di partenza dei numeri reali, come spiega la sezione successiva.

::: check chk:nq-gap
1. Calcola $N(\frac32)$ e verifica che il suo quadrato sia maggiore di 2.
2. L'insieme $\{q \in \mathbb{Q} : q^2 < 4\}$ ha estremo superiore 2 in $\mathbb{Q}$. Quale passo della dimostrazione della @prop:rationals-gap non funziona per questo insieme?
3. Dimostra che l'insieme $\{q \in \mathbb{Q} : q < 1\}$ ha un estremo superiore in $\mathbb{Q}$, benché non abbia elemento massimo.
:::
