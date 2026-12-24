---
title: L'arcoseno
source: content/S19-trigonometry/11-inverse-trig/01-atr-arcsine.md
source_hash: "d86f75e4"
translator: agent
reviewed_by: ""
---

Il seno non è una funzione iniettiva: molti angoli hanno lo stesso seno. Per il criterio della retta orizzontale di S17 (@thm:finv-horizontal-line), non ha inversa su tutto $\mathbb{R}$. Facciamo quello che abbiamo fatto in S17 con $x^2$ (@prop:finv-quadratic): teniamo solo una parte del dominio su cui la funzione è iniettiva.

## Una parte del dominio

Vogliamo una parte che sia un intervallo, che contenga gli angoli piccoli positivi e sulla quale il seno assuma ogni valore da $-1$ a 1 una sola volta. L'intervallo $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ va bene. Su di esso il seno cresce da $-1$ a 1 (@prop:wav-increasing), come mostra la parte colorata della @fig:atr-opening. Quindi ogni numero $y$ in $[-1, 1]$ è il seno di un solo angolo di questo intervallo.

::: definition def:atr-arcsine (Arcoseno)
Sia $y$ un numero con $-1 \le y \le 1$. L'**arcoseno** di $y$, scritto $\arcsin y$, è l'angolo $x$ con
$$ -\frac{\pi}{2} \le x \le \frac{\pi}{2} \qquad \text{e} \qquad \sin x = y . $$
La funzione $\arcsin$ ha dominio $[-1, 1]$ e immagine $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. È l'inversa del seno ristretto a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$.
:::

L'equazione $\sin x = y$ ha infinite soluzioni, e $\arcsin y$ è una di queste. È il **valore principale**: la soluzione che scegliamo con una regola fissa, qui la regola di prendere la soluzione in $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Il Capitolo 12 trova tutte le altre soluzioni a partire dal valore principale.

::: example ex:atr-values (Valori esatti)
$\arcsin\frac12 = \frac{\pi}{6}$, poiché $\sin\frac{\pi}{6} = \frac12$ e $\frac{\pi}{6}$ appartiene a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Anche l'angolo $\frac{5\pi}{6}$ ha seno $\frac12$, ma non appartiene all'intervallo.

$\arcsin\left(-\frac{\sqrt2}{2}\right) = -\frac{\pi}{4}$, poiché $\sin\left(-\frac{\pi}{4}\right) = -\frac{\sqrt2}{2}$. La risposta è negativa. L'angolo $\frac{5\pi}{4}$ ha lo stesso seno, ma non appartiene all'intervallo.

$\arcsin 1 = \frac{\pi}{2}$, $\arcsin 0 = 0$ e $\arcsin(-1) = -\frac{\pi}{2}$. Il numero $\arcsin 2$ non esiste, poiché nessun seno è maggiore di 1.
:::

## Il tasto della calcolatrice

Sulla maggior parte delle calcolatrici il tasto dell'arcoseno ha l'etichetta $\sin^{-1}$. Qui l'esponente $-1$ indica la funzione inversa, non una potenza. In questo libro scriviamo $\arcsin$, e leggiamo l'etichetta $\sin^{-1}$ solo sui tasti della calcolatrice.

::: example ex:atr-calculator (La scala)
Per la scala dell'introduzione, $\arcsin 0.8 \approx 0.9273$ in radianti, oppure $53.13^\circ$ in gradi. Imposta prima la modalità della calcolatrice. La risposta della calcolatrice è sempre compresa tra $-90^\circ$ e $90^\circ$, o tra $-\frac{\pi}{2}$ e $\frac{\pi}{2}$ in radianti.
:::

::: pitfall pit:atr-reciprocal (Un'inversa non è un reciproco)
La funzione $\arcsin$ non è $\frac{1}{\sin}$. Verifica con un numero: $\arcsin 1 = \frac{\pi}{2} \approx 1.57$, ma $\frac{1}{\sin 1} \approx 1.19$. L'esponente in $\sin^2 x$ è una potenza, quindi $\sin^{-1} x$ sembra $(\sin x)^{-1}$. È il motivo per cui il libro scrive $\arcsin x$.
:::

## Il grafico

Per il @thm:finv-mirror, il grafico di un'inversa è l'immagine simmetrica del grafico della funzione rispetto alla retta $y = x$. La @fig:atr-arcsine mostra i due grafici.

::: figure fig:atr-arcsine {fig=s19-atr-arcsine width=0.6}
Il grafico del seno su $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ e la sua immagine simmetrica rispetto alla retta tratteggiata $y = x$, il grafico di $\arcsin$. L'arcoseno cresce da $-\frac{\pi}{2}$ in $x = -1$ a $\frac{\pi}{2}$ in $x = 1$.
:::

Il grafico dell'arcoseno è simmetrico rispetto all'origine. Questa è la regola successiva.

::: proposition prop:atr-arcsine-odd (L'arcoseno è dispari)
Per ogni $y$ in $[-1, 1]$, $\arcsin(-y) = -\arcsin y$.
:::

::: proof
Sia $x = \arcsin y$. Allora anche $-x$ appartiene a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, e $\sin(-x) = -\sin x = -y$. Quindi $-x$ è l'angolo della definizione per $-y$, e $\arcsin(-y) = -x$.
:::

## Le regole di cancellazione

Per la @prop:finv-cancel, una funzione e la sua inversa si annullano a vicenda. Per l'arcoseno:
$$ \sin(\arcsin y) = y \quad \text{per } -1 \le y \le 1 , \qquad \arcsin(\sin x) = x \quad \text{per } -\frac{\pi}{2} \le x \le \frac{\pi}{2} . $$ {#eq:atr-cancel}
La prima regola vale per ogni $y$ per cui esiste $\arcsin y$. La seconda regola vale solo sul dominio ristretto.

::: example ex:atr-outside (Fuori dall'intervallo)
Calcola $\arcsin\left(\sin\frac{5\pi}{6}\right)$.

L'angolo $\frac{5\pi}{6}$ non appartiene a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, quindi la risposta non è $\frac{5\pi}{6}$. Abbiamo $\sin\frac{5\pi}{6} = \frac12$, e $\arcsin\frac12 = \frac{\pi}{6}$. Quindi $\arcsin\left(\sin\frac{5\pi}{6}\right) = \frac{\pi}{6}$.
:::

::: pitfall pit:atr-cancel (L'arcoseno non sempre annulla il seno)
La regola $\arcsin(\sin x) = x$ vale solo per $x$ in $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Per altri valori di $x$, il valore $\arcsin(\sin x)$ è l'angolo in questo intervallo con lo stesso seno di $x$.
:::

::: check chk:atr-arcsine
1. Calcola $\arcsin\frac{\sqrt3}{2}$, $\arcsin\left(-\frac12\right)$ e $\arcsin\left(-1\right)$.
2. Calcola $\sin\left(\arcsin 0.3\right)$ e $\arcsin\left(\sin\frac{2\pi}{3}\right)$.
3. Usa una calcolatrice per trovare $\arcsin 0.25$ in gradi e in radianti.
:::
