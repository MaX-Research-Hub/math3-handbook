---
title: Equazioni esatte
source: content/N4-ordinary-differential-equations/01-first-order/03-foe-exact.md
source_hash: "a2c55014"
translator: agent
reviewed_by: ""
---

Molte equazioni del primo ordine si presentano nella forma
$$ M(t, y) + N(t, y) \, y' = 0 , $$ {#eq:foe-mn-form}
che spesso si scrive $M \, dt + N \, dy = 0$. Dove $N \ne 0$ questa è $y' = -M/N$, un'equazione nella forma normale @eq:foe-normal-form. La forma @eq:foe-mn-form ha un vantaggio: la coppia $(M, N)$ è un campo vettoriale su un insieme del piano $(t, y)$, e la teoria dei campi conservativi di N2 si applica ad essa.

Siano $F(t, y)$ una funzione di classe $C^1$ e $y$ una funzione derivabile. Per la regola della catena,
$$ \frac{d}{dt} F(t, y(t)) = F_t(t, y(t)) + F_y(t, y(t)) \, y'(t) . $$ {#eq:foe-chain}
Se $F_t = M$ e $F_y = N$, il secondo membro è il primo membro dell'@eq:foe-mn-form. L'equazione dice quindi che $F$ è costante lungo la soluzione.

::: definition def:foe-exact (Equazione esatta)
Sia $U$ un insieme aperto del piano e siano $M, N \colon U \to \mathbb{R}$ continue. L'equazione $M + N y' = 0$ è un'**equazione esatta** su $U$ se esiste una funzione $F \colon U \to \mathbb{R}$ di classe $C^1$ tale che
$$ F_t = M \qquad\text{e}\qquad F_y = N \qquad \text{su } U . $$
Una tale funzione $F$ è un potenziale dell'equazione.
:::

::: lean def:foe-exact
:::

Nel linguaggio di N2, l'equazione è esatta se il campo $(M, N)$ è un [[conservative-field|campo conservativo]], e allora $F$ è un suo [[potential-function|potenziale]] (@def:conservative-field). Le soluzioni stanno sulle curve di livello del potenziale.

::: proposition prop:foe-exact-levels (Soluzioni di un'equazione esatta)
Sia $M + N y' = 0$ esatta su $U$ con potenziale $F$.

1. Una funzione derivabile $y$ su un intervallo $J$, con grafico contenuto in $U$, risolve l'equazione se e solo se $F(t, y(t))$ è costante su $J$.
2. Sia $(t_0, y_0) \in U$ con $N(t_0, y_0) \ne 0$. Esiste un intervallo aperto $I$ attorno a $t_0$ ed esattamente una soluzione $y$ su $I$ con $y(t_0) = y_0$. Il suo grafico è la parte vicina a $(t_0, y_0)$ dell'insieme di livello $F = F(t_0, y_0)$.
:::

::: proof
La parte 1 segue dall'@eq:foe-chain: la derivata di $t \mapsto F(t, y(t))$ è $M + N y'$, e una funzione su un intervallo è costante se e solo se la sua derivata è nulla. Per la parte 2, applichiamo il teorema delle funzioni implicite (@thm:implicit-function-two-variables) a $G = F - F(t_0, y_0)$, con $G_y(t_0, y_0) = N(t_0, y_0) \ne 0$. Esistono intervalli $I \ni t_0$ e $K \ni y_0$ e una funzione $C^1$ $\varphi \colon I \to K$ tale che l'insieme di livello in $I \times K$ è il grafico di $\varphi$. Per la parte 1, $\varphi$ è una soluzione. Se $y$ è un'altra soluzione con $y(t_0) = y_0$, allora $y(t) \in K$ per $t$ vicino a $t_0$, e $F(t, y(t)) = F(t_0, y_0)$ per la parte 1. Quindi $y(t) = \varphi(t)$ vicino a $t_0$.
:::

::: lean prop:foe-exact-levels
:::

La dimostrazione dell'unicità non usa una condizione di Lipschitz. Usa il potenziale, che è una quantità conservata. Il Capitolo 3 chiama integrale primo una funzione di questo tipo e trova le orbite del pendolo in questo modo.

## Il criterio di esattezza

Se l'equazione è esatta e $F$ è di classe $C^2$, allora $M_y = F_{ty}$ e $N_t = F_{yt}$, e le due sono uguali. Su un insieme stellato vale il viceversa.

::: theorem thm:foe-exact-test (Il criterio di esattezza)
Sia $U$ un insieme aperto e [[star-shaped|stellato]] del piano, come un disco o un rettangolo aperto, e siano $M$ e $N$ di classe $C^1$ su $U$. L'equazione $M + N y' = 0$ è esatta su $U$ se e solo se
$$ \frac{\partial M}{\partial y} = \frac{\partial N}{\partial t} \qquad \text{su } U . $$ {#eq:foe-exact-test}
:::

::: proof
Supponiamo l'equazione esatta, con potenziale $F$. Allora $F_t = M$ e $F_y = N$ sono di classe $C^1$, quindi $F$ è di classe $C^2$, e il teorema di Schwarz (@thm:schwarz) dà $M_y = F_{ty} = F_{yt} = N_t$. Viceversa, supponiamo che valga @eq:foe-exact-test. Allora $(M, N)$ è un [[closed-field|campo chiuso]] su $U$ (@def:closed-field). Per il lemma di Poincaré (@thm:poincare-lemma), un campo chiuso su un insieme stellato è conservativo. Un potenziale del campo è un potenziale dell'equazione.
:::

Su un rettangolo che contiene il punto $(t_0, y_0)$ esiste una formula più semplice per il potenziale. Si integra $M$ lungo il segmento orizzontale da $(t_0, y_0)$ a $(t, y_0)$, e poi $N$ lungo il segmento verticale da $(t, y_0)$ a $(t, y)$:
$$ F(t, y) = \int_{t_0}^{t} M(s, y_0) \, ds + \int_{y_0}^{y} N(t, s) \, ds . $$ {#eq:foe-rectangle-potential}
L'@exr:foe-exact-test-proof dimostra che $F_t = M$ e $F_y = N$.

::: example ex:foe-exact-cubic (Un'equazione esatta)
Considera $(2ty + 1) + (t^2 + 3y^2) y' = 0$ su tutto il piano. Qui $M_y = 2t = N_t$, quindi l'equazione è esatta. La formula @eq:foe-rectangle-potential con $(t_0, y_0) = (0, 0)$ dà
$$ F(t, y) = \int_0^t 1 \, ds + \int_0^y (t^2 + 3s^2) \, ds = t + t^2 y + y^3 . $$
La soluzione con $y(0) = 1$ soddisfa $t^2 y + t + y^3 = 1$. Per ogni $t$ la funzione $y \mapsto t + t^2 y + y^3$ è strettamente crescente, da $-\infty$ a $\infty$. Quindi ogni insieme di livello è il grafico di una funzione su tutto l'asse $t$, come mostra la @fig:foe-exact-levels. Il livello $F = 0$ passa per l'origine, dove $N = 0$. Lì la sua tangente è verticale e la funzione non è derivabile in $t = 0$. Ogni altro livello evita l'origine e dà una soluzione su tutta la retta.
:::

::: figure fig:foe-exact-levels {fig=n4-foe-exact-levels width=0.8}
Le curve di livello $t^2 y + t + y^3 = C$ per $C = -3, \dots, 3$ del potenziale dell'@ex:foe-exact-cubic, con il campo di direzioni di pendenza $-M/N$ in grigio. Il livello $C = 1$ (in colore) è la soluzione con $y(0) = 1$. Il livello $C = 0$ ha una tangente verticale nell'origine, dove $N = 0$.
:::

::: pitfall pit:foe-exact-local (Il criterio è locale)
Su un insieme che non è stellato il criterio può essere soddisfatto da un'equazione che non è esatta. Sul piano privato dell'origine prendi
$$ M = \frac{-y}{t^2 + y^2} , \qquad N = \frac{t}{t^2 + y^2} , $$
il [[angle-field|campo angolare]] di N2 (@def:angle-field). Allora $M_y = N_t$, ma il campo non ha un potenziale sul piano privato dell'origine, poiché il suo integrale lungo la circonferenza goniometrica è $2\pi$. Su ogni semipiano l'equazione è esatta. Per $t > 0$ il potenziale è $\arctan(y/t)$, l'angolo polare, e le soluzioni sono le semirette $y = ct$. Il teorema dà un potenziale su ogni pezzo stellato, ma non è detto che i pezzi si incollino.
:::

## Fattori integranti

Un'equazione che non è esatta può diventarlo dopo una moltiplicazione. Una funzione $\mu$ senza zeri è un fattore integrante di $M + N y' = 0$ se $\mu M + \mu N y' = 0$ è esatta. Le due equazioni hanno le stesse soluzioni, poiché $\mu \ne 0$. Per un'equazione lineare questo è il [[integrating-factor|fattore integrante]] di N1. In generale, $\mu$ deve soddisfare $(\mu M)_y = (\mu N)_t$, un'equazione alle derivate parziali per $\mu$, non più facile dell'equazione originale. Due casi sono facili: $\mu$ dipende solo da $t$, oppure solo da $y$.

::: proposition prop:foe-integrating-factor (Fattori integranti in una variabile)
Siano $M$ e $N$ di classe $C^1$ su un rettangolo aperto $U$.

1. Se $N \ne 0$ su $U$ e $(M_y - N_t)/N = p(t)$ dipende solo da $t$, allora $\mu(t) = e^{P(t)}$, con $P' = p$, è un fattore integrante.
2. Se $M \ne 0$ su $U$ e $(N_t - M_y)/M = q(y)$ dipende solo da $y$, allora $\mu(y) = e^{Q(y)}$, con $Q' = q$, è un fattore integrante.
:::

::: proof
Nel caso 1, $\mu$ non dipende da $y$, e $\mu' = p \mu$. Quindi
$$ (\mu M)_y = \mu M_y , \qquad (\mu N)_t = \mu' N + \mu N_t = \mu \big( (M_y - N_t) + N_t \big) = \mu M_y . $$
Le due sono uguali, e il @thm:foe-exact-test si applica sul rettangolo. Il caso 2 è lo stesso calcolo con $t$ e $y$ scambiati: $(\mu M)_y = \mu' M + \mu M_y = \mu (N_t - M_y) + \mu M_y = \mu N_t = (\mu N)_t$.
:::

::: example ex:foe-linear-exact (Equazioni lineari)
L'equazione lineare $y' + a(t) y = b(t)$ è $M + N y' = 0$ con $M = a(t) y - b(t)$ e $N = 1$. Qui $(M_y - N_t)/N = a(t)$, quindi $\mu = e^{A(t)}$ con $A' = a$, il fattore integrante di N1. Dopo la moltiplicazione, il potenziale è $F = e^{A(t)} y - \int e^{A(t)} b(t) \, dt$, e $F = C$ è la formula @eq:foe-linear-solution.
:::

::: example ex:foe-mu-t (Un fattore in t)
Considera $(3ty + y^2) + (t^2 + ty) y' = 0$ per $t > 0$ e $y > 0$. Allora $M_y = 3t + 2y$ e $N_t = 2t + y$, quindi l'equazione non è esatta. Però
$$ \frac{M_y - N_t}{N} = \frac{t + y}{t(t + y)} = \frac{1}{t} , $$
quindi $\mu = e^{\ln t} = t$. L'equazione $(3t^2 y + t y^2) + (t^3 + t^2 y) y' = 0$ è esatta, con potenziale $F = t^3 y + \tfrac12 t^2 y^2$. Le sue soluzioni soddisfano $t^3 y + \tfrac12 t^2 y^2 = C$. Questa è un'equazione di secondo grado in $y$, e la sua radice positiva è $y = -t + \sqrt{t^2 + 2C/t^2}$.
:::

Eulero studiò a lungo i fattori integranti e li trovò per molte classi di equazioni (vedi le note). Un fattore integrante esiste sempre vicino a un punto dove $N \ne 0$. Se $F$ è una funzione $C^1$ con $F_y \ne 0$ che è costante lungo ogni soluzione, allora @eq:foe-chain dà $F_t = F_y M/N$, quindi $\mu = F_y/N$ è un fattore integrante. Ma per trovare $F$ bisogna prima risolvere l'equazione, quindi questo fatto non fornisce un metodo.

::: check chk:foe-exact
1. È $(y \cos t + 2t) + (\sin t - 1) y' = 0$ esatta? Se sì, trova un potenziale.
2. Trova un fattore integrante $\mu(y)$ per $y + (2t - y e^y) y' = 0$.
3. Perché la soluzione dell'@ex:foe-exact-cubic con $y(0) = 1$ esiste per ogni $t$?
:::
