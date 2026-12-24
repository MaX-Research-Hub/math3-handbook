---
title: "Onde nel mondo"
source: content/S19-trigonometry/07-waves/05-wav-models.md
source_hash: "7bd31d74"
translator: agent
reviewed_by: ""
---

L'altezza di un sedile su una ruota, la profondità dell'acqua in un porto e le ore di luce del giorno salgono e scendono in continuazione. In questa sezione le descriviamo con delle sinusoidi.

## Come costruire un modello

Per descrivere una grandezza che si ripete con la forma di un'onda:

1. scegli la variabile e la sua unità di misura, per esempio $t$ in ore dopo la mezzanotte;
2. trova il valore massimo $M$ e il valore minimo $m$, e ricava $A = \frac{M - m}{2}$ e $D = \frac{M + m}{2}$;
3. trova il periodo $T$ e ricava $B = \frac{2\pi}{T}$;
4. trova un istante in cui la grandezza è massima, e usa il coseno con questo istante come $h$; oppure trova un istante in cui attraversa la linea media salendo, e usa il seno;
5. controlla la formula in altri due punti dei dati.

Un modello descrive i dati solo in modo approssimato. Le onde reali non sono esattamente sinusoidi, e i loro periodi e le loro altezze cambiano un poco da un'onda alla successiva.

## Di nuovo la ruota

::: example ex:wav-wheel (Salire dal basso)
Sulla maggior parte delle ruote panoramiche i passeggeri salgono nel punto più basso. La nostra ruota ha il raggio di 10 m, il centro a 12 m e compie un giro in 8 minuti. Il sedile parte dal basso, a 2 m. Trova la sua altezza dopo $t$ minuti, e il tempo che passa sopra i 17 m in ogni giro.

Qui $M = 22$, $m = 2$, quindi $A = 10$ e $D = 12$, e $T = 8$ dà $B = \frac{\pi}{4}$. In $t = 0$ l'altezza è minima. La funzione $-\cos$ ha il suo valore minimo in 0, quindi
$$ h(t) = 12 - 10\cos\frac{\pi t}{4} . $$
Verifica: $h(4) = 12 - 10\cos\pi = 22$ in cima, e $h(2) = 12$ dopo un quarto di giro.

Il sedile è sopra i 17 m quando $\cos\frac{\pi t}{4} < -\frac12$. In un giro, $0 \le \frac{\pi t}{4} < 2\pi$, il coseno è minore di $-\frac12$ esattamente tra $\frac{2\pi}{3}$ e $\frac{4\pi}{3}$, per i valori del Capitolo 2 e per il grafico del coseno. Questo dà $\frac{8}{3} < t < \frac{16}{3}$. Quindi il sedile è sopra i 17 m per $\frac{8}{3}$ di minuto, cioè per un terzo di ogni giro.
:::

## La marea

In un porto di mare l'acqua sale e scende circa due volte al giorno. Da un'alta marea alla successiva passano circa 12 ore e 25 minuti. La marea segue la Luna, e la Luna torna sopra lo stesso luogo ogni giorno un po' più tardi.

::: example ex:wav-tide (Un modello della marea)
In un porto la profondità dell'acqua con l'alta marea è di 4.6 m, alle 3:00. Con la bassa marea successiva, alle 9:12, la profondità è di 0.8 m. Trova un modello, e la profondità a mezzogiorno.

Sia $t$ il tempo in ore dopo la mezzanotte. Allora $M = 4.6$ e $m = 0.8$, quindi $A = 1.9$ e $D = 2.7$. Dall'alta marea alla bassa marea passa mezzo periodo, $6.2$ ore, quindi $T = 12.4$ e $B = \frac{2\pi}{12.4}$. La profondità è massima in $t = 3$, quindi usiamo il coseno con $h = 3$:
$$ d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4} . $$
A mezzogiorno $t = 12$, e la calcolatrice dà $d(12) \approx 2.7 + 1.9 \cdot (-0.152) \approx 2.41$ m. L'acqua sta salendo: la bassa marea era alle 9:12, e la prossima alta marea è a $15.4$ ore, cioè alle 15:24. La @fig:wav-tide mostra il modello per un giorno.
:::

::: figure fig:wav-tide {fig=s19-wav-tide width=0.85}
Il modello $d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4}$ della profondità dell'acqua, con la linea media $d = 2.7$ tratteggiata.
:::

Una barca che ha bisogno di 2 m d'acqua può entrare solo finché $d(t) \ge 2$. Sul grafico questo accade dove l'onda sta sopra la retta $d = 2$. Per trovare gli orari esatti bisogna risolvere un'equazione con il coseno, che è l'argomento del Capitolo 12. Per ora possiamo leggere sul grafico degli orari approssimati.

## La luce del giorno

Lontano dall'equatore i giorni sono lunghi d'estate e corti d'inverno. La durata del giorno si ripete ogni anno, e il suo grafico nel corso dell'anno è vicino a una sinusoide con periodo di 365 giorni.

::: example ex:wav-daylight (Ore di luce)
Alla latitudine di $21^\circ$ nord, il giorno più lungo ha circa 13.3 ore di luce, attorno al 20 giugno, e il giorno più corto ne ha circa 10.7, attorno al 21 dicembre. Nei giorni degli equinozi, attorno al 21 marzo e al 23 settembre, il giorno e la notte durano circa 12 ore ciascuno.

Sia $t$ il numero del giorno nell'anno, con $t = 1$ il 1º gennaio. Allora $A = 1.3$, $D = 12$ e $B = \frac{2\pi}{365}$. Il 21 marzo, che è il giorno 80, la durata è di 12 ore e sta crescendo. Quindi il seno con $h = 80$ dà
$$ L(t) = 12 + 1.3\sin\frac{2\pi(t - 80)}{365} . $$
Raggiunge il valore massimo un quarto d'anno dopo, in $t = 80 + 91.25 \approx 171$, che è il 20 giugno. Il 15 maggio, giorno 135, il modello dà $L(135) \approx 12 + 1.3 \cdot 0.81 \approx 13.1$ ore.
:::

I numeri di questo modello sono approssimati, ma mostrano le caratteristiche principali: la durata cambia più in fretta vicino agli equinozi, dove la sinusoide attraversa la linea media, e più lentamente vicino al giorno più lungo e al giorno più corto.

::: check chk:wav-models
1. Nell'@ex:wav-tide, a che ora è la prossima bassa marea dopo le 15:24? Qual è allora la profondità?
2. Una molla muove un peso su e giù tra le altezze di 20 cm e 50 cm, e compie 3 oscillazioni complete al secondo. In $t = 0$ il peso è in alto. Scrivi la sua altezza in funzione di $t$ in secondi.
3. Nell'@ex:wav-daylight, che cosa dà il modello per il 21 dicembre, giorno 355?
:::
