---
title: "Previsione"
source: content/S22-statistics/07-least-squares-line/05-lsl-predict.md
source_hash: "d0ac86a7"
translator: agent
reviewed_by: ""
---

La retta dei minimi quadrati è stata costruita per prevedere $y$ a partire da $x$. In questa sezione spieghiamo come usarla bene: all'interno dell'intervallo dei dati, per medie piuttosto che per singoli casi, e nella direzione giusta.

## Previsione all'interno dei dati

Per prevedere $y$ per un nuovo valore di $x$, si sostituisce $x$ nella retta: $\hat{y} = a + bx$. La previsione è una media, non una promessa. Per una giornata di 30 gradi, la retta delle bibite prevede 150 bibite. Nei giorni dei dati, le vendite effettive si scostavano dalla retta, in un caso tipico, di $\sigma_e = 7.2$ bibite. Quindi il gestore può aspettarsi circa 150 bibite, più o meno 7.

La retta descrive i dati da cui proviene. Una retta relativa a un negozio, una scuola o un anno può non valere per un altro. Il gestore può usare la retta per lo stesso negozio la prossima estate. La retta dice poco su un negozio in un'altra città.

## Fuori dai dati

::: definition def:lsl-extrapolation (Estrapolazione)
Un'**estrapolazione** è una previsione ottenuta da una retta per un valore di $x$ esterno all'intervallo dei valori di $x$ dei dati.
:::

I dati non dicono nulla sulla forma della relazione fuori dal loro intervallo. Una retta che si adatta bene da 22 a 35 gradi può curvarsi, fermarsi o invertirsi a temperature diverse.

::: example ex:lsl-cold (Una giornata fredda)
La retta delle bibite è $y = -67.2 + 7.25x$. Per una giornata di 0 gradi prevede $-67$ bibite, che è impossibile. Per 45 gradi prevede 259 bibite, ma in una giornata così il negozio potrebbe restare senza bibite o chiudere. La @fig:lsl-extrapolate mostra la retta dentro e fuori dai dati.
:::

::: figure fig:lsl-extrapolate {fig=s22-lsl-extrapolate width=0.6}
La retta delle bibite, continua da 22 a 35 gradi, dove si trovano i dati, e tratteggiata all'esterno. A 0 gradi prevede $-67$ bibite.
:::

::: pitfall pit:lsl-time (Rette nel tempo)
Una retta che descrive l'altezza di un bambino da 2 a 10 anni sale di circa 6 cm all'anno. A 40 anni prevede più di 3 metri. Le tendenze nel tempo sono una fonte comune di errori da estrapolazione, perché la crescita rallenta, i prezzi fanno salti e le abitudini cambiano.
:::

## La seconda retta

Finora abbiamo previsto $y$ da $x$. Per prevedere $x$ da $y$, si scambiano i ruoli. La correlazione non cambia (@prop:crr-swap), quindi per il @thm:lsl-line la retta migliore per prevedere $x$ è
$$ \hat{x} = \bar{x} + r \frac{\sigma_x}{\sigma_y} (y - \bar{y}) . $$
Anche questa passa per il punto delle medie. Ma è una retta diversa, perché rende piccoli i residui orizzontali, non quelli verticali.

::: proposition prop:lsl-two-lines (Le due rette)
Sia $0 < |r| < 1$. Nel piano con $x$ in orizzontale e $y$ in verticale, la retta per prevedere $y$ da $x$ ha pendenza $r \frac{\sigma_y}{\sigma_x}$, e la retta per prevedere $x$ da $y$ ha pendenza $\frac{1}{r} \frac{\sigma_y}{\sigma_x}$. Le due rette si incontrano nel punto delle medie e in nessun altro punto.
:::

::: proof
La prima pendenza è quella del @thm:lsl-line. Per la seconda retta, si risolve $x = \bar{x} + r \frac{\sigma_x}{\sigma_y}(y - \bar{y})$ rispetto a $y$: $y = \bar{y} + \frac{1}{r} \frac{\sigma_y}{\sigma_x} (x - \bar{x})$. Entrambe le rette passano per $(\bar{x}, \bar{y})$. Il rapporto tra le pendenze è $r^2 \ne 1$, quindi le pendenze sono diverse, e due rette con pendenze diverse si incontrano in un solo punto.
:::

La @fig:lsl-two-lines mostra le due rette per i test dell'@ex:lsl-tests.

::: figure fig:lsl-two-lines {fig=s22-lsl-two-lines width=0.6}
I due test dell'@ex:lsl-tests. La retta continua prevede il secondo test dal primo, con pendenza 0.61. La retta tratteggiata prevede il primo test dal secondo; in questo grafico ha pendenza 1.68. Si incontrano nel punto delle medie.
:::

::: example ex:lsl-backwards (Previsione del primo test)
Per i due test, la retta del secondo test è $\hat{y} = 23.3 + 0.614x$ e la retta del primo test è $\hat{x} = 24.0 + 0.596y$. Uno studente ottiene 70 punti nel secondo test. La seconda retta prevede $24.0 + 0.596 \cdot 70 = 65.7$ punti nel primo test. Se invece risolviamo la prima retta rispetto a $x$, otteniamo $\frac{70 - 23.3}{0.614} = 76.1$, che trascura l'effetto di regressione.
:::

::: pitfall pit:lsl-invert (Non usare la retta al contrario)
La retta per prevedere $y$ da $x$ non prevede $x$ da $y$. Risolverla rispetto a $x$ usa la retta appiattita nella direzione sbagliata, e la previsione risulta troppo lontana dalla media di $x$. Usa la seconda retta.
:::

## Un punto può spostare la retta

La retta dei minimi quadrati usa le stesse somme di $r$, quindi anche i punti lontani della @sec:crr-limits spostano la retta. Nel gruppo IV della @fig:crr-anscombe, un solo punto decide l'intera pendenza. Un punto lontano da $\bar{x}$ tira di più la retta, perché ha una leva lunga: una variazione del suo $y$ di $d$ cambia la pendenza di $\frac{d (x_i - \bar{x})}{n\sigma_x^2}$. Riporta la retta con quel punto e senza.

::: remark rem:lsl-more
Negli studi reali si usano spesso diverse variabili esplicative, come la temperatura e il giorno della settimana per le bibite. L'idea dei minimi quadrati è la stessa, e A1 la risolve con le matrici. S22 si limita a una sola variabile esplicativa.
:::

::: check chk:lsl-predict
La retta delle bibite è $y = -67.2 + 7.25x$, per temperature comprese tra 22 e 35 gradi. (a) Prevedi le vendite per 26 gradi. (b) Una previsione per 15 gradi è affidabile? Perché? (c) Il gestore vuole sapere a quale temperatura corrispondono 180 bibite. Quale retta deve usare?
:::
