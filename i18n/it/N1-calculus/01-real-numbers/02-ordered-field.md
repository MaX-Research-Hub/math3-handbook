---
title: Gli assiomi di un campo ordinato
source: content/N1-calculus/01-real-numbers/02-ordered-field.md
source_hash: "fe4a39f3"
translator: agent
reviewed_by: ""
---

L'algebra della scuola lavora con un breve elenco di regole, come $a + b = b + a$ e «se $a < b$ allora $a + c < b + c$». Scriviamo l'elenco per intero, perché ogni dimostrazione di questo volume si fonda su di esso. L'elenco ha tre gruppi: le regole delle due operazioni, le regole dell'ordine e, nella @sec:completeness-axiom, una regola in più che riguarda i buchi.

::: definition def:reals-ordered-field (Campo ordinato)
Un **campo ordinato** è un insieme $F$ con due elementi $0 \neq 1$, due operazioni $+$ e $\cdot$, e una relazione $<$, tale che valgano le seguenti regole per tutti $x, y, z$ in $F$.

- (A1) $x + y = y + x$ e $(x + y) + z = x + (y + z)$.
- (A2) $x + 0 = x$.
- (A3) Ogni $x$ ha un opposto $-x$ con $x + (-x) = 0$.
- (M1) $xy = yx$ e $(xy)z = x(yz)$.
- (M2) $x \cdot 1 = x$.
- (M3) Ogni $x \neq 0$ ha un inverso $x^{-1}$ con $x x^{-1} = 1$.
- (D) $x(y + z) = xy + xz$.
- (O1) Vale esattamente una tra $x < y$, $x = y$ e $y < x$.
- (O2) Se $x < y$ e $y < z$, allora $x < z$.
- (O3) Se $x < y$, allora $x + z < y + z$.
- (O4) Se $x < y$ e $0 < z$, allora $xz < yz$.
:::

::: lean def:reals-ordered-field
:::

Le regole da A1 a D rendono $F$ un campo: permettono di sommare, sottrarre, moltiplicare e dividere. Le regole da O1 a O4 rendono $F$ un campo ordinato. Scriviamo $x - y$ per $x + (-y)$, $x / y$ per $x y^{-1}$, $x > y$ per $y < x$, e $x \le y$ per «$x < y$ oppure $x = y$». Un numero $x$ è positivo quando $x > 0$ e negativo quando $x < 0$.

I razionali $\mathbb{Q}$ con le operazioni e l'ordine abituali formano un campo ordinato. Lo è anche il campo dei numeri reali, che la prossima sezione introduce. L'insieme $\{0, 1\}$ con $1 + 1 = 0$ è un campo, ma non ammette un ordine che rispetti le regole da O1 a O4, come mostra l'@ex:reals-no-order.

## Le regole che ne seguono

Tutte le regole che a scuola usi per equazioni e disuguaglianze seguono dagli undici assiomi. Ne dimostriamo alcune qui, così che tu veda il metodo, e lasciamo le altre agli esercizi.

::: proposition prop:reals-order-rules (Regole dell'ordine)
In un campo ordinato, per tutti $x, y, z$:

1. $0 \cdot x = 0$ e $(-1)x = -x$.
2. Se $x < y$, allora $-y < -x$. In particolare $x > 0$ se e solo se $-x < 0$.
3. $x^2 \ge 0$, con uguaglianza solo per $x = 0$. In particolare $1 > 0$.
4. Se $x < y$ e $z < 0$, allora $xz > yz$.
5. Se $0 < x < y$, allora $0 < 1/y < 1/x$.
6. Se $x \le y$ e $u \le v$, allora $x + u \le y + v$.
:::

::: proof
1. Per D e A2, $0 \cdot x = (0 + 0) x = 0 \cdot x + 0 \cdot x$. Aggiungi $-(0 \cdot x)$ a entrambi i membri per ottenere $0 = 0 \cdot x$. Poi $x + (-1)x = (1 + (-1))x = 0 \cdot x = 0$, quindi $(-1)x$ è l'opposto di $x$. (L'opposto è unico: se $x + a = 0$ e $x + b = 0$, allora $a = a + (x + b) = (a + x) + b = b$.)
2. Aggiungi $-x - y$ a entrambi i membri di $x < y$ per O3. Si ottiene $-y < -x$.
3. Se $x > 0$, allora O4 con $z = x$ dà $x \cdot x > 0 \cdot x = 0$. Se $x < 0$, allora $-x > 0$ per il punto 2, e $x^2 = (-x)^2 > 0$, perché $(-x)(-x) = (-1)(-1)x^2$ e $(-1)(-1) = -(-1) = 1$. Se $x = 0$, allora $x^2 = 0$. Ora $1 = 1^2$ e $1 \neq 0$, quindi $1 > 0$.
4. Per il punto 2, $-z > 0$. O4 dà $x(-z) < y(-z)$, cioè $-xz < -yz$, e il punto 2 lo trasforma in $yz < xz$.
5. Prima $1/x > 0$: se $1/x < 0$, allora il punto 4 dà $1 = x \cdot (1/x) < 0$, il che contraddice il punto 3. Allo stesso modo $1/y > 0$. Moltiplichiamo $x < y$ per il numero positivo $1/(xy)$ usando O4. Si ottiene $1/y < 1/x$.
6. O3 dà $x + u \le y + u$ e $y + u \le y + v$, e O2 unisce le due.
:::

::: example ex:reals-no-order (Un campo senza ordine)
Sia $F = \{0, 1\}$ con $1 + 1 = 0$. Supponiamo che $F$ abbia un ordine che soddisfi le regole da O1 a O4. Il punto 3 della @prop:reals-order-rules dà $1 > 0$. Allora O3 dà $1 + 1 > 0 + 1 = 1 > 0$, quindi $1 + 1 > 0$ per O2. Ma $1 + 1 = 0$, e O1 non consente $0 > 0$. Quindi un tale ordine non esiste. Lo stesso argomento mostra che in un campo ordinato i numeri $1$, $1 + 1$, $1 + 1 + 1$, e così via, sono tutti diversi e positivi. Quindi un campo ordinato contiene una copia di $\mathbb{N}$, di $\mathbb{Z}$ e di $\mathbb{Q}$.
:::

## Valore assoluto

Sulla retta un numero ha una grandezza e un verso. Il valore assoluto dimentica il verso.

::: definition def:reals-absolute-value (Valore assoluto)
Il **valore assoluto** di $x$ in un campo ordinato è
$$ \lvert x \rvert = \begin{cases} x & \text{se } x \ge 0, \\ -x & \text{se } x < 0 . \end{cases} $$
La distanza tra $x$ e $y$ è $\lvert x - y \rvert$.
:::

Quindi $\lvert 3 \rvert = 3$, $\lvert -3 \rvert = 3$ e $\lvert 0 \rvert = 0$. La distanza tra $-2$ e $3$ è $\lvert -2 - 3 \rvert = 5$, che è il numero di passi unitari da uno all'altro. La @fig:reals-abs-distance disegna due distanze e l'insieme dei punti entro una data distanza da un punto.

::: figure fig:reals-abs-distance {fig=n1-abs-distance width=1}
Il valore assoluto come distanza. (a) $\lvert x - y \rvert$ è la lunghezza del segmento da $x$ a $y$, in un ordine o nell'altro: $\lvert -2 - 3 \rvert = \lvert 3 - (-2) \rvert = 5$. (b) I punti $x$ con $\lvert x - 1 \rvert < 2$ riempiono l'intervallo aperto da $-1$ a $3$, di raggio 2 attorno a 1.
:::

Le regole seguenti si ottengono dalla definizione, controllando i casi $x \ge 0$ e $x < 0$.

::: proposition prop:reals-abs-rules (Regole del valore assoluto)
Per tutti $x, y$ e ogni $a \ge 0$:

1. $\lvert x \rvert \ge 0$, con uguaglianza solo per $x = 0$, e $\lvert -x \rvert = \lvert x \rvert$.
2. $-\lvert x \rvert \le x \le \lvert x \rvert$.
3. $\lvert xy \rvert = \lvert x \rvert \, \lvert y \rvert$.
4. $\lvert x \rvert \le a$ se e solo se $-a \le x \le a$. Lo stesso vale con $<$ in entrambi i casi.
:::

Il punto 4 trasforma un enunciato sulla distanza in due disuguaglianze senza valori assoluti. Con $x - c$ al posto di $x$ diventa
$$ \lvert x - c \rvert < r \quad \Longleftrightarrow \quad c - r < x < c + r . $$ {#eq:reals-abs-interval}
Questa forma ritorna in ogni capitolo del volume: «$x$ dista da $c$ meno di $r$».

::: example ex:reals-abs-solve (Disuguaglianze con valori assoluti)
1. $\lvert 2x - 5 \rvert < 3$ significa $-3 < 2x - 5 < 3$, quindi $2 < 2x < 8$ e $1 < x < 4$.
2. $\lvert x - 1 \rvert < \lvert x + 1 \rvert$ dice che $x$ è più vicino a 1 che a $-1$. Entrambi i membri sono maggiori o uguali a 0, quindi possiamo elevarli al quadrato: $x^2 - 2x + 1 < x^2 + 2x + 1$, cioè $x > 0$. Il disegno conferma: i punti più vicini a 1 che a $-1$ stanno a destra del punto medio 0.
3. $\lvert x^2 - 4 \rvert \le 5$ significa $-5 \le x^2 - 4 \le 5$, quindi $x^2 \le 9$, cioè $-3 \le x \le 3$. La disuguaglianza di sinistra, $x^2 \ge -1$, vale per ogni $x$.
:::

## La disuguaglianza triangolare

::: theorem thm:reals-triangle (Disuguaglianza triangolare)
Per tutti $x$ e $y$ in un campo ordinato, $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$.
:::

::: proof
Per il punto 2 della @prop:reals-abs-rules, $-\lvert x \rvert \le x \le \lvert x \rvert$ e $-\lvert y \rvert \le y \le \lvert y \rvert$. Sommiamo le due disuguaglianze usando il punto 6 della @prop:reals-order-rules:
$$ -\bigl(\lvert x \rvert + \lvert y \rvert\bigr) \le x + y \le \lvert x \rvert + \lvert y \rvert . $$
Il punto 4 della @prop:reals-abs-rules, con $a = \lvert x \rvert + \lvert y \rvert$, la trasforma in $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$.
:::

::: lean thm:reals-triangle
:::

La @fig:reals-triangle-inequality mostra quando i due membri sono uguali. Se $x$ e $y$ puntano nella stessa direzione, i passi si sommano e c'è uguaglianza. Se puntano in direzioni opposte, una parte di un passo annulla l'altro, e il membro di sinistra è più piccolo. Per $x = 5$ e $y = -2$ il membro di sinistra è $3$ e quello di destra è $7$.

::: figure fig:reals-triangle-inequality {fig=n1-triangle-inequality width=1}
La disuguaglianza triangolare su una retta. Ogni numero è disegnato come un passo da 0. (a) $x = 3$ e $y = 2$ puntano nella stessa direzione: $\lvert x + y \rvert = 5 = \lvert x \rvert + \lvert y \rvert$. (b) $x = 5$ e $y = -2$ puntano in direzioni opposte: $\lvert x + y \rvert = 3 < 7 = \lvert x \rvert + \lvert y \rvert$.
:::

Il nome viene dal piano, dove i tre lati di un triangolo obbediscono alla stessa regola (A1 la dimostra per i vettori). Sulla retta la usiamo più spesso per le distanze. Con $x - z$ e $z - y$ al posto di $x$ e $y$ dà
$$ \lvert x - y \rvert \le \lvert x - z \rvert + \lvert z - y \rvert , $$ {#eq:reals-triangle-distance}
quindi un viaggio da $x$ a $y$ con una sosta in $z$ non è mai più breve del viaggio diretto. Nel Capitolo 2 questo è il passo che trasforma «$a_n$ è vicino a $L$ e $L$ è vicino a $M$» in «$a_n$ è vicino a $M$».

::: check chk:ordered-field
1. Quale assioma dà $x + 1 > x$, una volta che si sa $1 > 0$?
2. Risolvi $\lvert x + 2 \rvert \le 1$ e scrivi la risposta come due disuguaglianze.
3. Trova $x$ e $y$ con $\lvert x + y \rvert = 1$ e $\lvert x \rvert + \lvert y \rvert = 9$.
:::
