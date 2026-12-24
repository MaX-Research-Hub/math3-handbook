---
title: "Linea media e sfasamento"
source: content/S19-trigonometry/07-waves/03-wav-shift.md
source_hash: "cf131216"
translator: agent
reviewed_by: ""
---

L'onda della ruota oscilla attorno alla retta $h = 12$, non attorno all'asse. Un'onda di marea può cominciare a salire alle 3 del mattino, non a mezzanotte. Per descrivere onde di questo tipo spostiamo il grafico di $y = A\sin Bx$ in alto o in basso, e a sinistra o a destra.

## Sinusoidi

::: definition def:wav-sinusoid (Sinusoide, linea media e sfasamento)
Siano $A \ne 0$, $B > 0$, $h$ e $D$ dei numeri. Una funzione della forma
$$ f(x) = A\sin\big(B(x - h)\big) + D $$
è una **sinusoide**. La retta $y = D$ è la sua **linea media**, e il numero $h$ è uno **sfasamento** di $f$.
:::

Il grafico della sinusoide è il grafico di $y = A\sin Bx$ spostato di $h$ verso destra e di $D$ verso l'alto, per il @thm:tr-combined. Quando $h < 0$ lo spostamento è verso sinistra, e quando $D < 0$ è verso il basso. Gli spostamenti non cambiano la forma dell'onda, quindi non cambiano né il periodo né l'ampiezza.

::: theorem thm:wav-sinusoid (Gli elementi di una sinusoide)
Sia $f(x) = A\sin\big(B(x - h)\big) + D$ con $A \ne 0$ e $B > 0$. Allora:

(a) $f$ è periodica con periodo $\frac{2\pi}{B}$;

(b) il valore massimo di $f$ è $D + |A|$ e il valore minimo è $D - |A|$, quindi l'ampiezza è $|A|$;

(c) la linea media $y = D$ sta a metà tra il valore massimo e il valore minimo;

(d) se $A > 0$, il grafico attraversa la linea media verso l'alto in $x = h$, e un'onda completa va da $h$ a $h + \frac{2\pi}{B}$.
:::

::: proof
Sia $g(x) = A\sin Bx$, così che $f(x) = g(x - h) + D$. Per (a), un numero $p > 0$ è un periodo di $f$ esattamente quando $g(x - h + p) = g(x - h)$ per ogni $x$. Poiché $x - h$ percorre tutti i numeri reali, questo dice che $p$ è un periodo di $g$. Quindi $f$ e $g$ hanno gli stessi periodi, e il @thm:wav-stretch dà il più piccolo.

Per (b), i valori di $g$ riempiono $[-|A|, |A|]$ per il @thm:wav-stretch. Sommando $D$, ogni valore si sposta verso l'alto di $D$. Ne segue la parte (c): $\frac{(D + |A|) + (D - |A|)}{2} = D$. Per (d), $f(h) = A\sin 0 + D = D$. Per $h < x < h + \frac{\pi}{B}$, il numero $B(x - h)$ è compreso tra 0 e $\pi$. Quindi $\sin B(x - h) > 0$, e $f(x) > D$ quando $A > 0$. Il grafico è sulla linea media in $h$ e al di sopra di essa subito a destra di $h$.
:::

Lo sfasamento non è unico. I numeri $h$ e $h + \frac{2\pi}{B}$ danno la stessa funzione, perché $\sin$ ha periodo $2\pi$. Di solito scegliamo lo sfasamento con il più piccolo valore assoluto $|h|$.

Anche un'onda scritta con il coseno è una sinusoide. Per la @prop:rad-symmetry (e), $\cos u = \sin\left(u + \frac{\pi}{2}\right)$, quindi
$$ A\cos\big(B(x - h)\big) + D = A\sin\left(B\left(x - h + \frac{\pi}{2B}\right)\right) + D . $$
Questa sinusoide ha sfasamento $h - \frac{\pi}{2B}$. In pratica scriviamo un'onda con il seno o con il coseno, a seconda di quale dà lo $h$ più semplice.

::: example ex:wav-shift (Leggere una sinusoide)
Disegna $y = 3\sin\left(2x - \frac{\pi}{3}\right) + 1$.

Raccogli il fattore 2 nella parentesi: $2x - \frac{\pi}{3} = 2\left(x - \frac{\pi}{6}\right)$. Quindi $A = 3$, $B = 2$, $h = \frac{\pi}{6}$ e $D = 1$. Il periodo è $\pi$, l'ampiezza è 3, la linea media è $y = 1$, il valore massimo è 4 e il valore minimo è $-2$. Un'onda comincia in $x = \frac{\pi}{6}$ sulla linea media, salendo. Un quarto di periodo dopo, in $x = \frac{\pi}{6} + \frac{\pi}{4} = \frac{5\pi}{12}$, raggiunge 4. La @fig:wav-shift mostra il grafico.
:::

::: figure fig:wav-shift {fig=s19-wav-shift width=0.6}
Il grafico di $y = 3\sin\big(2\left(x - \frac{\pi}{6}\right)\big) + 1$, con la linea media $y = 1$ tratteggiata e l'ampiezza 3 indicata. I punti segnano l'inizio di due onde, in $\frac{\pi}{6}$ e in $\frac{7\pi}{6}$.
:::

::: pitfall pit:wav-phase (Prima raccogli il fattore)
Il grafico di $y = \sin\left(2x - \frac{\pi}{3}\right)$ non è il grafico di $y = \sin 2x$ spostato di $\frac{\pi}{3}$ verso destra. Lo spostamento è $\frac{\pi}{6}$, perché $\sin\left(2x - \frac{\pi}{3}\right) = \sin\big(2\left(x - \frac{\pi}{6}\right)\big)$. In generale $\sin(Bx - c)$ ha sfasamento $\frac{c}{B}$. Controlla in un punto: l'onda comincia dove $Bx - c = 0$.
:::

## Una formula da un grafico

Supponiamo che un'onda abbia la forma del seno, e di poter leggere sul suo grafico il valore massimo $M$, il valore minimo $m$ e il periodo $T$. Allora si ottiene una formula $y = A\sin\big(B(x - h)\big) + D$ con $A > 0$ in quattro passi.

1. L'ampiezza è $A = \frac{M - m}{2}$.
2. La linea media è $y = D$ con $D = \frac{M + m}{2}$.
3. Il periodo dà $B = \frac{2\pi}{T}$.
4. Per $h$, prendi un punto in cui il grafico attraversa la linea media salendo. Si trova un quarto di periodo prima di un punto di massimo.

::: example ex:wav-from-graph (Un'onda da due punti)
Un'onda con la forma del seno ha un punto di massimo in $(1, 5)$, e il punto di minimo successivo è $(4, -1)$. Trova una formula.

L'ampiezza è $A = \frac{5 - (-1)}{2} = 3$ e la linea media è $D = \frac{5 + (-1)}{2} = 2$. Da un punto di massimo al punto di minimo successivo passa mezzo periodo, quindi $T = 2 \cdot 3 = 6$ e $B = \frac{2\pi}{6} = \frac{\pi}{3}$. L'onda attraversa la linea media salendo un quarto di periodo prima della cima, in $h = 1 - \frac{6}{4} = -\frac12$. Quindi
$$ y = 3\sin\left(\frac{\pi}{3}\left(x + \frac12\right)\right) + 2 . $$
Verifica: in $x = 1$ la parentesi vale $\frac{\pi}{3} \cdot \frac32 = \frac{\pi}{2}$ e $y = 3 + 2 = 5$. In $x = 4$ vale $\frac{3\pi}{2}$ e $y = -3 + 2 = -1$. Con il coseno la formula è più breve, $y = 3\cos\left(\frac{\pi}{3}(x - 1)\right) + 2$, perché il coseno comincia dal suo punto di massimo.
:::

::: check chk:wav-shift
1. Indica l'ampiezza, il periodo, la linea media e uno sfasamento di $y = 2\sin\left(3x + \frac{\pi}{2}\right) - 4$.
2. Quali sono il valore massimo e il valore minimo di $y = 5 - 3\cos 2x$?
3. Un'onda ha un punto di minimo in $(0, 1)$ e il punto di massimo successivo in $(5, 9)$. Scrivi una formula con il coseno.
:::
