---
title: Il logaritmo
source: content/N1-calculus/16-elementary-functions/02-elem-log.md
source_hash: "305e9a02"
translator: agent
reviewed_by: ""
---

L'equazione $e^x = 2$ ha una soluzione: $\exp$ è continua, $\exp 0 = 1 < 2 < e = \exp 1$, e per il @thm:intermediate-value esiste un $x \in (0, 1)$. Poiché $\exp$ è strettamente crescente, la soluzione è unica. Il suo valore è $x = 0.693147\dots$ e lo chiamiamo $\ln 2$. In questa sezione la soluzione di $e^x = y$ diventa una funzione di $y$.

::: definition def:log (Il logaritmo naturale)
Il **logaritmo naturale** $\ln : (0, \infty) \to \mathbb{R}$ è l'inversa di $\exp$: per $y > 0$, $\ln y$ è l'unico reale $x$ tale che $\exp x = y$. Quindi
$$ \exp(\ln y) = y \quad\text{per } y > 0, \qquad \ln(\exp x) = x \quad\text{per ogni reale } x . $$ {#eq:elem-log-inverse}
:::

La definizione è ben posta. $\exp$ è strettamente crescente (@prop:elem-exp-positive), quindi è iniettiva, e la sua immagine è $(0, \infty)$ (@prop:elem-exp-image). Quindi ogni $y > 0$ è $\exp x$ per un unico $x$. Per il @thm:continuous-inverse, $\ln$ è continua e strettamente crescente su $(0, \infty)$. Il suo grafico è l'immagine simmetrica del grafico di $\exp$ rispetto alla retta $y = x$, come mostra la @fig:elem-exp-log. Poiché $\exp 0 = 1$ e $\exp 1 = e$, si ottiene $\ln 1 = 0$ e $\ln e = 1$.

Molti testi scrivono $\log$ al posto di $\ln$. In questo libro $\ln$ è il logaritmo naturale, e un logaritmo in un'altra base porta scritta la base, come $\log_{10}$.

## Le regole

Le regole del logaritmo sono le regole di $\exp$, lette al contrario.

::: proposition prop:log-rules (Regole del logaritmo)
Per $x, y > 0$ e ogni intero $n$:

1. $\ln(xy) = \ln x + \ln y$;
2. $\ln(1/x) = -\ln x$ e $\ln(x/y) = \ln x - \ln y$;
3. $\ln(x^n) = n \ln x$;
4. $\ln x \le x - 1$, con uguaglianza solo per $x = 1$.
:::

::: proof
1. Sia $a = \ln x$ e $b = \ln y$. Per il @thm:exp-add, $\exp(a + b) = \exp a \exp b = xy$. Quindi $a + b$ è il numero il cui esponenziale è $xy$, cioè $\ln(xy)$.
2. Per il punto 1, $\ln x + \ln(1/x) = \ln 1 = 0$. Allora $\ln(x/y) = \ln x + \ln(1/y) = \ln x - \ln y$.
3. Per il punto 4 della @prop:elem-exp-positive, $\exp(n \ln x) = (\exp \ln x)^n = x^n$.
4. Ponendo $t = \ln x$ in $\exp t \ge 1 + t$ si ottiene $x \ge 1 + \ln x$. L'uguaglianza $\exp t = 1 + t$ vale solo per $t = 0$: per $t > 0$ il termine $t^2/2$ rende $\exp t$ maggiore, e per $t < 0$ la dimostrazione della @prop:elem-exp-positive dà un resto positivo.
:::

::: lean prop:log-rules
:::

Il punto 1 è il motivo per cui furono inventati i logaritmi: una tavola dei logaritmi trasforma un prodotto in una somma. Per esempio $\ln 6 = \ln 2 + \ln 3 = 0.693147 + 1.098612 = 1.791759$.

## La derivata

::: theorem thm:elem-log-derivative (La derivata di ln)
$\ln$ è derivabile su $(0, \infty)$, e
$$ \ln' x = \frac{1}{x} . $$ {#eq:elem-log-derivative}
:::

::: proof
$\exp$ è derivabile e strettamente crescente, con $\exp' = \exp > 0$ ovunque. Per il @thm:inverse-derivative, l'inversa $\ln$ è derivabile in ogni $y = \exp x$, con
$$ \ln' y = \frac{1}{\exp'(x)} = \frac{1}{\exp x} = \frac{1}{y} . $$
:::

Con la regola della catena (@thm:chain-rule) si ottiene, per una funzione derivabile $f$ con $f > 0$,
$$ (\ln f)' = \frac{f'}{f} . $$ {#eq:elem-log-diff}
Per esempio $(\ln(1 + x^2))' = 2x/(1 + x^2)$. Il rapporto $f'/f$ è la velocità di variazione *relativa* di $f$. Per $f = \exp$ vale 1 ovunque: la funzione esponenziale cresce di una frazione costante di sé stessa per ogni unità di $x$.

## Il logaritmo come area

Nel Capitolo 11 abbiamo incontrato la funzione $L(x) = \int_1^x dt/t$ per $x > 0$, e abbiamo visto che soddisfa le regole del logaritmo. Ora dimostriamo che è il nostro $\ln$.

::: proposition prop:elem-log-integral (Il logaritmo come integrale)
Per ogni $x > 0$,
$$ \ln x = \int_1^x \frac{dt}{t} . $$ {#eq:elem-log-integral}
:::

::: proof
La funzione $1/t$ è continua su $(0, \infty)$. Per il @thm:ftc-first, $L(x) = \int_1^x dt/t$ è derivabile con $L'(x) = 1/x$. Per il @thm:elem-log-derivative, anche $\ln' x = 1/x$. Quindi $(L - \ln)' = 0$ sull'intervallo $(0, \infty)$ e, per la @prop:zero-derivative-constant, $L - \ln$ è costante. Per $x = 1$ entrambe valgono 0, quindi la costante è 0.
:::

Quindi $\ln 2$ è l'area sotto l'iperbole $y = 1/t$ tra $t = 1$ e $t = 2$, come nella @fig:elem-log-area. La regola $\ln 3 = \ln 2 + \ln \tfrac32$ dice che l'area da 1 a 3 è l'area da 1 a 2 più l'area da 2 a 3. Che l'area da 2 a 3 sia uguale all'area da 1 a $\tfrac32$ è una proprietà dell'iperbole: la sostituzione $t = 2s$ (@thm:substitution) trasforma l'una nell'altra.

::: figure fig:elem-log-area {fig=n1-log-area width=0.8}
L'area sotto $y = 1/t$ da $t = 1$ a $t = 2$ è $\ln 2 = 0.693147$ (scura), e da $t = 2$ a $t = 3$ è $\ln \tfrac32 = 0.405465$ (chiara). Insieme danno $\ln 3 = 1.098612$.
:::

::: remark rem:elem-two-routes (Due strade verso le stesse funzioni)
Molti testi seguono il percorso inverso. Definiscono $\ln x$ con l'@eq:elem-log-integral, ne dimostrano le regole dall'integrale e definiscono $\exp$ come l'inversa di $\ln$. Entrambe le strade portano alle stesse due funzioni, per la @prop:elem-log-integral; l'@exr:elem-log-integral-route ti chiede di percorrere la seconda strada. La via delle serie non richiede integrali, e lo stesso metodo dà $\sin$ e $\cos$ nella Sezione 5. La via dell'integrale non richiede serie, ma non porta al seno così direttamente.
:::

Il logaritmo cresce senza limite, ma lentamente. Poiché $\ln(2^n) = n \ln 2$, raggiunge 100 solo per $x = e^{100} \approx 2.7 \times 10^{43}$. La @fig:elem-log-area mostra anche perché è illimitato: l'area sotto $1/t$ da $2^{k}$ a $2^{k+1}$ è $\ln 2$ per ogni $k$, per la sostituzione $t = 2^k s$, e la somma di questi pezzi cresce senza limite.

::: check chk:elem-log
1. Semplifica $\ln(e^3 \sqrt e)$ e $\exp(2 \ln 3)$.
2. Calcola la derivata di $\ln(\ln x)$ per $x > 1$.
3. Risolvi $e^{2x} - 3 e^x + 2 = 0$. (Poni $u = e^x$.)
:::
