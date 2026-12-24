---
title: "Il logaritmo: un esponente con un nome"
source: content/S18-exponentials-and-logarithms/07-logarithms/02-logd-definition.md
source_hash: "0307944c"
translator: agent
reviewed_by: ""
---

Il numero $x$ tale che $2^x = 10$ esiste ed è unico, per il @thm:logd-exists. Merita un nome, perché non possiamo scriverlo con radici e frazioni. Il suo nome è *logaritmo di 10 in base 2*.

## La definizione

::: definition def:logd-log (Logaritmo)
Sia $b > 0$ con $b \ne 1$, e sia $y > 0$. Il **logaritmo** di $y$ in base $b$ è l'unico numero reale $x$ tale che $b^x = y$. Lo scriviamo $\log_b y$. Quindi
$$\log_b y = x \quad \text{significa} \quad b^x = y.$$
:::

Il numero $b$ è la **base di un logaritmo**, proprio come è la base della potenza. Il logaritmo stesso è un esponente: $\log_b y$ è l'esponente che trasforma $b$ in $y$. Si legge $\log_2 10$ come «logaritmo di 10 in base 2», oppure «logaritmo in base 2 di 10».

La @fig:logd-scales mostra la definizione con due scale. Sulla scala superiore stanno le potenze $2^x$. Sulla scala inferiore stanno i loro esponenti. Il logaritmo in base 2 legge un numero sulla scala superiore e restituisce il numero che gli sta sotto.

::: figure fig:logd-scales {fig=s18-logd-scales width=1}
Due scale. La scala superiore mostra le potenze $\frac{1}{4}, \frac{1}{2}, 1, 2, 4, 8, 16$, e la scala inferiore mostra i loro esponenti $-2, -1, 0, 1, 2, 3, 4$. Il logaritmo in base 2 scende: $\log_2 8 = 3$ e $\log_2 \frac{1}{4} = -2$. Il numero 10 sta sopra $\log_2 10 \approx 3.32$.
:::

::: example ex:logd-compute
Calcola ogni logaritmo. In ogni caso, scrivi il numero come potenza della base.

(a) $\log_2 32 = 5$, perché $2^5 = 32$.

(b) $\log_3 \frac{1}{9} = -2$, perché $3^{-2} = \frac{1}{9}$.

(c) $\log_{10} 0.001 = -3$, perché $10^{-3} = 0.001$.

(d) $\log_4 8 = \frac{3}{2}$, perché $4^{3/2} = \left(\sqrt{4}\right)^3 = 8$.

(e) $\log_{1/2} 8 = -3$, perché $\left(\frac{1}{2}\right)^{-3} = 2^3 = 8$.

(f) $\log_5 \sqrt{5} = \frac{1}{2}$, perché $5^{1/2} = \sqrt{5}$.
:::

Un logaritmo trasforma una frase su una potenza in una frase su un esponente: $2^5 = 32$ dice lo stesso di $\log_2 32 = 5$. Poiché $b^0 = 1$ e $b^1 = b$, ogni base dà $\log_b 1 = 0$ e $\log_b b = 1$.

## Due operazioni che si annullano a vicenda

La definizione dà subito due regole. Dicono che la potenza e il logaritmo si annullano a vicenda.

::: proposition prop:logd-cancel (La potenza e il logaritmo si annullano a vicenda)
Sia $b > 0$ con $b \ne 1$.

(a) Per ogni $y > 0$, $b^{\log_b y} = y$.

(b) Per ogni numero reale $x$, $\log_b b^x = x$.
:::

::: proof
(a) Per la @def:logd-log, $\log_b y$ è il numero la cui potenza in base $b$ è $y$. Quindi $b^{\log_b y} = y$.

(b) Il numero $b^x$ è positivo, quindi il suo logaritmo esiste. Per la @def:logd-log, $\log_b b^x$ è l'unico esponente $t$ tale che $b^t = b^x$. Il numero $t = x$ ha questa proprietà, e per il @thm:logd-exists ce n'è uno solo. Quindi $\log_b b^x = x$.
:::

La @fig:logd-machines mostra le due regole come due macchine in fila. La prima macchina eleva $b$ all'ingresso. La seconda prende il logaritmo in base $b$. Insieme restituiscono l'ingresso, in qualsiasi ordine.

::: figure fig:logd-machines {fig=s18-logd-machines width=1}
La potenza e il logaritmo si annullano a vicenda. (a) L'ingresso 3 entra nella macchina «$2$ elevato a», e ne esce 8; la macchina «$\log_2$» riporta 8 a 3. (b) Nell'altro ordine, 10 diventa $\log_2 10 \approx 3.32$, e $2^{3.32\ldots}$ è di nuovo 10.
:::

::: example ex:logd-cancel
(a) $5^{\log_5 7} = 7$, per la parte (a).

(b) $\log_3 3^{\sqrt{2}} = \sqrt{2}$, per la parte (b).

(c) $\log_2 \sqrt[5]{2} = \log_2 2^{1/5} = \frac{1}{5}$.

(d) $\log_{10} 10^{2.5} = 2.5$. Qui $10^{2.5} = 316.2\ldots$, quindi $\log_{10} 316.2 \approx 2.5$.
:::

## Logaritmi ed equazioni

Con la definizione, possiamo risolvere ogni equazione $b^x = y$ con $y > 0$ in una riga: $x = \log_b y$. La risposta alla domanda iniziale è $x = \log_2 10 = 3.3219\ldots$

::: example ex:logd-solve
(a) Risolvi $2^x = 10$. La soluzione è $x = \log_2 10$.

(b) Risolvi $\log_3 x = 4$. Per la definizione, $x = 3^4 = 81$.

(c) Risolvi $\log_x 49 = 2$, con base $x > 0$ e $x \ne 1$. Per la definizione, $x^2 = 49$. La base deve essere positiva, quindi $x = 7$.

(d) Risolvi $\log_2 (x - 1) = 3$. Per la definizione, $x - 1 = 2^3 = 8$, quindi $x = 9$. Verifica: $\log_2 8 = 3$.
:::

::: pitfall pit:logd-divide
Uno studente scrive: «$\log_2 8 = 4$, perché $8 \div 2 = 4$». Così il logaritmo viene letto come una divisione. Ma il logaritmo chiede quanti fattori 2 danno 8, e $2 \cdot 2 \cdot 2 = 8$. Quindi $\log_2 8 = 3$. Allo stesso modo, $\log_3 81 = 4$, non 27.
:::

::: pitfall pit:logd-no-log
Uno studente scrive: «$\log_2 0 = 0$ e $\log_2 (-8) = -3$». Nessuno di questi numeri esiste. Nessuna potenza di 2 è 0, e nessuna potenza di 2 è negativa (@thm:logd-exists). Il logaritmo $\log_b y$ esiste solo per $y > 0$. Ma un logaritmo può essere negativo, come in $\log_2 \frac{1}{8} = -3$.
:::

::: check chk:logd-definition
1. Calcola $\log_7 49$, $\log_2 \frac{1}{16}$, $\log_{10} 1$ e $\log_{27} 3$.
2. Scrivi $6^3 = 216$ in forma logaritmica, e $\log_4 2 = \frac{1}{2}$ in forma di potenza.
3. Semplifica $7^{\log_7 12}$ e $\log_6 6^{-4}$.
4. Risolvi $\log_5 x = -1$ e $\log_x 16 = 4$.
:::
