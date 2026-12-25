---
title: "Quozienti"
source: content/S24-precalculus/02-new-from-old/02-nfo-quotients.md
source_hash: "236e75ee"
translator: agent
reviewed_by: ""
---

Quando si divide una funzione per un'altra succede una cosa nuova: il grafico può spezzarsi dove il denominatore è 0. In questa sezione vediamo che cosa succede in quei punti.

## Dove il denominatore è zero

::: definition def:nfo-quotient (Quoziente)
Il **quoziente di due funzioni** $\frac{f}{g}$ è la funzione
$$ \left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)}. $$
È definita nei numeri $x$ che appartengono ai domini di $f$ e di $g$ e soddisfano $g(x) \neq 0$.
:::

Sia $a$ uno zero di $g$. Vicino ad $a$ il denominatore $g(x)$ è piccolo. Quello che fa il quoziente dipende allora dal numeratore.

1. Se $f(a) \neq 0$, il numeratore resta vicino a $f(a)$ mentre il denominatore si fa piccolo. Il quoziente cresce in valore assoluto senza limite e il grafico ha un'[[vertical-asymptote|asintoto verticale]] $x = a$.
2. Se anche $f(a) = 0$, numeratore e denominatore si fanno piccoli insieme e il quoziente può avvicinarsi a un numero. Allora il grafico ha un [[hole-of-graph|buco]] in $x = a$.

Per i polinomi il secondo caso si risolve con il teorema del fattore di S17.

::: proposition prop:nfo-hole (Semplificazione di un fattore comune)
Siano $p$ e $q$ polinomi tali che $p(a) = q(a) = 0$. Allora $p(x) = (x - a) p_1(x)$ e $q(x) = (x - a) q_1(x)$ per opportuni polinomi $p_1$ e $q_1$, e
$$ \frac{p(x)}{q(x)} = \frac{p_1(x)}{q_1(x)} \quad \text{per ogni } x \neq a \text{ con } q_1(x) \neq 0. $$
Se $q_1(a) \neq 0$, il grafico di $\frac{p}{q}$ è il grafico di $\frac{p_1}{q_1}$ privato del singolo punto in $x = a$.
:::

::: proof
Per il [[factor-theorem|teorema del fattore]], $x - a$ divide $p(x)$ e $q(x)$, e questo dà $p_1$ e $q_1$. Per $x \neq a$ il fattore $x - a$ non è 0 e lo si può semplificare. Le due funzioni coincidono in ogni $x \neq a$, e solo $\frac{p_1}{q_1}$ è definita in $a$.
:::

::: example ex:nfo-hole (Una retta con un buco)
Il quoziente $\frac{x^2 - 1}{x - 1}$ non è definito in $x = 1$. Per $x \neq 1$,
$$ \frac{x^2 - 1}{x - 1} = \frac{(x - 1)(x + 1)}{x - 1} = x + 1. $$
Quindi il suo grafico è la retta $y = x + 1$ priva del punto $(1, 2)$, come nella @fig:nfo-hole. Una tabella mostra i valori vicino a 1: per $x = 0.99$ il quoziente è $1.99$ e per $x = 1.001$ è $2.001$.
:::

::: figure fig:nfo-hole {fig=s24-nfo-hole width=0.7}
Il grafico di $y = \frac{x^2 - 1}{x - 1}$ è la retta $y = x + 1$ con un buco in $(1, 2)$, rappresentato con un cerchio vuoto.
:::

::: example ex:nfo-hole-asymptote (Un buco e un asintoto)
Sia $r(x) = \frac{x^2 - 4}{x^2 - x - 2}$. Il denominatore è $(x - 2)(x + 1)$, quindi $r$ non è definita in 2 e in $-1$. Il numeratore è $(x - 2)(x + 2)$. Per $x \neq 2$ si semplifica e si ottiene $\frac{x + 2}{x + 1}$. In $x = 2$ questa frazione vale $\frac{4}{3}$, quindi il grafico di $r$ ha un buco in $(2, \frac{4}{3})$. In $x = -1$ il numeratore $x + 2$ vale 1, non 0, quindi la retta $x = -1$ è un asintoto verticale.
:::

## Segni di un quoziente

Un quoziente cambia segno solo dove cambia segno il suo numeratore o il suo denominatore. Quindi un [[sign-chart|diagramma dei segni]] con gli zeri di entrambi dà il segno ovunque.

::: example ex:nfo-sign (Il segno di $\frac{x - 1}{x^2 - 4}$)
Sia $q(x) = \frac{x - 1}{x^2 - 4} = \frac{x - 1}{(x - 2)(x + 2)}$. Il numeratore è 0 in 1 e il denominatore è 0 in $-2$ e 2. Questi tre numeri dividono la retta in quattro intervalli. Si contano i fattori negativi in ciascuno:
$$ \begin{array}{c|cccc} & x < -2 & -2 < x < 1 & 1 < x < 2 & x > 2 \\ \hline x - 1 & - & - & + & + \\ x + 2 & - & + & + & + \\ x - 2 & - & - & - & + \\ \hline q(x) & - & + & - & + \end{array} $$
Il grafico nella @fig:nfo-quotient-sign segue questo diagramma. Ha asintoti verticali in $x = \pm 2$, uno zero in 1 e si avvicina all'asse $x$ lontano dall'origine, perché il denominatore ha grado maggiore.
:::

::: figure fig:nfo-quotient-sign {fig=s24-nfo-quotient-sign width=0.85}
Il grafico di $y = \frac{x - 1}{x^2 - 4}$ con i suoi asintoti verticali $x = -2$ e $x = 2$ (tratteggiati) e il suo zero in $x = 1$. I segni sotto l'asse derivano dal diagramma dei tre fattori.
:::

Anche la tangente è un quoziente: $\tan x = \frac{\sin x}{\cos x}$. Il suo denominatore è 0 nei multipli dispari di $\frac{\pi}{2}$, e lì il numeratore è $\pm 1$. Quindi il grafico di $\tan x$ ha un asintoto verticale in ciascuno di questi numeri, come mostrato in S19.

## Il quoziente $\frac{\sin x}{x}$

In $x = 0$ sia il numeratore sia il denominatore di $\frac{\sin x}{x}$ valgono 0. Il teorema del fattore non si applica, perché $\sin x$ non è un polinomio. Che cosa succede allora vicino a 0? Una tabella, in radianti, suggerisce una risposta:
$$ \begin{array}{c|ccccc} x & 1 & 0.5 & 0.1 & 0.01 & 0.001 \\ \hline \frac{\sin x}{x} & 0.8415 & 0.9589 & 0.99833 & 0.9999833 & 0.999999833 \end{array} $$
I valori si avvicinano a 1. La funzione è pari, quindi lo stesso vale per $x$ negativo. Questa è l'[[small-angle-approximation|approssimazione per angoli piccoli]] $\sin x \approx x$ di S19. La circonferenza goniometrica la dimostra.

::: theorem thm:nfo-sinc (Un confronto per $\frac{\sin x}{x}$)
Per $0 < |x| < \frac{\pi}{2}$,
$$ \cos x < \frac{\sin x}{x} < 1. $$
:::

::: proof
Tutti e tre i membri sono funzioni pari di $x$, quindi basta prendere $0 < x < \frac{\pi}{2}$. Disegna la circonferenza goniometrica con centro $O$, il punto $A = (1, 0)$, il punto $P = (\cos x, \sin x)$ corrispondente all'angolo $x$ e il punto $T = (1, \tan x)$ dove la retta $OP$ incontra la retta verticale per $A$. Il triangolo $OAP$ è contenuto nel settore $OAP$, e il settore è contenuto nel triangolo $OAT$. Le tre aree sono $\frac{1}{2} \sin x$, $\frac{1}{2} x$ e $\frac{1}{2} \tan x$, perché un settore di angolo $x$ in una circonferenza di raggio 1 ha area $\frac{x}{2}$. Quindi
$$ \sin x < x < \frac{\sin x}{\cos x}. $$
La prima disuguaglianza dà $\frac{\sin x}{x} < 1$. Moltiplichiamo la seconda per il numero positivo $\frac{\cos x}{x}$ per ottenere $\cos x < \frac{\sin x}{x}$.
:::

Quando $x$ si avvicina a 0, $\cos x$ si avvicina a 1 e $\frac{\sin x}{x}$ è stretto tra $\cos x$ e 1. Quindi anche $\frac{\sin x}{x}$ si avvicina a 1. Nel linguaggio di questo libro, il grafico di $\frac{\sin x}{x}$ ha un buco in $(0, 1)$. N1, *Analisi*, dà un significato esatto a «si avvicina a». La @fig:nfo-sinc mostra tutto il grafico: lontano da 0 è un'onda dentro l'inviluppo $y = \pm \frac{1}{x}$, per la @prop:nfo-envelope.

::: figure fig:nfo-sinc {fig=s24-nfo-sinc width=0.9}
Il grafico di $y = \frac{\sin x}{x}$ per $-4\pi \le x \le 4\pi$, con un buco in $(0, 1)$. Lontano da 0 è contenuto nell'inviluppo $y = \pm \frac{1}{|x|}$ (tratteggiato) e i suoi zeri sono i multipli non nulli di $\pi$.
:::

::: pitfall pit:nfo-cancel-sin (Semplificare fattori, non lettere)
In $\frac{\sin x}{x}$ la lettera $x$ non è un fattore di $\sin x$, quindi «semplificare la $x$» per ottenere $\sin$ non ha senso. Si semplifica solo un fattore comune, come nella @prop:nfo-hole.
:::

::: check chk:nfo-quotients
1. Trova il dominio di $\frac{x + 3}{x^2 - 9}$. Dove il suo grafico ha un buco e dove un asintoto verticale?
2. Dove è negativo $\frac{x(x - 3)}{x + 1}$?
3. Usa il metodo della tabella con $x = 0.1$ e $x = 0.01$ per indovinare a quale numero si avvicina $\frac{1 - \cos x}{x^2}$ vicino a 0.
4. Perché $\frac{\sin x}{x}$ è una funzione pari?
:::
