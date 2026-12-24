---
title: Quanto è buona una retta di tendenza?
source: content/S14-linear-functions/09-trend-lines/03-trd-errors.md
source_hash: "8da3dc32"
translator: agent
reviewed_by: ""
---

Nessuna retta di tendenza passa per tutti i punti di dati reali. Ciascun punto sta un po' sopra o un po' sotto la retta. Per giudicare una retta misuriamo quanto ogni punto è lontano dalla retta, nella direzione di $y$. In questa sezione sommiamo queste distanze con i loro segni e vediamo quali rette danno somma 0.

## L'errore di un punto

Sia $y = mx + b$ una retta di tendenza e sia $(x_i, y_i)$ un punto dei dati. La retta dà la stima $mx_i + b$ in corrispondenza di $x_i$. L'errore del punto è il valore del dato meno la stima:
$$e_i = y_i - (mx_i + b).$$
L'errore è positivo quando il punto sta sopra la retta, e negativo quando sta sotto. Il suo valore assoluto è la distanza verticale dal punto alla retta. La @fig:trd-errors mostra gli errori degli otto studenti per la retta $y = x$.

::: figure fig:trd-errors {fig=s14-trd-errors width=0.6}
La retta di tendenza $y = x$ e gli otto studenti. Un segmento verticale unisce ogni punto alla retta. La sua lunghezza è il valore assoluto dell'errore. Gli errori sono $2, 0, 2, -4, -1, 4, -2, -1$ e la loro somma è 0.
:::

::: example ex:trd-errors (Gli errori di y = x)
Per la retta $y = x$, la stima in corrispondenza di ogni apertura delle braccia è l'apertura delle braccia stessa. Lo studente con apertura delle braccia 150 cm e altezza 152 cm ha errore $152 - 150 = 2$. Lo studente con apertura delle braccia 162 cm e altezza 158 cm ha errore $158 - 162 = -4$. Tutti gli otto errori sono
$$2, \quad 0, \quad 2, \quad -4, \quad -1, \quad 4, \quad -2, \quad -1.$$
La loro somma è $8 - 8 = 0$. Gli errori positivi bilanciano quelli negativi.
:::

## Quando la somma degli errori è 0

Nell'esempio la somma 0 non è un caso. La proposizione seguente dice esattamente quando accade.

::: proposition prop:trd-means (Errori con somma 0)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ punti con punto delle medie $(p, q)$. Per la retta $y = mx + b$, la somma degli errori è
$$e_1 + e_2 + \dots + e_n = n \times (q - (mp + b)).$$
Quindi la somma degli errori è 0 esattamente quando la retta passa per il punto delle medie.
:::

::: proof
La somma degli errori è $(y_1 + \dots + y_n) - m(x_1 + \dots + x_n) - nb$. La somma degli $y_i$ è $nq$ e la somma degli $x_i$ è $np$, per la definizione di media. Quindi la somma degli errori è $nq - mnp - nb = n(q - (mp + b))$. Poiché $n$ non è 0, questa è 0 esattamente quando $q = mp + b$, cioè quando $(p, q)$ sta sulla retta.
:::

Con la @prop:trd-groups, questo mostra che gli errori della retta dei due gruppi hanno sempre somma 0. Un'altra retta per $(162, 162)$, come $y = \frac{1}{2}x + 81$, ha la stessa proprietà. Una retta che non passa per il punto delle medie non ce l'ha. Per la retta $y = x + 2$, ogni errore è minore di 2 rispetto a $y = x$, quindi la somma è $-16$. Questo è coerente con la proposizione: $8 \times (162 - 164) = -16$.

::: example ex:trd-flat (Un controesempio: la somma 0 non basta)
Bao prende la retta orizzontale $y = 162$ per il punto delle medie. I suoi errori sono
$$-10, \quad -8, \quad -2, \quad -4, \quad 1, \quad 8, \quad 4, \quad 11,$$
e anche la loro somma è 0. Ma la retta di Bao ignora la tendenza: dice che ogni studente è alto circa 162 cm, qualunque sia l'apertura delle braccia. La somma dei valori assoluti dei suoi errori è 48, mentre per $y = x$ è 16. Una buona retta di tendenza passa per il punto delle medie e ha errori piccoli.
:::

::: pitfall pit:trd-sign (Il segno di un errore)
Tuan calcola l'errore del punto $(162, 158)$ per la retta $y = x$ come $162 - 158 = 4$. Ma l'errore è il valore del dato meno la stima, cioè $158 - 162 = -4$. Il punto sta sotto la retta, quindi l'errore è negativo. Con il segno sbagliato, la somma degli errori non è più 0 e la verifica della @prop:trd-means non funziona.
:::

::: check chk:trd-errors
1. Trova gli errori dei punti $(1, 4)$, $(2, 4)$ e $(3, 7)$ per la retta $y = 2x + 1$. Quanto vale la loro somma?
2. I punti $(1, 3)$, $(3, 4)$ e $(5, 8)$ hanno punto delle medie $(3, 5)$. Senza calcolare i singoli errori, trova la somma degli errori per la retta $y = x + 1$.
3. Un insieme di dati ha punto delle medie $(4, 10)$. Per quale $b$ gli errori della retta $y = 2x + b$ hanno somma 0?
4. Per i punti $(1, 1)$, $(2, 5)$ e $(3, 9)$, confronta le rette $y = 5$ e $y = 4x - 3$. Qual è la retta di tendenza migliore?
:::
