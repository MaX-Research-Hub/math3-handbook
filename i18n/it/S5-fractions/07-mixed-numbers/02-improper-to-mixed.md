---
title: Da un nome all'altro
source: content/S5-fractions/07-mixed-numbers/02-improper-to-mixed.md
source_hash: "1265c28e"
translator: agent
reviewed_by: ""
---

Come scriviamo $\frac{11}{3}$ come numero misto? Potremmo disegnare 11 terzi e contare. Ma c'è un modo più veloce, con la divisione.

## Da una frazione impropria a un numero misto

Tre terzi formano un intero. Quindi mettiamo gli 11 terzi in gruppi di 3. Ogni gruppo è un intero. Guarda la @fig:mixed-division.

::: figure fig:mixed-division {fig=s5-mixed-division width=0.95}
Undici terzi in strisce di 3 terzi. Tre strisce sono piene: 3 interi. L'ultima striscia ha 2 terzi. Quindi $\frac{11}{3} = 3\frac{2}{3}$.
:::

Quanti gruppi di 3 ci sono in 11? Questa è la divisione $11 \div 3$. In S3, Capitolo 7, hai imparato a dividere con il resto: $11 \div 3 = 3$ resto 2, perché $3 \times 3 + 2 = 11$. Quindi ci sono 3 gruppi pieni, 3 interi, e avanzano 2 terzi:

$$\frac{11}{3} = 3\frac{2}{3}$$

Il quoziente dà gli interi. Il resto dà le parti che avanzano. Il denominatore resta lo stesso.

::: proposition prop:mixed-division (Dividere per trovare il numero misto)
Sia $\frac{a}{b}$ una frazione. Dividi $a$ per $b$ con il resto: $a = q \times b + r$, dove il resto $r$ è minore di $b$. Allora
$$\frac{a}{b} = q + \frac{r}{b}$$
Quando $r$ non è 0, questo è il numero misto $q\frac{r}{b}$. Quando $r$ è 0, la frazione è il numero naturale $q$.
:::

::: proof (Perché funziona)
La frazione $\frac{a}{b}$ è $a$ parti, e ogni parte è $\frac{1}{b}$ di un intero. Metti le parti in gruppi di $b$, come nella @fig:mixed-division. Un gruppo di $b$ parti è $\frac{b}{b}$, un intero. Poiché $a = q \times b + r$, le $a$ parti formano $q$ gruppi pieni e $r$ parti in più. I $q$ gruppi sono $q$ interi, e le $r$ parti sono $\frac{r}{b}$. Quindi $\frac{a}{b} = q + \frac{r}{b}$.
:::

::: example ex:mixed-seventeen-fifths (Diciassette quinti)
Scrivi $\frac{17}{5}$ come numero misto. Dividi: $17 \div 5 = 3$ resto 2, perché $3 \times 5 + 2 = 17$. Quindi $\frac{17}{5} = 3\frac{2}{5}$.
:::

::: example ex:mixed-no-remainder (Nessun resto)
Scrivi $\frac{12}{4}$ in un altro modo. Dividi: $12 \div 4 = 3$ resto 0. Non avanzano parti, quindi $\frac{12}{4} = 3$, un numero naturale. Dodici quarti fanno 3 interi.
:::

## Da un numero misto a una frazione impropria

Ora torniamo indietro. Quanti quinti ci sono in $2\frac{3}{5}$? Guarda la @fig:mixed-to-improper. Ogni intero è 5 quinti, quindi 2 interi sono $2 \times 5 = 10$ quinti. Con gli altri 3 quinti ci sono $10 + 3 = 13$ quinti:

$$2\frac{3}{5} = \frac{2 \times 5 + 3}{5} = \frac{13}{5}$$

::: figure fig:mixed-to-improper {fig=s5-mixed-to-improper width=0.95}
Due strisce piene in quinti e 3 quinti di una terza striscia. I quinti colorati sono contati da 1 a 13.
:::

Per scrivere un numero misto come frazione impropria, moltiplica il numero naturale per il denominatore, e aggiungi il numeratore. Il denominatore resta lo stesso. È la proposizione letta al contrario: $q\frac{r}{b} = \frac{q \times b + r}{b}$.

::: example ex:mixed-four-and-a-sixth (Quattro e un sesto)
Scrivi $4\frac{1}{6}$ come frazione impropria. Quattro interi sono $4 \times 6 = 24$ sesti. Con l'altro sesto sono 25 sesti: $4\frac{1}{6} = \frac{25}{6}$. Controlla con la divisione: $25 \div 6 = 4$ resto 1.
:::

::: pitfall pit:mixed-multiply-right (Moltiplica per il denominatore)
Per scrivere $2\frac{3}{5}$ come frazione impropria, moltiplica il numero naturale 2 per il denominatore 5, non per il numeratore 3. Ogni intero è 5 quinti. Il risultato $\frac{2 \times 3 + 5}{5} = \frac{11}{5}$ è sbagliato: $\frac{11}{5}$ è $2\frac{1}{5}$, non $2\frac{3}{5}$.
:::

::: check chk:improper-to-mixed
1. Scrivi $\frac{9}{4}$ e $\frac{23}{5}$ come numeri misti.
2. Scrivi $3\frac{1}{2}$ e $1\frac{5}{8}$ come frazioni improprie.
3. $\frac{20}{5}$ è un numero misto o un numero naturale?
:::
