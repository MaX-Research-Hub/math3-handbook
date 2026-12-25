---
title: "Composizioni"
source: content/S24-precalculus/02-new-from-old/03-nfo-compositions.md
source_hash: "99fedb35"
translator: agent
reviewed_by: ""
---

Il quarto modo di combinare due funzioni è far entrare l'uscita di una nell'altra. S17 ha chiamato questa operazione [[function-composition|composizione]] e ha scritto $(f \circ g)(x) = f(g(x))$. Questa sezione usa le composizioni per costruire e leggere i grafici di nuove funzioni.

## Catene di macchine

Pensa a una funzione come a una macchina che prende un numero e restituisce un numero. La composizione $f \circ g$ mette in fila due macchine: l'ingresso $x$ entra in $g$ e l'uscita $g(x)$ entra in $f$. La @fig:nfo-machines mostra la catena per la campana $y = e^{-x^2}$, con tre macchine.

::: figure fig:nfo-machines {fig=s24-nfo-machines width=0.95}
A sinistra: l'ingresso $x = 1.5$ attraversa tre macchine, «quadrato», «cambia il segno» ed «$e$ elevato a», ed esce come $e^{-2.25} \approx 0.105$. A destra: il grafico di $y = e^{-x^2}$, con il punto $(1.5, 0.105)$ segnato.
:::

La catena spiega la forma della campana. La prima macchina dà $x^2$, che vale 0 in $x = 0$ e cresce da entrambi i lati. La seconda lo trasforma in $-x^2$, che vale 0 al centro e decresce da entrambi i lati. La terza applica $e^u$, che vale 1 in $u = 0$, cresce e resta positiva. Quindi $e^{-x^2}$ vale 1 in $x = 0$, decresce da entrambi i lati e resta sopra l'asse. Poiché $x^2$ è pari, la campana è simmetrica. Lontano dall'origine, $-x^2$ è un numero negativo grande e $e^{-x^2}$ è vicino a 0.

L'ultimo passo di questo ragionamento è una regola generale.

::: proposition prop:nfo-monotone (Composizioni di funzioni crescenti)
Sia $g$ crescente su un intervallo $I$ e sia $f$ crescente su un intervallo che contiene tutti i valori $g(x)$ per $x$ in $I$. Allora $f \circ g$ è crescente su $I$. Se invece una tra $f$ e $g$ è crescente e l'altra decrescente, allora $f \circ g$ è decrescente su $I$.
:::

::: proof
Sia $x_1 < x_2$ in $I$. Se $g$ è crescente, allora $g(x_1) < g(x_2)$, e se anche $f$ è crescente, allora $f(g(x_1)) < f(g(x_2))$. Se $g$ è crescente e $f$ decrescente, la seconda disuguaglianza si inverte e diventa $f(g(x_1)) > f(g(x_2))$. Il caso in cui $g$ decresce e $f$ cresce è analogo, con la prima disuguaglianza invertita.
:::

Per $e^{-x^2}$: per $x \le 0$ la funzione interna $-x^2$ cresce, e $e^u$ cresce, quindi la campana sale. Per $x \ge 0$ la funzione interna decresce, quindi la campana scende. La regola funziona come la regola dei segni: crescente è $+$ e decrescente è $-$.

## Smontare una formula

Per leggere una formula, trova la sua catena: quale operazione fa prima una calcolatrice, quale poi e quale per ultima? L'ultima operazione è la funzione esterna.

::: example ex:nfo-decompose (Quattro catene)
1. $\sin (x^2)$: quadrato, poi seno. La funzione esterna è $\sin$, quella interna è $x^2$.
2. $\sqrt{1 - x^2}$: quadrato, sottrai da 1, poi radice quadrata. Il suo grafico è la semicirconferenza superiore della circonferenza goniometrica, perché $y = \sqrt{1 - x^2}$ significa $x^2 + y^2 = 1$ con $y \ge 0$.
3. $\ln (\ln x)$: logaritmo, poi ancora logaritmo.
4. La funzione logistica $\frac{1}{1 + e^{-x}}$: cambia il segno, $e$ elevato a, aggiungi 1, poi prendi il reciproco. Al crescere di $x$, $-x$ decresce, $e^{-x}$ decresce, $1 + e^{-x}$ decresce e il reciproco cresce. Due passi decrescenti si compensano, come nella @prop:nfo-monotone, e la funzione logistica è crescente.
:::

Una catena si può anche tagliare in punti diversi. La funzione $\sin^2 (3x) = (\sin 3x)^2$ è $f(g(x))$ con $g(x) = \sin 3x$ e $f(u) = u^2$, oppure $F(G(x))$ con $G(x) = 3x$ e $F(u) = \sin^2 u$. Entrambe sono corrette. Il taglio migliore è quello che rende facile il passo successivo.

## L'ordine conta

In generale $f(g(x)) \neq g(f(x))$. Con $f(x) = x^2$ e $g(x) = \sin x$, i due ordini danno $\sin^2 x$ e $\sin (x^2)$. La @fig:nfo-order le confronta.

::: figure fig:nfo-order {fig=s24-nfo-order width=0.95}
A sinistra: $y = \sin^2 x$ eleva l'onda al quadrato, quindi resta tra 0 e 1 e ha periodo $\pi$. A destra: $y = \sin (x^2)$ mantiene l'ampiezza dell'onda ma la accelera: i suoi zeri $\sqrt{k\pi}$ si avvicinano man mano che $x$ cresce.
:::

La prima, $\sin^2 x$, prende i valori del seno e li eleva al quadrato. Ogni valore sta tra 0 e 1, gli archi negativi si ribaltano verso l'alto, quindi il periodo si dimezza e diventa $\pi$. Infatti $\sin^2 x = \frac{1 - \cos 2x}{2}$ per le formule di S19. La seconda, $\sin (x^2)$, prende il seno di un numero che cresce sempre più in fretta. I suoi zeri sono in $x^2 = k\pi$, cioè in $x = \sqrt{k\pi}$, e le distanze $\sqrt{(k + 1)\pi} - \sqrt{k\pi}$ si restringono. Quindi le onde si infittiscono. La funzione non è periodica.

## Il dominio di una composizione

La catena dice anche dove una composizione è definita. L'ingresso deve essere accettabile per la prima macchina e la sua uscita deve essere accettabile per la seconda.

::: definition def:nfo-composite-domain (Dominio di una composizione)
Il dominio di $f \circ g$ è l'insieme dei numeri $x$ nel dominio di $g$ per i quali $g(x)$ appartiene al dominio di $f$.
:::

::: example ex:nfo-composite-domains (Domini di catene)
1. $\sqrt{1 - x^2}$ richiede $1 - x^2 \ge 0$, quindi $-1 \le x \le 1$.
2. $\ln (\ln x)$ richiede $x > 0$ per il logaritmo interno e $\ln x > 0$ per quello esterno, quindi $x > 1$.
3. $\sqrt{\sin x}$ richiede $\sin x \ge 0$. Questo vale sugli intervalli $[0, \pi]$, $[2\pi, 3\pi]$, e così via, e su $[-2\pi, -\pi]$ e così via: su ogni intervallo $[2k\pi, (2k + 1)\pi]$ con $k$ intero.
4. $e^{\sqrt{x}}$ richiede $x \ge 0$. La funzione esterna $e^u$ accetta ogni $u$.
:::

::: pitfall pit:nfo-composite-domain (Controlla prima la funzione interna)
La formula $f(g(x))$ può avere senso in un numero in cui $g$ non è definita. Con $g(x) = \sqrt{x}$ e $f(u) = u^2$, la formula $(\sqrt{x})^2$ si semplifica in $x$. Ma la composizione è definita solo per $x \ge 0$, mentre $x$ stesso è definito ovunque. Il dominio appartiene alla catena, non alla formula semplificata.
:::

::: check chk:nfo-compositions
1. Scrivi $\sqrt{\cos x}$ ed $e^{\sin x}$ come catene. Qual è definita per ogni $x$?
2. Con $f(x) = 2x + 1$ e $g(x) = x^2$, trova $f(g(x))$ e $g(f(x))$. Sono uguali per qualche $x$?
3. La funzione $e^{-x^2}$ è crescente o decrescente per $x \ge 0$? Usa la @prop:nfo-monotone.
4. Trova il dominio di $\ln (1 - e^x)$.
:::
