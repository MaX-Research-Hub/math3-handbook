---
title: Sistemi da problemi
source: content/S14-linear-functions/06-two-conditions/04-tcs-stories.md
source_hash: "c95f2fde"
translator: agent
reviewed_by: ""
---

Una fattoria ha galline e conigli. Insieme hanno 12 teste e 34 zampe. Quanti animali ci sono di ogni specie? Ogni gallina ha una testa e due zampe, e ogni coniglio ha una testa e quattro zampe. Due dati su due incognite danno un sistema. In questa sezione trasformiamo problemi in sistemi, semplifichiamo le equazioni prima di risolverle e verifichiamo la risposta nel problema.

## Equazioni più semplici

Le zampe danno l'equazione $2x + 4y = 34$. Tutti i suoi coefficienti sono pari, quindi vorremmo dividere per 2. La proposizione seguente dice che questo non cambia le soluzioni.

::: proposition prop:tcs-multiply (Moltiplicare un'equazione)
Sia $k$ un numero con $k \neq 0$. Moltiplica entrambi i membri di un'equazione di un sistema per $k$. Il nuovo sistema ha le stesse soluzioni del precedente.
:::

::: proof
Sia l'equazione $px + qy = r$, così la nuova equazione è $kpx + kqy = kr$. L'altra equazione non cambia. Supponi che una coppia $(x, y)$ renda vera $px + qy = r$. Allora $k(px + qy) = kr$, cioè $kpx + kqy = kr$. Viceversa, supponi che $kpx + kqy = kr$. Dividi entrambi i membri per $k$, il che si può fare poiché $k \neq 0$. Si ottiene $px + qy = r$. Quindi una coppia è soluzione di un'equazione esattamente quando è soluzione dell'altra, e i due sistemi hanno le stesse soluzioni.
:::

La proposizione è la regola di S11 sulle equazioni equivalenti, usata in un sistema. Il grafico lo mostra: le equazioni $px + qy = r$ e $kpx + kqy = kr$ rappresentano la stessa retta. Con $k = 0$ la regola non vale, perché ogni equazione diventa $0 = 0$.

## Da un problema a un sistema

Per risolvere un problema con due incognite, segui quattro passi.

1. Dai un nome alle due incognite, con le loro unità di misura.
2. Scrivi un'equazione per ogni dato del problema.
3. Semplifica le equazioni e risolvi il sistema con una tabella, un grafico o la @prop:tcs-steps.
4. Verifica la risposta nel problema, non solo nelle equazioni.

::: example ex:tcs-chickens (Galline e conigli)
Una fattoria ha galline e conigli, con 12 teste e 34 zampe in tutto. Trova il numero di animali di ogni specie.

Passo 1. Sia $x$ il numero di galline e $y$ il numero di conigli.

Passo 2. Le teste danno $x + y = 12$. Le zampe danno $2x + 4y = 34$.

Passo 3. Dividi la seconda equazione per 2, come consente la @prop:tcs-multiply: $x + 2y = 17$. Poi usa la @prop:tcs-steps con $a = 1$, $b = 2$, $c = 17$ e $s = 12$: $x = \frac{17 - 2 \times 12}{1 - 2} = \frac{-7}{-1} = 7$, e $y = 12 - 7 = 5$. La @fig:tcs-chickens mostra le due rette e il loro punto d'incontro.

Passo 4. Verifica nel problema: 7 galline e 5 conigli hanno $7 + 5 = 12$ teste e $7 \times 2 + 5 \times 4 = 14 + 20 = 34$ zampe. La fattoria ha 7 galline e 5 conigli.
:::

::: figure fig:tcs-chickens {fig=s14-tcs-chickens width=0.55}
Le teste danno la retta $x + y = 12$, e le zampe danno la retta $x + 2y = 17$. Si incontrano in $(7, 5)$: 7 galline e 5 conigli.
:::

Il Passo 4 richiede qualcosa in più rispetto alle equazioni. In un problema, le incognite devono spesso essere numeri interi, oppure non negative. Un sistema può avere una soluzione che il problema non ammette.

::: example ex:tcs-impossible (Un controesempio: un problema senza soluzione)
Una fattoria ha galline e conigli, con 10 teste e 25 zampe. Il sistema è $x + y = 10$, $2x + 4y = 25$. Per la @prop:tcs-steps, $x = \frac{25 - 40}{2 - 4} = \tfrac{15}{2}$ e $y = \tfrac{5}{2}$. Il sistema ha una soluzione, ma il problema no: non esiste mezza gallina. Ogni animale ha un numero pari di zampe, quindi 25 zampe sono impossibili.
:::

Un problema richiede due dati diversi. Supponi che un rettangolo abbia perimetro 30 m e che metà del suo perimetro sia 15 m. Con la larghezza $x$ m e la lunghezza $y$ m, i dati danno $2x + 2y = 30$ e $x + y = 15$. Per la @prop:tcs-multiply queste due equazioni hanno le stesse soluzioni, quindi il secondo dato non aggiunge nulla di nuovo. Il sistema ha infinite soluzioni, e il problema non determina il rettangolo.

::: pitfall pit:tcs-units (Due unità in un problema)
Un viaggio di 35 km richiede 2 ore: $x$ ore a piedi a 5 km all'ora, e $y$ ore in autobus a 30 km all'ora. Bao scrive $x + y = 120$ per il tempo in minuti e $5x + 30y = 35$ con le ore. Le sue due equazioni usano unità diverse per le stesse incognite, quindi il sistema è sbagliato. In ore, $x + y = 2$, e la @prop:tcs-steps dà $x = \frac{35 - 60}{5 - 30} = 1$ e $y = 1$. Scegli una sola unità per ogni incognita e usala in tutte le equazioni.
:::

::: check chk:tcs-stories
1. Due numeri hanno somma 25, e uno è 4 volte l'altro. Scrivi un sistema e trova i numeri.
2. Una fattoria ha galline e mucche, con 5 teste e 16 zampe. Quanti animali ci sono di ogni specie?
3. Semplifica l'equazione $3x + 6y = 21$ con la @prop:tcs-multiply. $(1, 3)$ è soluzione di entrambe le forme?
4. Un negozio vende penne a 3 ciascuna e quaderni a 5 ciascuno. Hoa compra 8 oggetti per 30. Quante penne e quanti quaderni compra?
:::
