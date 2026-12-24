---
title: "Prendere i logaritmi"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/02-xeq-take-logs.md
source_hash: "147369e2"
translator: agent
reviewed_by: ""
---

La maggior parte delle equazioni esponenziali non ci permette di scrivere entrambi i membri con un'unica base. In $3 \cdot 2^x = 50$ il numero $\frac{50}{3}$ non è una potenza di 2 che possiamo scrivere esplicitamente. Il Capitolo 7 ha dato un nome all'esponente di cui abbiamo bisogno e il Capitolo 8 ha dato le regole per calcolarlo. In questa sezione le usiamo per risolvere ogni equazione della forma $a \cdot b^x = c$.

## Gli strumenti dei Capitoli 7 e 8

Ricordiamo tre fatti. Sia $b > 0$ con $b \ne 1$.

1. Per $y > 0$, il [[logarithm|logaritmo]] $\log_b y$ è l'unico numero $x$ tale che $b^x = y$ (@def:logd-log). Quindi $b^{\log_b y} = y$ e $\log_b \left(b^x\right) = x$. Per $y \le 0$ il logaritmo non è definito (@prop:logd-cancel e @thm:logd-exists).
2. Le [[laws-of-logarithms|proprietà dei logaritmi]] (@thm:logl-product, @thm:logl-quotient e @thm:logl-power): per $y, z > 0$ e ogni numero reale $t$, $\log_b (yz) = \log_b y + \log_b z$, $\log_b \frac{y}{z} = \log_b y - \log_b z$ e $\log_b \left(y^t\right) = t \log_b y$.
3. Il [[change-of-base|cambiamento di base]] (@thm:logl-change): $\log_b y = \frac{\log y}{\log b} = \frac{\ln y}{\ln b}$, dove $\log$ è il [[common-logarithm|logaritmo decimale]], in base 10, e $\ln$ è il [[natural-log|logaritmo naturale]], in base $e$.

Il primo fatto trasforma un'equazione esponenziale nella sua soluzione. Il terzo permette di calcolare la soluzione in forma decimale con la calcolatrice, che ha tasti solo per $\log$ e $\ln$.

## Il teorema principale

::: theorem thm:xeq-solve (Risoluzione di $a \cdot b^x = c$)
Siano $a \ne 0$ e $c$ numeri, e sia $b > 0$ con $b \ne 1$. Se $\frac{c}{a} > 0$, l'equazione $a \cdot b^x = c$ ha esattamente una soluzione,
$$ x = \log_b \frac{c}{a} = \frac{\log \frac{c}{a}}{\log b}. $$
Se $\frac{c}{a} \le 0$, l'equazione non ha soluzioni.
:::

::: proof
Dividiamo entrambi i membri per $a \ne 0$. Si ottiene l'equazione equivalente $b^x = \frac{c}{a}$. Per il @thm:expf-range, ogni valore di $b^x$ è positivo e ogni numero positivo è assunto da $b^x$ esattamente una volta. Quindi se $\frac{c}{a} \le 0$ non ci sono soluzioni. Se $\frac{c}{a} > 0$ ce n'è esattamente una e, per la definizione di logaritmo, è $\log_b \frac{c}{a}$. Il cambiamento di base dà la seconda forma.
:::

La @fig:xeq-undo mostra il teorema come una macchina e la sua inversa. Per calcolare $a \cdot b^x$ a partire da $x$, eleviamo $b$ alla potenza $x$ e moltiplichiamo per $a$. Per risolvere, annulliamo i passi nell'ordine opposto: dividiamo per $a$, poi prendiamo il logaritmo in base $b$.

::: figure fig:xeq-undo {fig=s18-xeq-undo width=0.9}
La riga superiore calcola $y = a \cdot b^x$ da $x$. La riga inferiore annulla i due passi nell'ordine opposto e dà $x = \log_b \frac{y}{a}$.
:::

::: example ex:xeq-bacteria
Risolvi $3 \cdot 2^x = 50$, il problema iniziale.

Dividi per 3: $2^x = \frac{50}{3}$. Il teorema dà
$$ x = \log_2 \frac{50}{3} = \frac{\log \frac{50}{3}}{\log 2} \approx \frac{1.2218}{0.30103} \approx 4.059. $$
La coltura raggiunge 50 mila cellule dopo circa 4.06 ore. Questo è coerente con la @fig:xeq-opening: $3 \cdot 2^4 = 48$ è un po' meno di 50.
:::

Scriviamo prima la soluzione esatta e poi quella decimale. La soluzione esatta $\log_2 \frac{50}{3}$ è la risposta. Il decimale $4.059$ è un'approssimazione, utile per una verifica e per la domanda pratica.

::: example ex:xeq-savings
Con un interesse dell'8% annuo, un capitale di 5 diventa $5 \cdot 1.08^t$ dopo $t$ anni. Quando raggiunge 20?

L'equazione $5 \cdot 1.08^t = 20$ dà $1.08^t = 4$, quindi
$$ t = \log_{1.08} 4 = \frac{\log 4}{\log 1.08} \approx \frac{0.60206}{0.033424} \approx 18.01. $$
Il capitale quadruplica in circa 18 anni, come mostra la @fig:xeq-savings. La stessa risposta vale per qualsiasi capitale, perché il capitale si semplifica nel primo passo.
:::

::: figure fig:xeq-savings {fig=s18-xeq-savings width=0.65}
Il capitale $5 \cdot 1.08^t$ raggiunge la linea a 20 dopo $t = \log_{1.08} 4 \approx 18.01$ anni.
:::

Quando la base è $e$, il logaritmo naturale è lo strumento più diretto.

::: example ex:xeq-natural
Una popolazione cresce come $P(t) = 800 \cdot e^{0.05t}$, con $t$ in anni. Quando raggiunge 2000?

Da $800 \cdot e^{0.05t} = 2000$ si ha $e^{0.05t} = 2.5$, quindi $0.05t = \ln 2.5$ e $t = 20 \ln 2.5 \approx 18.33$ anni.
:::

## Prendere i logaritmi di entrambi i membri

Il teorema richiede un'unica potenza. Quando ci sono due potenze con basi diverse, prendiamo il logaritmo di entrambi i membri. Poiché $\log$ è definito solo per numeri positivi, lo facciamo solo quando entrambi i membri sono positivi. Dato che $y = z$ implica $\log y = \log z$, e $\log y = \log z$ implica $y = 10^{\log y} = 10^{\log z} = z$, il passo porta a un'equazione equivalente.

::: example ex:xeq-two-bases
Risolvi $2^x = 3^{x - 1}$.

Entrambi i membri sono positivi. Prendiamo il logaritmo decimale e usiamo la terza proprietà:
$$ x \log 2 = (x - 1) \log 3. $$
È un'equazione di primo grado in $x$. Raccogliamo i termini con $x$: $x \left(\log 3 - \log 2\right) = \log 3$, quindi
$$ x = \frac{\log 3}{\log 3 - \log 2} = \frac{\log 3}{\log 1.5} \approx \frac{0.47712}{0.17609} \approx 2.710. $$
La @fig:xeq-two-bases mostra il punto d'intersezione.
:::

::: figure fig:xeq-two-bases {fig=s18-xeq-two-bases width=0.65}
Le curve $y = 2^x$ e $y = 3^{x - 1}$ si intersecano una volta, in $x \approx 2.710$, dove entrambe valgono circa 6.54. A destra, $3^{x - 1}$ cresce più rapidamente.
:::

::: example ex:xeq-ratio
Risolvi $2 \cdot 3^x = 5 \cdot 2^x$.

Dividi entrambi i membri per $2 \cdot 2^x > 0$: $\frac{3^x}{2^x} = \left(\frac{3}{2}\right)^x = \frac{5}{2}$. Ora il teorema si applica a un'unica potenza:
$$ x = \log_{1.5} 2.5 = \frac{\log 2.5}{\log 1.5} \approx 2.260. $$
:::

Il metodo dell'@ex:xeq-ratio è spesso più breve: raccogli tutte le potenze con $x$ in un solo membro come un'unica potenza, poi usa il @thm:xeq-solve.

::: pitfall pit:xeq-multiply-bases (Unire $a$ e $b$)
Mai risolve $3 \cdot 2^x = 50$ e scrive $6^x = 50$. Ma $3 \cdot 2^x$ non è $6^x$. L'esponente appartiene solo al 2. Per $x = 2$, $3 \cdot 2^2 = 12$ ma $6^2 = 36$. Dividi prima per $a$.
:::

::: pitfall pit:xeq-log-of-sum (Il logaritmo di una somma)
L'equazione $2^x + 2^x = 12$ non diventa $x \log 2 + x \log 2 = \log 12$, perché $\log (y + z)$ non è $\log y + \log z$. Raccogli prima: $2 \cdot 2^x = 12$, quindi $2^x = 6$ e $x = \log_2 6 \approx 2.585$.
:::

::: check chk:xeq-take-logs
1. Risolvi $4 \cdot 3^x = 100$. Dai la soluzione esatta e un decimale.
2. Risolvi $7 \cdot 0.9^x = -14$.
3. Risolvi $5^x = 2^{x + 3}$.
4. Un tè si raffredda secondo $T(t) = 20 + 70 e^{-0.04t}$, con $t$ in minuti. Quando il tè è a 50 gradi Celsius?
:::
