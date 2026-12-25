---
title: Mosse che conservano l'ordine
source: content/S11-expressions-and-equations/10-inequalities/02-moves-that-keep-the-order.md
source_hash: "c7f496a0"
translator: agent
reviewed_by: ""
---

Per risolvere un'equazione, fai la stessa cosa su entrambi i membri. Puoi farlo anche con una disequazione, ma devi fare attenzione al verso. Parti dalla frase vera $2 < 5$. Aggiungi $3$ a entrambi i membri e ottieni $5 < 8$, che è vera. La @fig:ine-add mostra perché: aggiungere $3$ sposta entrambi i numeri di $3$ passi verso destra, quindi il loro ordine non cambia.

::: figure fig:ine-add {fig=s11-ine-add width=0.7}
Aggiungere $3$ sposta $2$ in $5$ e sposta $5$ in $8$. Entrambi i numeri si spostano della stessa distanza nella stessa direzione, quindi il numero minore resta a sinistra.
:::

## Moltiplicare per un numero negativo

Ora moltiplica entrambi i membri di $2 < 5$ per $-1$. Ottieni $-2$ e $-5$. Sulla retta dei numeri, $-5$ sta a sinistra di $-2$, quindi $-2 > -5$. L'ordine si è invertito. La @fig:ine-mirror mostra perché. Moltiplicare per $-1$ riflette ogni numero rispetto al punto $0$, come in uno specchio. Uno specchio mette a destra ciò che è a sinistra e a sinistra ciò che è a destra.

::: figure fig:ine-mirror {fig=s11-ine-mirror width=0.8}
Moltiplicare per $-1$ manda $2$ in $-2$ e $5$ in $-5$. La retta dei numeri viene riflessa rispetto a $0$. Il numero $5$ stava a destra di $2$, e la sua immagine $-5$ sta a sinistra di $-2$.
:::

La @fig:ine-moves-table parte da $2 < 5$ e fa sette mosse. Le righe in cui il verso si inverte sono colorate. Sono esattamente le righe in cui moltiplichi o dividi per un numero negativo.

::: figure fig:ine-moves-table {fig=s11-ine-moves-table width=0.7}
Sette mosse su entrambi i membri di $2 < 5$. Aggiungere, sottrarre, e moltiplicare o dividere per un numero positivo conserva il verso. Moltiplicare o dividere per un numero negativo lo inverte.
:::

::: proposition prop:ine-moves (Mosse su una disequazione)
Sia $a < b$ e sia $c$ un numero.

1. Allora $a + c < b + c$ e $a - c < b - c$.
2. Se $c > 0$, allora $ac < bc$ e $\frac{a}{c} < \frac{b}{c}$.
3. Se $c < 0$, allora $ac > bc$ e $\frac{a}{c} > \frac{b}{c}$.

Le stesse regole valgono per $a \le b$, con $\le$ al posto di $<$ e $\ge$ al posto di $>$.
:::

::: proof
La frase $a < b$ dice che $b - a$ è un numero positivo, perché $b$ sta a destra di $a$. Usiamo questo fatto in ogni parte.

Parte 1. La differenza $(b + c) - (a + c)$ è uguale a $b - a$. È positiva, quindi $a + c < b + c$. Sottrarre $c$ equivale ad aggiungere $-c$, quindi lo stesso ragionamento vale.

Parte 2. La differenza $bc - ac$ è uguale a $(b - a)c$. Questo è un prodotto di due numeri positivi, quindi è positivo. Allora $ac < bc$.

Parte 3. Ancora, $bc - ac = (b - a)c$. Ora $b - a$ è positivo e $c$ è negativo, quindi il prodotto è negativo. Allora $bc < ac$, cioè $ac > bc$.

Dividere per $c$ equivale a moltiplicare per $\frac{1}{c}$. Il numero $\frac{1}{c}$ ha lo stesso segno di $c$, quindi la divisione segue le stesse regole della moltiplicazione.
:::

::: lean prop:ine-moves
:::

La dimostrazione usa la proprietà distributiva $bc - ac = (b - a)c$ e la regola del segno di un prodotto. Per $c = -1$, la Parte 3 è la riflessione della @fig:ine-mirror.

Queste mosse trasformano una disequazione in una disequazione equivalente, proprio come le mosse per le equazioni danno [[equivalent-equations|equazioni equivalenti]]. Ogni mossa si può annullare. Aggiungere $3$ si annulla sottraendo $3$. Moltiplicare per $-2$ si annulla dividendo per $-2$, e questo rimette il verso com'era.

::: example ex:ine-moves (Mosse su una frase vera)
Parti da $-1 < 4$. Fai ogni mossa e scrivi la nuova frase.

Passo 1. Aggiungi $6$: $5 < 10$. Il verso resta.

Passo 2. Moltiplica $-1 < 4$ per $2$: $-2 < 8$. Il numero $2$ è positivo, quindi il verso resta.

Passo 3. Moltiplica $-1 < 4$ per $-3$: ottieni $3$ e $-12$. Il numero $-3$ è negativo, quindi inverti il verso: $3 > -12$. È vero.
:::

Una mossa non è nell'elenco. Non puoi moltiplicare entrambi i membri per $0$. Da $2 < 5$ ottieni $0$ e $0$, e $0 < 0$ è falso. Moltiplicando per $0$ si perde l'informazione, e non si può tornare indietro.

::: pitfall pit:ine-negative (Dividere per un numero negativo senza invertire il verso)
Questo è l'errore più comune con le disequazioni. Prendi $-3x < 12$. Uno studente divide per $-3$ e scrive $x < -4$. Proviamo con $x = 0$: allora $-3 \cdot 0 = 0 < 12$ è vero, quindi $0$ è una soluzione. Ma $0 < -4$ è falso, quindi la risposta $x < -4$ è sbagliata. Dividere per $-3$ inverte il verso. La risposta corretta è $x > -4$. Quando moltiplichi o dividi per un numero negativo, inverti il verso nello stesso passo.
:::

::: check chk:ine-moves
1. Da $3 < 7$, scrivi la frase che ottieni moltiplicando entrambi i membri per $-2$.
2. Da $x \ge 4$, scrivi la frase che ottieni dividendo entrambi i membri per $-4$.
3. Risolvi $-5x > 20$.
4. Sottrarre $10$ da entrambi i membri di $-1 < 2$ inverte il verso?
:::
