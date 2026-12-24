---
title: Una parabola per tre punti
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/05-par-three-points.md
source_hash: "8de5e23b"
translator: agent
reviewed_by: ""
---

Due punti fissano una retta. Quanti punti fissano una parabola? Una parabola $y = ax^2 + bx + c$ ha tre numeri $a$, $b$, $c$, quindi ci aspettiamo tre punti. In questa sezione dimostriamo che tre punti la fissano e troviamo l'equazione del getto d'acqua.

## Tre equazioni

::: example ex:par-three-points
Trova la parabola $y = ax^2 + bx + c$ per $(0, 3)$, $(1, 0)$ e $(2, -1)$ (@fig:par-three-points).

Sostituisci ogni punto nell'equazione:
$$ c = 3, \qquad a + b + c = 0, \qquad 4a + 2b + c = -1. $$
Con $c = 3$ le altre due equazioni diventano $a + b = -3$ e $4a + 2b = -4$, cioè $2a + b = -2$. Sottraendo: $a = 1$. Allora $b = -4$. Quindi la parabola è $y = x^2 - 4x + 3$. Verifica: per $x = 2$ il valore è $4 - 8 + 3 = -1$.
:::

::: figure fig:par-three-points {fig=s15-par-three-points width=1}
(a) I tre punti $(0, 3)$, $(1, 0)$, $(2, -1)$ e la parabola $y = x^2 - 4x + 3$ che passa per questi punti. (b) La stessa parabola come somma della retta per i primi due punti e di una correzione $a(x - 0)(x - 1)$, che vale 0 in entrambi questi punti.
:::

Il punto $(0, 3)$ ha dato subito $c$. Quando uno dei punti sta sull'asse $y$, parti da quello.

## Una sola parabola

Per tre punti qualsiasi passa sempre una parabola? Non sempre. Due punti con la stessa $x$ stanno su una retta verticale, e il grafico di una funzione ha un solo punto sopra ogni $x$. Per tre punti allineati passa la retta, e nessuna parabola. La proposizione seguente dice che questi sono gli unici ostacoli.

::: proposition prop:par-three-points (Tre punti)
Siano $(x_1, y_1)$, $(x_2, y_2)$, $(x_3, y_3)$ tre punti con ascisse diverse.

1. Esiste esattamente una funzione $f(x) = ax^2 + bx + c$, con $a$ eventualmente 0, il cui grafico passa per i tre punti.
2. Per questa funzione $a \ne 0$ esattamente quando i tre punti non sono su una retta.
:::

::: proof
*Esistenza.* Sia $m = \frac{y_2 - y_1}{x_2 - x_1}$ la pendenza della retta per i primi due punti. Per un numero $A$, poni
$$ f(x) = y_1 + m(x - x_1) + A(x - x_1)(x - x_2). $$
Allora $f(x_1) = y_1$, e $f(x_2) = y_1 + m(x_2 - x_1) = y_2$, per ogni $A$. Vogliamo $f(x_3) = y_3$, cioè
$$ A(x_3 - x_1)(x_3 - x_2) = y_3 - y_1 - m(x_3 - x_1). $$
Il fattore $(x_3 - x_1)(x_3 - x_2)$ non è 0, quindi esiste un unico $A$ di questo tipo. Sviluppando $f$, il coefficiente di $x^2$ è $A$.

*Unicità.* Supponi che $f$ e $g$ abbiano entrambe la forma $ax^2 + bx + c$ e che entrambi i grafici passino per i tre punti. Poni $d(x) = f(x) - g(x) = px^2 + qx + r$. Allora $d$ ha le tre radici distinte $x_1$, $x_2$, $x_3$. Se $p \ne 0$, questo è impossibile per la @prop:zp-at-most-two. Quindi $p = 0$. Se $q \ne 0$, l'equazione lineare $qx + r = 0$ ha una sola radice, $-\frac{r}{q}$. Quindi $q = 0$. Allora $d(x) = r$, e $d(x_1) = 0$ dà $r = 0$. Quindi $d$ è il polinomio nullo, e $f = g$.

*Parte 2.* Nella dimostrazione di esistenza $a = A$. Inoltre $A = 0$ esattamente quando $y_3 = y_1 + m(x_3 - x_1)$, cioè quando il terzo punto sta sulla retta per i primi due.
:::

La formula nella dimostrazione è una ricetta. Parte dalla retta per due punti e aggiunge una correzione che non sposta questi due punti. Il pannello (b) della @fig:par-three-points lo mostra per l'@ex:par-three-points: la retta è $y = 3 - 3x$ e la correzione è $x(x - 1)$. La somma è $3 - 3x + x^2 - x = x^2 - 4x + 3$.

::: pitfall pit:par-two-points
Due punti non fissano una parabola. Le parabole $y = x^2$ e $y = 2x^2 - x$ passano entrambe per $(0, 0)$ e $(1, 1)$. Serve un terzo punto, oppure un'altra condizione come il vertice.
:::

## Il getto d'acqua

Torniamo alla goccia d'acqua all'inizio del capitolo. Usiamo tre punti della tabella: $(0, 0.5)$, $(0.4, 1.3)$ e $(0.8, 0.5)$.

::: example ex:par-fountain
Le altezze per $t = 0$ e $t = 0.8$ sono uguali. Per la @prop:par-equal-values l'asse è $t = 0.4$, quindi il vertice è $(0.4, 1.3)$. Per la @prop:par-vertex-form,
$$ h = a(t - 0.4)^2 + 1.3. $$
Per $t = 0$: $0.16a + 1.3 = 0.5$, quindi $a = -5$. Quindi $h = -5(t - 0.4)^2 + 1.3$. Sviluppiamo: $h = -5t^2 + 4t - 0.8 + 1.3 = 0.5 + 4t - 5t^2$. È la curva dell'apertura del capitolo, e passa per tutti e nove i punti della tabella.

La goccia raggiunge la vasca quando $h = 0$:
$$ 5(t - 0.4)^2 = 1.3, \qquad (t - 0.4)^2 = 0.26, \qquad t = 0.4 \pm \sqrt{0.26}. $$
Il tempo deve essere positivo, quindi $t = 0.4 + \sqrt{0.26} = \frac{4 + \sqrt{26}}{10} \approx 0.91$ s.
:::

Il numero $-5$ non è casuale. È la metà dell'accelerazione $9.8\ \text{m}/\text{s}^2$ di un corpo che cade, arrotondata. Un corpo che si muove verso l'alto o verso il basso, soggetto solo alla gravità, ha un'altezza della forma $h = h_0 + vt - 4.9t^2$. Galileo scoprì la parabola come traiettoria di un corpo lanciato [@galilei1914]. Le note dicono di più.

::: pitfall pit:par-negative-time
L'equazione $h = 0$ ha anche la radice $t = 0.4 - \sqrt{0.26} \approx -0.11$. Questa radice non è un istante del moto: la goccia esce dall'ugello a $t = 0$. Un modello è valido solo per gli istanti in cui descrive il moto.
:::

::: check chk:par-three-points
1. Trova la parabola $y = ax^2 + bx + c$ per $(0, 1)$, $(1, 2)$ e $(-1, 6)$.
2. Esiste una parabola per $(0, 1)$, $(1, 3)$ e $(2, 5)$? Perché?
3. Una parabola ha vertice in $(2, 5)$ e passa per $(0, 1)$. Trova la sua equazione.
4. Una palla viene lanciata verso l'alto. La sua altezza è $h = 1.5 + 10t - 5t^2$ metri. Trova l'altezza massima e l'istante in cui la palla tocca terra.
:::
