---
title: "Traslazioni, dilatazioni e pieghe"
source: content/S24-precalculus/02-new-from-old/04-nfo-transformations.md
source_hash: "0c2f4909"
translator: agent
reviewed_by: ""
---

Una [[vertical-shift|traslazione]] o una [[vertical-stretch|dilatazione]] di un grafico è una composizione con una funzione lineare. S17 ha trattato queste trasformazioni una alla volta. Questa sezione le raccoglie in un'unica regola e poi compone con il valore assoluto.

## Una regola per quattro trasformazioni

Siano $a$, $b$, $c$ e $d$ numeri con $a \neq 0$ e $b \neq 0$, e sia
$$ g(x) = a f(b(x - c)) + d. $$
L'espressione interna $b(x - c)$ è una funzione lineare di $x$, e quella esterna $a u + d$ è una funzione lineare del valore $u = f(\cdot)$. Quindi $g$ è una catena di tre funzioni: lineare, poi $f$, poi lineare.

::: proposition prop:nfo-move (Dove va ogni punto)
Se $(u, v)$ è un punto del grafico di $f$, allora $\left(c + \frac{u}{b},\ a v + d\right)$ è un punto del grafico di $g$. Ogni punto del grafico di $g$ deriva in questo modo da un punto del grafico di $f$.
:::

::: proof
Sia $v = f(u)$ e $x = c + \frac{u}{b}$. Allora $b(x - c) = u$, quindi $g(x) = a f(u) + d = a v + d$. Viceversa, sia $(x, y)$ un punto del grafico di $g$ e poniamo $u = b(x - c)$. Allora $x = c + \frac{u}{b}$ e $y = a f(u) + d$, quindi $(x, y)$ deriva dal punto $(u, f(u))$.
:::

Leggi la regola in due parti. In orizzontale, $u \mapsto c + \frac{u}{b}$ prima dilata del fattore $\frac{1}{b}$ e poi trasla di $c$. In verticale, $v \mapsto a v + d$ prima dilata del fattore $a$ e poi trasla di $d$. Un $b$ negativo riflette il grafico rispetto all'asse $y$, e un $a$ negativo lo riflette rispetto all'asse $x$.

::: example ex:nfo-population (Una popolazione con un tetto)
Una città attiva una nuova linea di autobus. Il numero di passeggeri al giorno, $t$ settimane dopo l'attivazione, è modellato da
$$ R(t) = \frac{3000}{1 + e^{-0.5(t - 10)}}. $$
Questa è $a L(b(t - c))$ con la funzione logistica $L(x) = \frac{1}{1 + e^{-x}}$, $a = 3000$, $b = 0.5$, $c = 10$ e $d = 0$. Il punto $(0, \frac{1}{2})$ di $L$ va in $(10, 1500)$: dopo 10 settimane la linea ha metà dei suoi passeggeri finali. La dilatazione orizzontale del fattore $\frac{1}{b} = 2$ rende la crescita due volte più lenta, e la dilatazione verticale sposta il tetto da 1 a 3000. La @fig:nfo-transform mostra i due grafici.
:::

::: figure fig:nfo-transform {fig=s24-nfo-transform width=0.95}
A sinistra: la funzione logistica $y = \frac{1}{1 + e^{-x}}$, con il suo punto centrale $(0, \frac{1}{2})$ e il suo tetto $y = 1$. A destra: il modello $R(t) = \frac{3000}{1 + e^{-0.5(t - 10)}}$, con il punto centrale portato in $(10, 1500)$ e il tetto a $R = 3000$.
:::

::: example ex:nfo-wave (Un'onda)
Il grafico di $y = 2 \sin \left(3\left(x - \frac{\pi}{6}\right)\right) + 1$ è la sinusoide con $a = 2$, $b = 3$, $c = \frac{\pi}{6}$ e $d = 1$. La sua [[amplitude|ampiezza]] è 2, il suo periodo è $\frac{2\pi}{3}$, è traslata a destra di $\frac{\pi}{6}$ e la sua [[midline|linea media]] è $y = 1$. Lo zero $(0, 0)$ di $\sin$ va in $(\frac{\pi}{6}, 1)$, e il massimo $(\frac{\pi}{2}, 1)$ va in $(\frac{\pi}{6} + \frac{\pi}{6}, 3) = (\frac{\pi}{3}, 3)$.
:::

::: pitfall pit:nfo-factor-shift (Raccogli $b$ prima di leggere la traslazione)
Il grafico di $y = \sin (2x - \pi)$ è traslato di $\frac{\pi}{2}$, non di $\pi$. Scrivi prima $2x - \pi = 2\left(x - \frac{\pi}{2}\right)$, poi leggi $c = \frac{\pi}{2}$. Allo stesso modo $f(2x - 6) = f(2(x - 3))$ è traslato di 3.
:::

## Pieghe con il valore assoluto

Il [[absolute-value-function|valore assoluto]] può stare fuori o dentro una funzione, e le due posizioni danno grafici diversi.

1. $y = |f(x)|$. Dove $f(x) \ge 0$ non cambia nulla, e dove $f(x) < 0$ il valore cambia segno. Quindi le parti del grafico sotto l'asse $x$ vengono ribaltate verso l'alto.
2. $y = f(|x|)$. Per $x \ge 0$ è $f(x)$. Per $x < 0$ è $f(-x)$, il valore nel punto simmetrico. Quindi si mantiene la metà destra del grafico di $f$, e la sua immagine simmetrica rispetto all'asse $y$ sostituisce la metà sinistra.

::: proposition prop:nfo-fold (Due pieghe)
Per ogni funzione $f$, la funzione $f(|x|)$ è pari, e $|f(x)| \ge 0$ per ogni $x$ nel dominio di $f$.
:::

::: proof
$f(|-x|) = f(|x|)$, perché $|-x| = |x|$. E un valore assoluto non è mai negativo.
:::

::: example ex:nfo-abs-log (Due pieghe del logaritmo)
Il logaritmo è negativo per $0 < x < 1$. Quindi $|\ln x|$ ribalta quella parte verso l'alto: il suo grafico scende da valori grandi fino a 0 in $x = 1$, e poi segue $\ln x$. Invece $\ln |x|$ è definito per ogni $x \neq 0$, e il suo grafico è quello di $\ln x$ insieme alla sua immagine simmetrica a sinistra. La @fig:nfo-abs-log mostra entrambi. Le due pieghe hanno domini diversi: $|\ln x|$ richiede $x > 0$, mentre $\ln |x|$ richiede solo $x \neq 0$.
:::

::: figure fig:nfo-abs-log {fig=s24-nfo-abs-log width=0.95}
A sinistra: $y = |\ln x|$ ribalta verso l'alto la parte di $y = \ln x$ (tratteggiata) sotto l'asse, e ha un angolo in $(1, 0)$. A destra: $y = \ln |x|$ è definito per $x \neq 0$, e la sua metà sinistra è l'immagine simmetrica della metà destra.
:::

::: check chk:nfo-transformations
1. Descrivi come il grafico di $y = 3 (x + 1)^2 - 4$ si ottiene da quello di $y = x^2$. Dove va il vertice?
2. Trova l'ampiezza, il periodo, la traslazione e la linea media di $y = -\cos (2x + \pi) + 3$.
3. Disegna $y = |x^2 - 4|$ e $y = |x|^2 - 4$. Quale delle due è uguale a $x^2 - 4$?
4. Dove va il punto $(1, e)$ del grafico di $e^x$ sul grafico di $2e^{3x - 6}$?
:::
