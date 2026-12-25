---
title: "Caccia al dominio"
source: content/S24-precalculus/02-new-from-old/05-nfo-domain-hunt.md
source_hash: "a1ceac9a"
translator: agent
reviewed_by: ""
---

Una formula costruita con molte parti è definita solo dove ogni parte è definita. S17 ha chiamato questo insieme [[natural-domain|dominio naturale]]. Questa sezione dà un metodo per trovarlo, passo dopo passo.

## Tre condizioni

Tra le dodici funzioni fondamentali, solo tre impongono limiti all'ingresso: il reciproco, la radice quadrata e il logaritmo. Le altre nove accettano ogni numero. Quindi, per ogni parte di una formula, scriviamo una condizione.

1. Una frazione $\frac{p}{q}$ richiede $q \neq 0$.
2. Una radice pari $\sqrt{u}$ o $\sqrt[4]{u}$ richiede $u \ge 0$.
3. Un logaritmo $\ln u$ richiede $u > 0$.

Il dominio è l'insieme dei numeri che soddisfano tutte le condizioni insieme. Ogni condizione è un'equazione o una disequazione in $x$, e si risolve con i diagrammi dei segni di S17. La risposta è quindi la parte comune di più [[interval-of-numbers|intervalli]].

::: example ex:nfo-milestone-domain (Un logaritmo fratto una retta)
Trova il dominio di
$$ f(x) = \frac{\ln (4 - x^2)}{x - 1}. $$
Il logaritmo richiede $4 - x^2 > 0$, cioè $x^2 < 4$, e quindi $-2 < x < 2$. La frazione richiede $x - 1 \neq 0$, cioè $x \neq 1$. Insieme danno $-2 < x < 2$ con $x \neq 1$: i due intervalli aperti $(-2, 1)$ e $(1, 2)$. La @fig:nfo-domain disegna le due condizioni e la loro parte comune su tre rette dei numeri.
:::

::: figure fig:nfo-domain {fig=s24-nfo-domain width=0.85}
Il dominio di $\frac{\ln (4 - x^2)}{x - 1}$ su tre rette dei numeri. In alto: il logaritmo richiede $-2 < x < 2$. Al centro: la frazione richiede $x \neq 1$. In basso: entrambe insieme, gli intervalli aperti da $-2$ a 1 e da 1 a 2. I cerchietti vuoti indicano i numeri esclusi.
:::

::: example ex:nfo-root-fraction (La radice di una frazione)
Trova il dominio di $g(x) = \sqrt{\frac{x - 1}{x + 2}}$. La frazione richiede $x \neq -2$, e la radice richiede $\frac{x - 1}{x + 2} \ge 0$. Un diagramma dei segni con i numeri $-2$ e 1 dà:
$$ \begin{array}{c|ccc} & x < -2 & -2 < x < 1 & x > 1 \\ \hline x - 1 & - & - & + \\ x + 2 & - & + & + \\ \hline \frac{x - 1}{x + 2} & + & - & + \end{array} $$
Il quoziente è 0 in $x = 1$, che è ammesso sotto una radice. Quindi il dominio è $x < -2$ oppure $x \ge 1$.
:::

::: example ex:nfo-more-domains (Altri domini)
1. $\frac{1}{e^x - 1}$ richiede $e^x \neq 1$, cioè $x \neq 0$.
2. $\sqrt{\ln x}$ richiede $x > 0$ per il logaritmo e $\ln x \ge 0$ per la radice, quindi $x \ge 1$.
3. $\ln (x^2 - 5x + 6)$ richiede $(x - 2)(x - 3) > 0$, quindi $x < 2$ oppure $x > 3$.
4. $\frac{\sqrt{x + 3}}{\ln x}$ richiede $x \ge -3$ per la radice, $x > 0$ per il logaritmo, e $\ln x \neq 0$, cioè $x \neq 1$. Insieme: $x > 0$ con $x \neq 1$.
:::

## Non semplificare prima

Il dominio è una proprietà della formula così com'è scritta. Un passo algebrico valido solo su una parte della retta può cambiarlo.

::: pitfall pit:nfo-log-square (Semplificare può cambiare il dominio)
Le regole dei logaritmi danno $\ln (x^2) = 2 \ln x$, ma solo per $x > 0$. Il primo membro è definito per ogni $x \neq 0$, mentre il secondo solo per $x > 0$. Allo stesso modo, $\ln (x(x - 1)) = \ln x + \ln (x - 1)$ vale per $x > 1$, ma il primo membro è definito anche per $x < 0$. Trova il dominio dalla formula così com'è data, e semplifica solo dopo, su quel dominio.
:::

::: example ex:nfo-solve-domain (Il controllo del dominio salva un'equazione)
Risolvi $\ln x + \ln (x - 2) = \ln 3$. Il dominio richiede $x > 0$ e $x > 2$, quindi $x > 2$. Su questo dominio il primo membro è $\ln (x(x - 2))$, quindi $x(x - 2) = 3$, cioè $x^2 - 2x - 3 = 0$, con radici 3 e $-1$. Solo $x = 3$ appartiene al dominio, quindi è l'unica soluzione. La radice $-1$ risolve $\ln (x(x - 2)) = \ln 3$, ma non l'equazione data.
:::

## Dove può stare un grafico

Il dominio dice dove cercare un grafico. Per $f(x) = \frac{\ln (4 - x^2)}{x - 1}$, tutto il grafico si trova tra le rette $x = -2$ e $x = 2$. In $x = 0$ il valore è $\frac{\ln 4}{-1} \approx -1.39$. Il numeratore $\ln (4 - x^2)$ è 0 dove $4 - x^2 = 1$, in $x = \pm \sqrt{3}$, e quelli sono gli zeri di $f$. Vicino a $x = 1$ il numeratore è $\ln 3 \neq 0$ e il denominatore è piccolo, quindi $x = 1$ è un asintoto verticale. Vicino a $x = \pm 2$ il numeratore scende senza limite. Quindi in poche righe la caccia al dominio dà quasi tutto il disegno, e il Capitolo 12 completa grafici come questo.

::: check chk:nfo-domain-hunt
1. Trova il dominio di $\sqrt{9 - x^2} + \ln x$.
2. Trova il dominio di $\frac{1}{\sqrt{x^2 - x - 6}}$.
3. Trova il dominio di $\ln (\sin x)$ nell'intervallo $0 < x < 4\pi$.
4. $\ln \left(\frac{x}{x - 1}\right)$ e $\ln x - \ln (x - 1)$ sono la stessa funzione? Confronta i loro domini.
:::
