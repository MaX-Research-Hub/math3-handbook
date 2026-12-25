---
title: "L'esponenziale, il logaritmo e la crescita con un tetto"
source: content/S24-precalculus/01-twelve-functions/02-twf-exp-log.md
source_hash: "52150057"
translator: agent
reviewed_by: ""
---

Questa sezione tratta tre funzioni che descrivono una crescita: $e^x$, $\ln x$ e una nuova funzione che cresce verso un tetto.

## L'esponenziale e il logaritmo

La funzione $e^x$ di S18 è definita per ogni numero reale $x$ e i suoi valori sono positivi. Cresce su tutta la retta dei numeri. Il suo grafico attraversa l'asse verticale in $(0, 1)$, poiché $e^0 = 1$, e passa per $(1, e)$ con $e \approx 2.718$. Lontano a sinistra i valori si avvicinano a 0. Lontano a destra crescono senza limite, e in fretta: $e^{10} \approx 22\,026$.

Il logaritmo naturale $\ln x$ è l'inversa di $e^x$. Per $x > 0$, il numero $\ln x$ è l'esponente $y$ tale che $e^y = x$. Quindi $\ln x$ è definito solo per $x > 0$ e assume ogni valore reale. Il suo grafico incontra l'asse $x$ in $(1, 0)$, poiché $\ln 1 = 0$, e passa per $(e, 1)$.

::: proposition prop:twf-mirror (Immagini speculari)
Un punto $(a, b)$ appartiene al grafico di $y = e^x$ se e solo se il punto $(b, a)$ appartiene al grafico di $y = \ln x$. Quindi i due grafici sono immagini simmetriche rispetto alla retta $y = x$.
:::

::: proof
Il punto $(a, b)$ appartiene al grafico di $e^x$ quando $b = e^a$. Allora $b > 0$ e $a$ è l'esponente che trasforma $e$ in $b$, quindi $a = \ln b$. Ciò significa che $(b, a)$ appartiene al grafico di $\ln x$. Viceversa, se $a = \ln b$ con $b > 0$, allora $e^a = b$ per la definizione di logaritmo. La riflessione rispetto alla retta $y = x$ manda ogni punto $(a, b)$ in $(b, a)$, quindi trasforma un grafico nell'altro.
:::

La @fig:twf-exp-log mostra la coppia. Ogni caratteristica di un grafico ha una caratteristica speculare nell'altro. L'esponenziale si avvicina all'asse $x$ a sinistra; il logaritmo si avvicina all'asse $y$ dal basso. L'esponenziale cresce rapidamente a destra, mentre il logaritmo cresce lentamente. Per raggiungere il valore 10, il logaritmo richiede $x = e^{10} \approx 22\,026$.

::: figure fig:twf-exp-log {fig=s24-twf-exp-log width=0.6}
I grafici di $y = e^x$ e $y = \ln x$ sono immagini simmetriche rispetto alla retta tratteggiata $y = x$. I punti $(0, 1)$ e $(1, 0)$ si corrispondono, e così pure $(1, e)$ e $(e, 1)$.
:::

Nessuna delle due funzioni è pari o dispari. Il logaritmo non lo è perché il suo dominio non è simmetrico rispetto a 0. L'esponenziale non lo è perché $e^{-1} \approx 0.368$ non è né $e^1$ né $-e^1$.

::: example ex:twf-exp-fast (L'esponenziale batte il cubo)
Confronta $e^x$ e $x^3$. Per $x = 2$ si ottiene $e^2 \approx 7.39 < 8$, e per $x = 4$ si ottiene $e^4 \approx 54.6 < 64$. Ma per $x = 5$ si ottiene $e^5 \approx 148.4 > 125$, e per $x = 10$ si ottiene $e^{10} \approx 22\,026 > 1000$. Da $x = 5$ in poi, l'esponenziale resta in vantaggio. N1, *Analisi*, dimostra che $e^x$ alla fine supera ogni potenza di $x$, per quanto alta sia. Il Capitolo 8 di questo libro lo mostra con le tabelle.
:::

## Crescita con un tetto

Una voce si diffonde in una scuola di 1000 studenti. All'inizio un solo studente la conosce. Ogni giorno, ogni studente che conosce la voce la racconta ad altri. All'inizio il numero di studenti che la conosce cresce come un'esponenziale, poiché ogni nuovo ascoltatore diventa un nuovo raccontatore. Ma la scuola ha solo 1000 studenti. Verso la fine della storia, la maggior parte delle persone che un raccontatore incontra conosce già la voce, e la crescita rallenta. Il numero di studenti che conosce la voce non può superare 1000.

Nessuna potenza, esponenziale o logaritmo si comporta così. Serve una funzione che cresca come $e^x$ all'inizio e poi si appiani sotto un tetto.

::: definition def:twf-logistic (La funzione logistica)
La **funzione logistica** è
$$ L(x) = \frac{1}{1 + e^{-x}}. $$
:::

Per ogni $x$ il denominatore $1 + e^{-x}$ è maggiore di 1, quindi $L(x)$ è definita e sta tra 0 e 1. Per $x = 0$ si ottiene $L(0) = \frac{1}{1 + 1} = \frac{1}{2}$. Alcuni valori:

| $x$ | $-4$ | $-2$ | $-1$ | 0 | 1 | 2 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $L(x)$ | $0.0180$ | $0.1192$ | $0.2689$ | $0.5$ | $0.7311$ | $0.8808$ | $0.9820$ |

Al crescere di $x$, $e^{-x}$ si avvicina a 0, quindi $L(x)$ si avvicina a $\frac{1}{1 + 0} = 1$. Quando $x$ va molto a sinistra, $e^{-x}$ cresce senza limite, quindi $L(x)$ si avvicina a 0. Le rette $y = 0$ e $y = 1$ sono asintoti orizzontali del grafico, nel senso di S17. Al crescere di $x$, $e^{-x}$ decresce, il denominatore decresce e la frazione cresce. Quindi $L$ cresce su tutta la retta dei numeri.

::: proposition prop:twf-logistic (Simmetria della funzione logistica)
Per ogni reale $x$, $L(-x) = 1 - L(x)$. Quindi il grafico di $L$ si trasforma in sé stesso con una rotazione di mezzo giro attorno al punto $(0, \frac{1}{2})$.
:::

::: proof
Moltiplichiamo il numeratore e il denominatore di $L(-x) = \frac{1}{1 + e^{x}}$ per $e^{-x}$:
$$ L(-x) = \frac{e^{-x}}{e^{-x} + 1} = \frac{(1 + e^{-x}) - 1}{1 + e^{-x}} = 1 - \frac{1}{1 + e^{-x}} = 1 - L(x). $$
La rotazione di mezzo giro attorno a $(0, \frac{1}{2})$ manda il punto $(x, y)$ in $(-x, 1 - y)$. Se $y = L(x)$, allora $1 - y = L(-x)$ per l'identità, quindi il punto immagine appartiene di nuovo al grafico.
:::

Quindi la funzione logistica non è né pari né dispari, ma possiede una simmetria tutta sua: il suo grafico ha lo stesso aspetto dopo mezzo giro attorno al suo punto centrale. La @fig:twf-logistic mostra la forma a S. Per $x$ molto inferiore a 0 il termine $e^{-x}$ è molto più grande di 1, quindi $L(x) = \frac{1}{1 + e^{-x}}$ è vicino a $\frac{1}{e^{-x}} = e^x$. All'estrema sinistra la curva logistica e la curva esponenziale quasi coincidono. Il tetto comincia a farsi sentire vicino a $x = 0$.

::: figure fig:twf-logistic {fig=s24-twf-logistic width=0.85}
La funzione logistica $L(x) = \frac{1}{1 + e^{-x}}$ sta tra i suoi asintoti $y = 0$ e $y = 1$ e passa per $(0, \frac{1}{2})$. La curva sottile $y = e^x$ la accompagna a sinistra e se ne stacca vicino a $x = -1$.
:::

::: example ex:twf-rumour (La voce)
Un modello per la voce è
$$ N(t) = \frac{1000}{1 + 999 e^{-t}}, $$
dove $N(t)$ è il numero di studenti che conosce la voce dopo $t$ giorni. All'inizio $N(0) = \frac{1000}{1000} = 1$. Alcuni valori, arrotondati:

| $t$ (giorni) | 0 | 2 | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $N(t)$ | 1 | 7.3 | 51.8 | 287.7 | 749.0 | 956.6 | 993.9 |
| $e^t$ | 1 | 7.4 | 54.6 | 403.4 | 2981 | 22026 | 162755 |

Nei primi quattro giorni $N(t)$ ed $e^t$ sono vicini. Poi l'esponenziale decolla e $N(t)$ si appiana sotto 1000. Metà della scuola conosce la voce quando $999 e^{-t} = 1$, cioè per $t = \ln 999 \approx 6.9$ giorni. Il Capitolo 2 mostra che $N(t) = 1000\,L(t - \ln 999)$: il grafico di $N$ è il grafico di $L$ traslato a destra di $\ln 999$ e dilatato verticalmente del fattore 1000.
:::

Le curve logistiche descrivono molti processi che crescono e poi si arrestano: una popolazione di animali su un'isola con risorse limitate, le vendite di un nuovo telefono, la diffusione di una malattia in una città. Il tetto è chiamato capacità portante in biologia. In ogni caso, la crescita iniziale sembra esponenziale e una previsione fatta con un'esponenziale è troppo alta.

::: pitfall pit:twf-never-reaches (Il tetto non viene mai raggiunto)
$L(x) < 1$ per ogni $x$, poiché il denominatore $1 + e^{-x}$ è sempre maggiore di 1. Quindi «la funzione logistica raggiunge 1 per $x = 10$» è falso, anche se $L(10) \approx 0.99995$. Nel modello della voce, $N(t)$ si avvicina a 1000 ma non gli è mai uguale. Una scuola reale è diversa: dopo qualche giorno ogni studente conosce la voce. Il modello descrive la tendenza, non l'ultimo studente.
:::

::: check chk:twf-exp-log
1. Risolvi $e^x = 5$ e $\ln x = -2$. Segna le due soluzioni sui grafici della @fig:twf-exp-log.
2. Calcola $L(3)$ e $L(-3)$ con quattro cifre decimali e verifica che la loro somma sia 1.
3. Dimostra che $L(x) = \frac{e^x}{e^x + 1}$.
4. Nel modello della voce, dopo quanti giorni la conoscono 900 studenti?
:::
