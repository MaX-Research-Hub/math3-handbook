---
title: "I due logaritmi della calcolatrice"
source: content/S18-exponentials-and-logarithms/07-logarithms/03-logd-common-natural.md
source_hash: "8b94d984"
translator: agent
reviewed_by: ""
---

Ogni base $b > 0$ con $b \ne 1$ determina un logaritmo. Due basi sono speciali. La base 10 è adatta al nostro modo di scrivere i numeri, e la base $e$ del Capitolo 6 è adatta all'analisi. Ognuna ha il proprio tasto sulla calcolatrice.

## Il logaritmo decimale

::: definition def:logd-common (Logaritmo decimale)
Il **logaritmo decimale** di un numero $y > 0$ è il suo logaritmo in base 10. Lo scriviamo $\log y$, senza indicare la base:
$$\log y = \log_{10} y.$$
:::

I logaritmi decimali delle potenze di 10 sono numeri interi: $\log 10^k = k$, per la @prop:logd-cancel. Quindi $\log 1000 = 3$, $\log 1 = 0$ e $\log 0.01 = -2$. Tra due potenze di 10 il logaritmo decimale è compreso tra due interi. Per esempio, $10 < 50 < 100$, quindi $1 < \log 50 < 2$. Una calcolatrice dà $\log 50 \approx 1.699$.

La @fig:logd-common mostra il logaritmo decimale come una scala. I numeri $1, 10, 100, 1000$ sono equidistanti. I numeri intermedi si addensano verso l'estremità destra di ogni passo.

::: figure fig:logd-common {fig=s18-logd-common width=1}
Una scala di logaritmi decimali. Ogni numero $y$ si trova alla distanza $\log y$ dall'estremità sinistra. Le potenze $1, 10, 100, 1000$ sono a $0, 1, 2, 3$. I numeri $2, 3, \ldots, 9$ si trovano a $\log 2 \approx 0.301$, $\log 3 \approx 0.477$, e così via, sempre più vicini tra loro.
:::

Il valore $\log 2 \approx 0.301$ si può trovare senza calcolatrice. Poiché $2^{10} = 1024$ è un po' più di $10^3 = 1000$, la potenza $2^{10}$ è vicina a $10^3$, e quindi $2$ è vicino a $10^{0.3}$. Infatti $10^{0.3} < 2$, perché $10^3 < 2^{10}$ (@prop:logd-compare). Quindi $\log 2$ è un po' più di $0.3$.

## Il numero di cifre

La notazione scientifica (S15) scrive un numero positivo come $a \cdot 10^k$ con $1 \le a < 10$ e $k$ intero. Il logaritmo decimale dà direttamente l'esponente $k$, e quindi conta le cifre di un numero intero.

::: proposition prop:logd-digits (Il numero di cifre)
Sia $n \ge 1$ un numero intero, e sia $k$ il numero intero tale che $k \le \log n < k + 1$. Allora $n$ ha esattamente $k + 1$ cifre.
:::

::: proof
Un numero intero $n$ ha esattamente $k + 1$ cifre quando $10^k \le n < 10^{k+1}$. Il numero più piccolo con $k + 1$ cifre è $10^k$, un 1 seguito da $k$ zeri, e il più grande è $10^{k+1} - 1$. Mostriamo quindi che $k \le \log n < k + 1$ implica $10^k \le n < 10^{k+1}$.

Per la @prop:logd-cancel, $n = 10^{\log n}$. La regola d'ordine per la base 10 (@prop:rexp-order-real) trasforma $k \le \log n$ in $10^k \le 10^{\log n} = n$, e $\log n < k + 1$ in $n < 10^{k+1}$.
:::

In parole: il numero di cifre di $n$ è la parte intera di $\log n$, più 1. Per esempio, $\log 365 \approx 2.56$, e 365 ha 3 cifre. La @fig:logd-digits mostra la regola come una scala a gradini.

::: figure fig:logd-digits {fig=s18-logd-digits width=0.85}
Il numero di cifre di $n$ in funzione di $\log n$. Il conteggio salta di 1 ogni volta che $\log n$ supera un intero, a $n = 10$, $100$, $1000$ e $10\,000$. Tra un salto e l'altro il conteggio resta invariato.
:::

::: example ex:logd-power-digits
Quante cifre ha $2^{100}$? Poiché $2 = 10^{\log 2}$, la proprietà della potenza di potenza dà $2^{100} = 10^{100 \log 2}$. Quindi $\log 2^{100} = 100 \log 2$, per la @prop:logd-cancel. Con $\log 2 = 0.30103\ldots$ si ottiene $\log 2^{100} = 30.103\ldots$ La parte intera è 30, quindi $2^{100}$ ha 31 cifre. Infatti $2^{100} = 1\,267\,650\,600\,228\,229\,401\,496\,703\,205\,376$.
:::

Gli stessi passi contano le cifre di numeri troppo grandi per qualsiasi schermo. Nel 2024 il numero primo più grande noto era $2^{136\,279\,841} - 1$. Il suo logaritmo decimale è un po' meno di $136\,279\,841 \cdot \log 2 \approx 41\,024\,319.95$, e la sua parte intera è $41\,024\,319$. Quindi il numero primo ha $41\,024\,320$ cifre.

::: pitfall pit:logd-digits-round
Uno studente dice: «$\log 2^{100} \approx 30.1$, quindi $2^{100}$ ha 30 cifre.» Il numero di cifre è la parte intera del logaritmo più 1, non il logaritmo arrotondato. Il numero 10 stesso ha $\log 10 = 1$ e 2 cifre. Controlla la regola su casi piccoli.
:::

## Il logaritmo naturale

::: definition def:logd-natural (Logaritmo naturale)
Il **logaritmo naturale** di un numero $y > 0$ è il suo logaritmo in base $e$. Lo scriviamo $\ln y$:
$$\ln y = \log_e y.$$
:::

Quindi $\ln y = x$ significa $e^x = y$. In particolare $\ln 1 = 0$, $\ln e = 1$ e $\ln e^x = x$ per ogni numero reale $x$, per la @prop:logd-cancel. La funzione esponenziale naturale del Capitolo 6, scritta anche $\exp x$, e il logaritmo naturale si annullano a vicenda. Una calcolatrice dà $\ln 2 \approx 0.693$, $\ln 3 \approx 1.099$ e $\ln 10 \approx 2.303$. Le lettere «ln» stanno per le parole latine *logarithmus naturalis*, logaritmo naturale.

## La pendenza di 2 alla x

Il Capitolo 6 ha trovato la pendenza di $y = e^x$ nel punto $(0, 1)$: è 1. Per la base 2, le corde da $(0, 1)$ a $(h, 2^h)$ hanno pendenze che si avvicinano a $0.693$.

| $h$ | 1 | 0.5 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 1 | 0.828 | 0.718 | 0.696 | 0.6934 |

Il logaritmo naturale spiega questo numero. Poiché $2 = e^{\ln 2}$, ogni potenza di 2 è una potenza di $e$: $2^h = \left(e^{\ln 2}\right)^h = e^{h \ln 2}$. Quindi il grafico di $2^x$ è il grafico di $e^x$ con l'asse $x$ dilatato, e la sua pendenza in $(0, 1)$ è $\ln 2$ volte la pendenza di $e^x$. La proposizione seguente precisa questo fatto per una successione di corde.

::: proposition prop:logd-slope (Le corde di b alla x in (0, 1))
Sia $b > 1$ e $c = \ln b$. Per ogni numero intero $k \ge 2$, poni $h = \frac{1}{kc}$. Allora
$$c < \frac{b^h - 1}{h} < c \cdot \frac{k}{k - 1}.$$
:::

::: proof
Per la @prop:logd-cancel, $b = e^c$. Se $c \le 0$, la regola d'ordine darebbe $b = e^c \le e^0 = 1$. Quindi $c > 0$ e $h > 0$. La proprietà della potenza di potenza dà $b^h = e^{ch} = e^{1/k}$. Per la @prop:enum-chord con il passo $\frac{1}{k}$,
$$1 + \frac{1}{k} < e^{1/k} < \frac{k}{k - 1}.$$
Sottraiamo 1: $\frac{1}{k} < b^h - 1 < \frac{1}{k - 1}$. Dividiamo per $h = \frac{1}{kc}$, il che equivale a moltiplicare per $kc$: $c < \frac{b^h - 1}{h} < \frac{kc}{k - 1}$.
:::

Al crescere di $k$, il fattore $\frac{k}{k-1}$ si avvicina a 1, ed entrambe le stime si avvicinano a $\ln b$. Quindi la pendenza di $y = b^x$ in $(0, 1)$ è $\ln b$: circa $0.693$ per la base 2 e circa $1.099$ per la base 3, come promesso nel Capitolo 6. La @fig:logd-slope mostra le corde. N1, *Analisi*, dimostra che tutte le corde, non solo queste, danno lo stesso limite.

::: figure fig:logd-slope {fig=s18-logd-slope width=0.85}
Le corde di $y = 2^x$ da $(0, 1)$ ai punti corrispondenti a $h = 1$, $\frac{1}{2}$ e $\frac{1}{4}$, con le pendenze $1$, $0.83$ e $0.76$. La retta tratteggiata per $(0, 1)$ ha pendenza $\ln 2 \approx 0.693$. Tocca la curva in $(0, 1)$.
:::

::: check chk:logd-common-natural
1. Calcola $\log 100\,000$, $\log 0.001$, $\ln e^5$ e $\ln 1$.
2. Tra quali due numeri interi si trova $\log 4321$? Quante cifre ha 4321?
3. Dato $\log 3 \approx 0.4771$, quante cifre ha $3^{50}$?
4. $\ln 10$ è maggiore o minore di $\log 10$? Spiega perché.
:::
