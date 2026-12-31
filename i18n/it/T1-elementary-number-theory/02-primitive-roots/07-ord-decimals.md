---
title: Periodi decimali e congettura di Artin
source: content/T1-elementary-number-theory/02-primitive-roots/07-ord-decimals.md
source_hash: "4153d036"
translator: agent
reviewed_by: ""
---

Dividi 1 per 7 con la divisione in colonna: $1/7 = 0.142857\,142857\ldots$, e il blocco di sei cifre si ripete all'infinito. Dividi 1 per 13: $1/13 = 0.076923\,076923\ldots$, di nuovo sei cifre. Perché sei, e quali primi danno i blocchi più lunghi?

Sia $n \geq 2$ con $\gcd(n, 10) = 1$. Il **periodo decimale** di $1/n$ è il minimo $j \geq 1$ tale che le cifre decimali di $1/n$ si ripetano con periodo $j$ a partire dalla prima cifra.

::: proposition prop:ord-decimal-period (Il periodo è un ordine)
Sia $n \geq 2$ con $\gcd(n, 10) = 1$. Allora le cifre decimali di $1/n$ si ripetono a partire dalla prima cifra, e il periodo decimale di $1/n$ è $\operatorname{ord}_n(10)$.
:::

::: proof
Sia $k = \operatorname{ord}_n(10)$. Allora $n$ divide $10^k - 1$, diciamo $10^k - 1 = nc$ con $0 < c < 10^k$. Quindi
$$
\frac{1}{n} = \frac{c}{10^k - 1} = c \left(10^{-k} + 10^{-2k} + 10^{-3k} + \cdots\right),
$$
e le cifre di $1/n$ sono le $k$ cifre di $c$, con gli zeri iniziali, ripetute all'infinito. Viceversa, supponi che le cifre si ripetano con periodo $j$ a partire dalla prima cifra, con blocco $B$. Allora $10^j/n - 1/n = B$ è un intero, quindi $n \mid 10^j - 1$, e $j \geq k$ per la definizione di ordine. Quindi il periodo minimo è $k$.
:::

Per $n = 7$ si ha $10^6 - 1 = 999999 = 7 \cdot 142857$, e $142857$ è il blocco. Per un primo $p \neq 2, 5$, il periodo divide $p - 1$, ed è uguale a $p - 1$ esattamente quando 10 è una radice primitiva modulo $p$. Allora $1/p$ ha il periodo più lungo possibile. Questi primi si chiamano primi a periodo completo. Sotto 200 sono 7, 17, 19, 23, 29, 47, 59, 61, 97, 109, 113, 131, 149, 167, 179, 181 e 193. Altri primi hanno periodi brevi: $1/11 = 0.0909\ldots$ ha periodo 2, $1/37 = 0.027027\ldots$ ha periodo 3, e $1/101$ ha periodo 4. La @fig:ord-decimal-periods rappresenta i periodi per i primi sotto 200.

::: figure fig:ord-decimal-periods {fig=t1-ord-decimal-periods width=0.95}
Il periodo decimale di $1/p$ per i primi $p < 200$ diversi da 2 e 5. Ogni punto sta sulla retta di altezza $p - 1$ o al di sotto, all'altezza di un divisore di $p - 1$. I diciassette primi a periodo completo (arancione) stanno sulla retta.
:::

Lo stesso vale in ogni base $b$. Il periodo di $1/p$ in base $b$ è $\operatorname{ord}_p(b)$, e in base 2 i primi a periodo completo sono quelli per cui 2 è una radice primitiva.

## La congettura di Artin

Esistono infiniti primi a periodo completo? Nella @fig:ord-decimal-periods sono più di un terzo dei primi, e tra i primi sotto $10^5$, 10 è una radice primitiva per il 37.7% di essi, e 2 per il 37.6% di essi. È una congettura che ce ne siano infiniti, e la fine di questa sezione dice che cosa si sa.

::: remark rem:ord-artin (L'enunciato della congettura)
Sia $a$ un intero che non è $-1$ e non è un quadrato. Allora $a$ è una radice primitiva modulo infiniti primi.
:::

Le due eccezioni sono necessarie. L'elemento invertibile $-1$ ha ordine al più 2. Un quadrato $a = b^2$ soddisfa $a^{(p-1)/2} = b^{p-1} \equiv 1$ per ogni primo dispari $p \nmid b$, quindi il suo ordine è al più $(p - 1)/2$. Emil Artin propose la **congettura di Artin** nel 1927. Diede anche una stima della proporzione di primi per cui $a$ è una radice primitiva. Per $a = 2$ e per $a = 10$ la sua stima è circa $0.3739558$, vicina ai conteggi qui sopra.

Quello che si sa è meno, ed è più difficile di quanto c'è in questo libro. Nel 1967 Christopher Hooley dimostrò la congettura, con la proporzione di Artin, sotto l'ipotesi di Riemann generalizzata, un'affermazione non dimostrata sugli zeri di funzioni legate ai campi di numeri [@hooley1967]. Nel 1986 Roger Heath-Brown dimostrò, senza alcuna ipotesi non dimostrata, che i primi $a$ per cui la congettura è falsa sono al più due [@heathbrown1986]. Quindi almeno uno tra 2, 3 e 5 è una radice primitiva modulo infiniti primi. Ma per nessun singolo $a$, nemmeno per 2, si ha una dimostrazione pubblicata a dicembre 2026. Un articolo non ancora pubblicato di OpenAI, datato 4 ottobre 2026, afferma che ogni intero $a$ diverso da $-1$ e dai quadrati è una radice primitiva modulo infiniti primi [@openai2026l]. Non afferma la proporzione di Artin, e questo capitolo non la usa.

::: check chk:ord-decimals
1. Trova i periodi decimali di $1/21$ e $1/27$ con la @prop:ord-decimal-period.
2. Perché 4 non è una radice primitiva modulo nessun primo dispari?
3. Trova i primi $p$ per cui $1/p$ ha periodo 5, usando $10^5 - 1 = 99999 = 9 \cdot 41 \cdot 271$.
:::
