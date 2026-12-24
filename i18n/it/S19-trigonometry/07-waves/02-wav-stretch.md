---
title: "Ampiezza e periodo"
source: content/S19-trigonometry/07-waves/02-wav-stretch.md
source_hash: "ec0d1683"
translator: agent
reviewed_by: ""
---

L'onda della ruota oscilla di 10 m sopra e sotto la sua linea centrale, e si ripete ogni 8 minuti. L'onda $y = \sin x$ oscilla di 1 unità e si ripete ogni $2\pi$. In questa sezione cambiamo questi due numeri con le dilatazioni di S17.

## L'ampiezza

::: definition def:wav-amplitude (Ampiezza)
Sia $f$ una funzione periodica con valore massimo $M$ e valore minimo $m$. L'**ampiezza** di $f$ è il numero $\frac{M - m}{2}$.
:::

L'ampiezza è metà del dislivello tra il punto più basso dell'onda e il punto più alto. Per il seno e il coseno, $M = 1$ e $m = -1$, quindi l'ampiezza è 1. Per la ruota, $M = 22$ e $m = 2$, quindi l'ampiezza è 10, il raggio della ruota.

Sia $A > 0$. Il grafico di $y = A\sin x$ è il grafico di $y = \sin x$ dilatato del fattore $A$ nella direzione dell'asse $y$ (@thm:tr-vertical-stretch). Ogni altezza viene moltiplicata per $A$, quindi l'onda va da $-A$ ad $A$, e la sua ampiezza è $A$. Gli zeri restano dove sono. La @fig:wav-stretch (a) mostra $y = 2\sin x$. Per $A < 0$ il grafico di $y = A\sin x$ è il grafico di $y = |A|\sin x$ riflesso rispetto all'asse $x$ (@thm:tr-mirror-x). Anch'esso va da $-|A|$ a $|A|$, quindi l'ampiezza è $|A|$.

## Il periodo

Sia $B > 0$. Il grafico di $y = \sin Bx$ è il grafico di $y = \sin x$ in cui ogni punto $(p, q)$ si sposta in $\left(\frac{p}{B}, q\right)$, per il @thm:tr-horizontal-stretch. Per $B > 1$ il grafico è compresso verso l'asse $y$, e per $B < 1$ se ne allontana. Un'onda completa del seno va da 0 a $2\pi$. Quindi un'onda completa di $y = \sin Bx$ va da 0 a $\frac{2\pi}{B}$. La @fig:wav-stretch (b) mostra $y = \sin 2x$, con due onde dove il seno ne ha una.

::: figure fig:wav-stretch {fig=s19-wav-stretch width=0.95}
(a) Il grafico di $y = 2\sin x$: l'ampiezza è 2 e il periodo è ancora $2\pi$. (b) Il grafico di $y = \sin 2x$: l'ampiezza è ancora 1 e il periodo è $\pi$. Il grafico tratteggiato è $y = \sin x$.
:::

::: theorem thm:wav-stretch (Ampiezza e periodo di $A\sin Bx$)
Siano $A \ne 0$ e $B > 0$. Le funzioni $f(x) = A\sin Bx$ e $g(x) = A\cos Bx$ sono periodiche, con periodo $\frac{2\pi}{B}$ e ampiezza $|A|$.
:::

::: proof
Diamo la dimostrazione per $f$; quella per $g$ è la stessa, con il coseno. Per prima cosa, $\frac{2\pi}{B}$ è un periodo:
$$ f\left(x + \frac{2\pi}{B}\right) = A\sin(Bx + 2\pi) = A\sin Bx = f(x) . $$
Sia ora $p > 0$ un periodo qualsiasi di $f$. Allora $A\sin(Bx + Bp) = A\sin Bx$ per ogni $x$. Dividiamo per $A$ e scriviamo $u = Bx$. Quando $x$ percorre tutti i numeri reali, lo fa anche $u$. Quindi $\sin(u + Bp) = \sin u$ per ogni $u$, e $Bp$ è un periodo del seno. Per il @thm:wav-period, $Bp \ge 2\pi$, quindi $p \ge \frac{2\pi}{B}$. Perciò $\frac{2\pi}{B}$ è il più piccolo periodo.

Per l'ampiezza, $Bx$ percorre tutti i numeri reali. Quindi per la @prop:wav-range, $\sin Bx$ assume tutti i valori da $-1$ a 1 e nessun altro. Allora $A\sin Bx$ assume tutti i valori da $-|A|$ a $|A|$. Quindi $M = |A|$, $m = -|A|$ e l'ampiezza è $\frac{M - m}{2} = |A|$.
:::

Il numero $B$ è il numero di onde complete in un intervallo di lunghezza $2\pi$. Il numero di onde in un'unità di $x$ è $\frac{B}{2\pi}$, il reciproco del periodo. In fisica questo numero è la frequenza. Se $B$ è grande, le onde sono corte e la frequenza è alta.

Se $B < 0$, scriviamo $\sin Bx = -\sin(|B| x)$, perché il seno è dispari. Quindi $y = A\sin Bx$ è $y = -A\sin|B|x$, con periodo $\frac{2\pi}{|B|}$. Per il coseno, $\cos Bx = \cos|B|x$, perché il coseno è pari.

::: example ex:wav-stretch (Leggere $A$ e $B$)
(a) $y = 3\sin\frac{x}{2}$ ha ampiezza 3 e periodo $\frac{2\pi}{1/2} = 4\pi$. Sale da 0 a 3 in $x = \pi$, scende a 0 in $x = 2\pi$, raggiunge $-3$ in $x = 3\pi$ e torna a 0 in $x = 4\pi$.

(b) $y = -2\cos 3x$ ha ampiezza 2 e periodo $\frac{2\pi}{3}$. In $x = 0$ vale $-2$, il suo valore minimo. Raggiunge il valore massimo 2 in $x = \frac{\pi}{3}$, mezzo periodo dopo.

(c) L'altezza della ruota, $h(t) = 12 + 10\sin\frac{\pi t}{4}$, ha $A = 10$ e $B = \frac{\pi}{4}$. Il suo periodo è $\frac{2\pi}{\pi/4} = 8$ minuti, come deve essere.
:::

::: example ex:wav-tone (Un suono)
Un diapason accordato sul la fa oscillare la pressione dell'aria vicino all'orecchio 440 volte al secondo. Un modello della variazione di pressione è $y = a\sin(880\pi t)$, con $t$ in secondi. Il periodo è $\frac{2\pi}{880\pi} = \frac{1}{440}$ s. Un suono più forte ha un'ampiezza $a$ maggiore, e un suono più acuto ha un periodo più breve.
:::

## Disegnare un periodo

Per disegnare $y = A\sin Bx$ con $A > 0$ e $B > 0$, trova il periodo $T = \frac{2\pi}{B}$. Dividi l'intervallo $[0, T]$ in quattro parti uguali. Nei cinque punti $0$, $\frac{T}{4}$, $\frac{T}{2}$, $\frac{3T}{4}$ e $T$ la funzione assume i valori $0$, $A$, $0$, $-A$, $0$. Unisci questi punti seguendo la forma del seno, e ripeti il pezzo ottenuto. Per $y = A\cos Bx$ i cinque valori sono $A$, $0$, $-A$, $0$, $A$.

::: example ex:wav-five (Cinque punti)
Per $y = 4\cos\frac{\pi x}{3}$, il periodo è $T = \frac{2\pi}{\pi/3} = 6$. I cinque punti sono $(0, 4)$, $(1.5, 0)$, $(3, -4)$, $(4.5, 0)$ e $(6, 4)$.
:::

::: check chk:wav-stretch
1. Indica l'ampiezza e il periodo di $y = 5\sin 4x$, di $y = -\frac12\cos\frac{x}{3}$ e di $y = 2\sin \pi x$.
2. Trova $B > 0$ in modo che $y = \sin Bx$ abbia periodo 10.
3. Una funzione periodica ha valore massimo 7 e valore minimo $-3$. Qual è la sua ampiezza?
:::
