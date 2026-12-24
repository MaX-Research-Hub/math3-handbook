---
title: "Su e giù"
source: content/S17-functions-and-graphs/02-moving-graphs/01-tr-up-down.md
source_hash: "b2039277"
translator: agent
reviewed_by: ""
---

Una palla viene lanciata verso l'alto da terra. Dopo $t$ secondi la sua altezza è $h(t) = 20t - 5t^2$ metri. Ora una ragazza lancia la stessa palla nello stesso modo da un balcone 15 m sopra il suolo. A ogni istante la palla si trova 15 m più in alto di prima. La sua altezza è $h(t) + 15$. Il grafico della nuova altezza è il grafico vecchio traslato verso l'alto di 15. In questa sezione lo dimostriamo per ogni funzione.

## Una forma da muovere

Per vedere che cosa fa una modifica della formula, ci serve una funzione il cui grafico abbia una forma ben definita. Usiamo la funzione $f$ con dominio $[-3, 3]$ il cui grafico è la spezzata per i quattro punti
$$ (-3, 1), \quad (-1, 3), \quad (1, 0), \quad (3, 2). $$
La @fig:tr-shape la mostra. Tra due di questi punti il grafico è un segmento. Quindi $f(-3) = 1$, $f(-2) = 2$, $f(-1) = 3$, $f(0) = 1.5$, $f(1) = 0$ e $f(3) = 2$. L'immagine è $[0, 3]$. Il grafico non ha simmetrie, così possiamo riconoscere ogni trasformazione. Useremo questa funzione $f$ in tutto il capitolo.

::: figure fig:tr-shape {fig=s17-tr-shape width=0.8}
La funzione $f$ di questo capitolo. Il suo grafico è la spezzata per $(-3, 1)$, $(-1, 3)$, $(1, 0)$ e $(3, 2)$. Il suo dominio è $[-3, 3]$ e la sua immagine è $[0, 3]$. La copia tratteggiata è il grafico di $y = f(x) + 2$, due unità più in alto.
:::

## Aggiungere un numero all'uscita

Sia $k$ un numero e sia $g(x) = f(x) + k$ per ogni $x$ nel dominio di $f$. La macchina $g$ fa funzionare la macchina $f$ e poi aggiunge $k$ all'uscita.

::: theorem thm:tr-vertical (Traslazione verticale)
Sia $f$ una funzione, $k$ un numero e $g(x) = f(x) + k$ sul dominio di $f$. Allora un punto $(a, b)$ appartiene al grafico di $f$ esattamente quando il punto $(a, b + k)$ appartiene al grafico di $g$. Quindi il grafico di $g$ è il grafico di $f$ traslato verso l'alto di $k$ quando $k > 0$, e verso il basso di $-k$ quando $k < 0$.
:::

::: proof
Le funzioni $f$ e $g$ hanno lo stesso dominio. Sia $a$ un suo elemento. Il punto $(a, b)$ appartiene al grafico di $f$ esattamente quando $b = f(a)$. Questo vale esattamente quando $b + k = f(a) + k = g(a)$, cioè quando $(a, b + k)$ appartiene al grafico di $g$. Un punto del grafico di $g$ ha prima coordinata $a$ nel dominio, quindi ogni punto del grafico di $g$ si ottiene in questo modo.
:::

Questa traslazione è una **traslazione verticale**. Ogni punto si muove lungo una retta verticale e tutti i punti si muovono della stessa distanza $|k|$. Quindi la forma del grafico non cambia. Il dominio resta lo stesso e ogni valore cresce di $k$. Quindi l'immagine di $g$ è l'immagine di $f$ con $k$ aggiunto a ogni elemento.

::: example ex:tr-shape-up
Nella @fig:tr-shape il grafico tratteggiato è $y = f(x) + 2$. Il punto $(-1, 3)$ va in $(-1, 5)$ e $(1, 0)$ va in $(1, 2)$. Il dominio è ancora $[-3, 3]$ e l'immagine è $[2, 5]$.
:::

::: example ex:tr-up-family
La @fig:tr-up mostra $y = x^2$, $y = x^2 + 3$ e $y = x^2 - 2$. Il vertice $(0, 0)$ va in $(0, 3)$ e in $(0, -2)$. L'immagine $[0, \infty)$ diventa $[3, \infty)$ e $[-2, \infty)$. Il grafico di $y = x^2 - 2$ incontra l'asse $x$ dove $x^2 = 2$, cioè in $x = \pm\sqrt2$. Il grafico di $y = x^2 + 3$ non lo incontra mai.
:::

::: figure fig:tr-up {fig=s17-tr-up width=0.8}
La parabola $y = x^2$ (tratto pieno) e le sue copie $y = x^2 + 3$ e $y = x^2 - 2$ (tratteggiate). Ogni punto si muove lungo una retta verticale della stessa distanza, quindi le copie hanno la stessa forma.
:::

## Le radici si spostano

Una traslazione verticale non sposta il dominio, ma sposta le radici. Le radici di $g(x) = f(x) + k$ sono le soluzioni di $f(x) = -k$. Quindi una traslazione verticale può creare radici e può cancellarle, come nell'@ex:tr-up-family.

::: example ex:tr-roots-shift
Per quali numeri $k$ l'equazione $x^2 - 4x + k = 0$ ha due radici? Scrivi $x^2 - 4x + k = (x - 2)^2 - 4 + k$. Il grafico di $y = x^2 - 4x$ ha vertice $(2, -4)$. Aggiungere $k$ sposta il vertice in $(2, k - 4)$. La parabola è concava verso l'alto, quindi incontra l'asse $x$ in due punti esattamente quando il vertice si trova sotto l'asse: $k - 4 < 0$, cioè $k < 4$. Anche il discriminante $16 - 4k > 0$ dà la stessa risposta.
:::

::: example ex:tr-reciprocal-up
Il grafico di $y = \frac1x + 1$ è il grafico di $y = \frac1x$ traslato verso l'alto di 1. La funzione $\frac1x$ non assume mai il valore 0, quindi $\frac1x + 1$ non assume mai il valore 1. Un valore mancante di questo tipo è comparso nell'@ex:dom-range-fraction, dove $\frac{x + 1}{x - 2}$ non assumeva il valore 1. La Sezione 5 mostra che il suo grafico è anch'esso una copia traslata di $y = \frac1x$.
:::

::: pitfall pit:tr-add-output (Aggiungere all'uscita, non all'ingresso)
La formula $f(x) + 3$ aggiunge 3 dopo che la macchina $f$ ha lavorato. La formula $f(x + 3)$ aggiunge 3 prima. Sono funzioni diverse. Per $f(x) = x^2$ e $x = 1$ si ottiene $f(1) + 3 = 4$ ma $f(1 + 3) = 16$. La Sezione 2 mostra che cosa fa $f(x + 3)$ al grafico.
:::

::: check chk:tr-up-down
1. Il grafico di $f$ passa per $(2, -1)$. Quale punto del grafico di $y = f(x) - 4$ sta sopra o sotto questo punto?
2. Descrivi il grafico di $y = \sqrt{x} + 2$ come grafico traslato. Quali sono il suo dominio e la sua immagine?
3. La funzione $f$ della @fig:tr-shape ha immagine $[0, 3]$. Trova l'immagine di $y = f(x) - 3$ e il numero delle sue radici.
4. Per quali $k$ l'equazione $x^2 + 6x + k = 0$ non ha radici? Usa una traslazione verticale.
:::
