---
title: Quanto in alto arriva una palla?
source: content/S15-polynomials-and-quadratic-equations/10-max-min/03-mm-throws.md
source_hash: "30896693"
translator: agent
reviewed_by: ""
---

Una palla lanciata verticalmente verso l'alto rallenta, si ferma per un istante in cima e ricade. Vicino alla superficie della Terra, la sua altezza dopo $t$ secondi è approssimativamente
$$ h(t) = h_0 + vt - 5t^2 \ \text{metri}. $$
Qui $h_0$ è l'altezza alla quale la palla lascia la mano, in metri, e $v$ è la sua velocità verso l'alto in quel momento, in metri al secondo. Il numero $5$ è la metà dell'accelerazione di un corpo che cade, circa $10\ \text{m}/\text{s}^2$, e il modello non tiene conto dell'aria. Nel Capitolo 9 abbiamo incontrato lo stesso modello per il getto d'acqua della fontana.

## Il punto più alto

::: proposition prop:mm-throw (Il punto più alto di un lancio)
Sia $v > 0$ e sia $h(t) = h_0 + vt - 5t^2$.

1. L'altezza massima è $h_0 + \frac{v^2}{20}$, all'istante $t = \frac{v}{10}$.
2. Per ogni $s$, le altezze negli istanti $\frac{v}{10} - s$ e $\frac{v}{10} + s$ sono uguali.
:::

::: proof
Qui $a = -5 < 0$ e il vertice si trova in $t = -\frac{v}{2 \cdot (-5)} = \frac{v}{10}$. Per il @thm:mm-quadratic-extreme l'altezza massima è
$$ h\left(\frac{v}{10}\right) = h_0 + \frac{v^2}{10} - \frac{5v^2}{100} = h_0 + \frac{v^2}{20}. $$
Per la parte 2, scrivi $h$ in forma del vertice: $h(t) = -5\left(t - \frac{v}{10}\right)^2 + h_0 + \frac{v^2}{20}$. Per $t = \frac{v}{10} \pm s$ il quadrato vale $s^2$ in entrambi i casi, quindi le due altezze sono uguali.
:::

La parte 2 dice che la palla impiega lo stesso tempo a salire da una data altezza fino alla cima e a scendere dalla cima fino alla stessa altezza.

::: example ex:mm-throw
Una palla lascia la mano all'altezza di 1.5 m con velocità 20 m/s verso l'alto. Allora $h(t) = 1.5 + 20t - 5t^2$ (@fig:mm-ball).

La cima: $t = \frac{20}{10} = 2$ s e $h = 1.5 + \frac{400}{20} = 21.5$ m.

Di nuovo all'altezza della mano: per la parte 2, a $t = 4$ s, poiché $0$ dista 2 s dalla cima.

A terra: $1.5 + 20t - 5t^2 = 0$, cioè $5t^2 - 20t - 1.5 = 0$. La forma del vertice dà $5(t - 2)^2 = 21.5$, quindi $(t - 2)^2 = 4.3$. L'istante viene dopo il lancio, quindi $t = 2 + \sqrt{4.3} \approx 4.07$ s.
:::

::: figure fig:mm-ball {fig=s15-mm-ball width=0.8}
L'altezza $h = 1.5 + 20t - 5t^2$ della palla in funzione del tempo. Il vertice è $(2, 21.5)$. La palla si trova all'altezza della mano, 1.5 m, a $t = 0$ e $t = 4$, e a terra per $t = 4.07$ s circa.
:::

::: pitfall pit:mm-graph-not-path
La @fig:mm-ball non è un disegno del percorso della palla. La palla si muove verticalmente su un'unica retta. La parabola è il grafico dell'altezza in funzione del tempo.
:::

## Velocità e altezza

L'altezza massima sopra la mano è $\frac{v^2}{20}$. Cresce con il quadrato della velocità.

::: example ex:mm-speed
(a) Con che velocità deve lasciare la mano una palla per salire 5 m sopra di essa? Serve $\frac{v^2}{20} = 5$, quindi $v^2 = 100$ e $v = 10$ m/s.

(b) Con il doppio di questa velocità, 20 m/s, la palla sale $\frac{400}{20} = 20$ m sopra la mano. Il doppio della velocità dà quattro volte l'altezza.
:::

::: example ex:mm-time-above
Per quanto tempo la palla dell'@ex:mm-throw sta sopra i 16.5 m?

Risolvi $1.5 + 20t - 5t^2 = 16.5$: $5t^2 - 20t + 15 = 0$, cioè $t^2 - 4t + 3 = 0$, con radici $1$ e $3$. Tra questi due istanti la palla sta sopra i 16.5 m, perché la parabola ha la concavità rivolta verso il basso. Quindi ci sta per $3 - 1 = 2$ s. I due istanti sono simmetrici rispetto alla cima, $t = 2$, come dice la parte 2 della @prop:mm-throw.
:::

::: pitfall pit:mm-negative-time
L'equazione $h(t) = 0$ nell'@ex:mm-throw ha anche la radice $2 - \sqrt{4.3} \approx -0.07$. Non è un istante del volo, perché il volo comincia a $t = 0$. Controlla sempre i valori ammissibili.
:::

::: check chk:mm-throws
1. Un sasso viene lanciato verso l'alto da terra con velocità 15 m/s. Trova la sua altezza massima e l'istante in cui ricade a terra.
2. Una palla raggiunge l'altezza massima di 45 m sopra la mano. Con che velocità ha lasciato la mano?
3. La palla dell'@ex:mm-throw si trova all'altezza di 16.5 m a $t = 1$. Quando ci si trova di nuovo? Rispondi senza fare calcoli.
:::
