---
title: "Proprietà di r"
source: content/S22-statistics/06-correlation/03-crr-properties.md
source_hash: "e1b1ca96"
translator: agent
reviewed_by: ""
---

Gli esempi finora hanno dato $r = 0.9$ e $r = 0.966$, entrambi minori di 1. Ora dimostriamo che $r$ è sempre compreso tra $-1$ e 1, e che gli estremi corrispondono a punti su una retta. Poi mostriamo che $r$ non dipende dalle unità di misura.

## L'intervallo di r

::: theorem thm:crr-range (r è compreso tra -1 e 1)
Per coppie con $\sigma_x > 0$ e $\sigma_y > 0$,
$$ -1 \le r \le 1 . $$
:::

::: proof
Scriviamo $u_i = z_{x,i}$ e $v_i = z_{y,i}$. Per la @prop:zsc-mean-sd, ogni lista di punteggi z ha media 0 e deviazione standard 1. Quindi la media dei loro quadrati è 1:
$$ \sum_{i=1}^{n} u_i^2 = n , \qquad \sum_{i=1}^{n} v_i^2 = n . $$
Per la definizione di $r$, $\sum u_i v_i = nr$.

Una somma di quadrati non è mai negativa. Sviluppiamo i quadrati e usiamo la @prop:sig-add e la @prop:sig-factor:
$$ 0 \le \sum_{i=1}^{n} (u_i + v_i)^2 = \sum u_i^2 + 2\sum u_i v_i + \sum v_i^2 = n + 2nr + n = 2n(1 + r) . $$
Quindi $1 + r \ge 0$, cioè $r \ge -1$. Allo stesso modo,
$$ 0 \le \sum_{i=1}^{n} (u_i - v_i)^2 = n - 2nr + n = 2n(1 - r) , $$
quindi $r \le 1$.
:::

La dimostrazione dice più dei due limiti. La media dei quadrati delle differenze dei punteggi z è $\frac{1}{n} \sum (u_i - v_i)^2 = 2(1 - r)$. Quando $r$ è vicino a 1, ogni punto ha due punteggi z vicini tra loro. Quando $r$ è vicino a $-1$, le somme $u_i + v_i$ sono vicine a 0.

## Gli estremi: punti su una retta

::: theorem thm:crr-line (r = 1 oppure r = -1 esattamente per punti su una retta)
Consideriamo coppie con $\sigma_x > 0$ e $\sigma_y > 0$.

1. $r = 1$ esattamente quando tutti i punti stanno su una retta con pendenza positiva.
2. $r = -1$ esattamente quando tutti i punti stanno su una retta con pendenza negativa.
:::

::: proof
1. Supponiamo $r = 1$. Per la dimostrazione del @thm:crr-range, $\sum (u_i - v_i)^2 = 2n(1 - r) = 0$. Una somma di quadrati è 0 solo quando ogni quadrato è 0, quindi $v_i = u_i$ per ogni $i$. Cioè,
$$ \frac{y_i - \bar{y}}{\sigma_y} = \frac{x_i - \bar{x}}{\sigma_x} , \qquad y_i = \bar{y} + \frac{\sigma_y}{\sigma_x} (x_i - \bar{x}) . $$
Quindi ogni punto $(x_i, y_i)$ sta sulla retta $y = \bar{y} + \frac{\sigma_y}{\sigma_x}(x - \bar{x})$, con pendenza positiva $\frac{\sigma_y}{\sigma_x}$.

Ora supponiamo che ogni punto stia su una retta $y = ax + b$ con $a > 0$. Allora $y_i = a x_i + b$ per ogni $i$. Per la @prop:zsc-change, il punteggio z di $y_i$ è il punteggio z di $x_i$, quindi $v_i = u_i$. Allora $r = \frac{1}{n} \sum u_i^2 = 1$ per la @prop:zsc-mean-sd.

2. La stessa dimostrazione con $\sum (u_i + v_i)^2 = 2n(1 + r)$ dà $v_i = -u_i$ e la retta $y = \bar{y} - \frac{\sigma_y}{\sigma_x}(x - \bar{x})$. Viceversa, una retta con $a < 0$ dà $v_i = -u_i$ per la @prop:zsc-change, e quindi $r = -1$.
:::

I punti su una retta orizzontale hanno $\sigma_y = 0$, quindi per loro $r$ non esiste. Tra gli estremi, un valore di $r$ vicino a 1 o vicino a $-1$ indica che i punti sono vicini a una retta, come nel pannello (d) della @fig:crr-strength.

::: pitfall pit:crr-percent (r non è una percentuale di punti)
Il valore $r = 0.5$ non significa che metà dei punti sta su una retta, né che l'associazione sia «forte la metà» di quella con $r = 1$. Confronta i pannelli della @fig:crr-strength: la nuvola con $r = 0.5$ è larga, mentre quella con $r = 0.95$ è stretta. Il Capitolo 7 dà un'interpretazione migliore di $r$ attraverso $r^2$.
:::

## Cambi di unità

Un negozio in un altro paese può registrare la temperatura in gradi Fahrenheit e le vendite in centinaia di bibite. Il grafico ha nuove scale, ma i punti mantengono le loro posizioni relative. La correlazione non dovrebbe cambiare, e infatti non cambia.

::: proposition prop:crr-units (r dopo cambi di unità)
Siano $a \ne 0$, $b$, $c \ne 0$ e $d$ numeri, e siano $x_i' = a x_i + b$ e $y_i' = c y_i + d$. Se $a$ e $c$ hanno lo stesso segno, le nuove coppie $(x_i', y_i')$ hanno lo stesso coefficiente di correlazione $r$ delle coppie originali. Se $a$ e $c$ hanno segni opposti, il nuovo coefficiente di correlazione è $-r$.
:::

::: proof
Per la @prop:zsc-change, il punteggio z di $x_i'$ è $\frac{a}{|a|} z_{x,i}$, e il punteggio z di $y_i'$ è $\frac{c}{|c|} z_{y,i}$. Ogni prodotto di punteggi z si moltiplica per il fattore $\frac{a}{|a|} \cdot \frac{c}{|c|}$, che è 1 quando $a$ e $c$ hanno lo stesso segno e $-1$ altrimenti. Per la @prop:sig-factor, la media dei prodotti si moltiplica per lo stesso fattore.
:::

::: example ex:crr-units (Le bibite in altre unità)
In gradi Fahrenheit, $x' = 1.8x + 32$. In centinaia di bibite, $y' = \frac{1}{100} y$. Entrambi i fattori sono positivi, quindi i 12 giorni hanno ancora $r = 0.966$. Se invece contiamo i gradi che mancano a 40, cioè $x' = 40 - x$, il fattore è $-1$ e $r$ diventa $-0.966$.
:::

## Scambio dei ruoli

::: proposition prop:crr-swap (r non dipende dall'ordine di x e y)
Le coppie $(x_i, y_i)$ e le coppie invertite $(y_i, x_i)$ hanno lo stesso coefficiente di correlazione.
:::

::: proof
Scambiare le due variabili scambia i due fattori in ogni prodotto $z_{x,i} z_{y,i}$. Un prodotto non dipende dall'ordine dei suoi fattori, quindi la media dei prodotti resta invariata.
:::

Quindi $r$ misura l'associazione, non una previsione in una direzione. Il Capitolo 7 mostra che la retta migliore per prevedere $y$ da $x$ non è la retta migliore per prevedere $x$ da $y$, anche se entrambe usano lo stesso $r$.

::: pitfall pit:crr-slope (r non è la pendenza)
La correlazione non dà la pendenza della nuvola. Per le bibite, $r = 0.966$, ma la retta di tendenza sale di circa 7.2 bibite per ogni grado. In centinaia di bibite, sale di 0.072, e $r$ è ancora 0.966. Una nuvola poco inclinata può avere $r$ vicino a 1, e una nuvola ripida può avere un $r$ piccolo. Il Capitolo 7 dimostra che la pendenza della retta migliore è $r \frac{\sigma_y}{\sigma_x}$.
:::

::: check chk:crr-properties
Le altezze $x$ (in cm) e le masse $y$ (in kg) di una classe hanno $r = 0.6$. Quanto vale $r$ in ogni caso? (a) Le altezze sono in metri e le masse in grammi. (b) Le altezze sono in centimetri e ogni massa è sostituita da $100 - y$. (c) Le masse sono sull'asse orizzontale e le altezze su quello verticale.
:::
