---
title: La formula della coda
source: content/P1-probability/04-expectation/08-exp-tail.md
source_hash: "09ad515f"
translator: agent
reviewed_by: ""
---

Sia $N$ il numero di lanci fino alla prima testa di una moneta equilibrata. Nella @sec:exp-discrete abbiamo trovato $\mathbb{E}[N] = 2$ con un prodotto di Cauchy. Ecco un metodo più breve. Scrivi $N$ come somma di indicatrici: $N = \sum_{n \ge 1} \mathbf{1}_{\{N \ge n\}}$, perché valgono 1 le indicatrici con $n = 1, \ldots, N$ e solo quelle. I primi $n - 1$ lanci danno croce con probabilità $2^{-(n-1)}$, quindi
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) = 1 + \tfrac12 + \tfrac14 + \cdots = 2 . $$
Il passaggio dalla somma delle indicatrici alla somma delle probabilità è la linearità per infiniti termini, e richiede una dimostrazione. Questa sezione ne dà una, e dà la stessa formula per variabili con densità.

## La formula

::: proposition prop:tail-formula (La formula della coda)
1. Sia $N$ una variabile aleatoria a valori in $\{0, 1, 2, \ldots\}$. Allora, in $[0, \infty]$,
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) . $$
2. Sia $X \ge 0$ con densità continua a tratti $f$ e funzione di ripartizione $F$. Allora, in $[0, \infty]$,
$$ \mathbb{E}[X] = \int_0^\infty \big(1 - F(x)\big) \, dx = \int_0^\infty \mathbb{P}(X > x) \, dx . $$
:::

::: proof
Parte 1. Sia $p(k) = \mathbb{P}(N = k)$. Allora $\mathbb{P}(N \ge n) = \sum_{k \ge n} p(k)$, per additività numerabile. Tutti i termini $p(k)$ con $1 \le n \le k$ sono non negativi, e una somma di termini non negativi può essere raggruppata in qualsiasi modo. Raggruppa prima per $n$ e poi per $k$:
$$ \sum_{n=1}^{\infty} \sum_{k=n}^{\infty} p(k) = \sum_{k=1}^{\infty} \sum_{n=1}^{k} p(k) = \sum_{k=1}^{\infty} k \, p(k) = \mathbb{E}[N] . $$

Parte 2. La funzione di ripartizione $F$ è continua, e $F' = f$ in ogni punto dove $f$ è continua (N1, Capitolo 11). Su ogni tratto dove $f$ è continua, la derivata di $-x(1 - F(x))$ è $x f(x) - (1 - F(x))$. Integra sui tratti di $[0, M]$. I termini di bordo dei tratti contigui si cancellano, poiché $F$ è continua, e si ottiene
$$ \int_0^M x f(x) \, dx = \int_0^M \big(1 - F(x)\big) \, dx - M \big(1 - F(M)\big) . $$
Se $\mathbb{E}[X] < \infty$, allora $M (1 - F(M)) = \int_M^\infty M f(x) \, dx \le \int_M^\infty x f(x) \, dx$, che tende a 0 per $M \to \infty$. Quindi i due integrali su $[0, M]$ hanno lo stesso limite. Se $\mathbb{E}[X] = \infty$, allora $\int_0^M (1 - F) \ge \int_0^M x f(x) \, dx \to \infty$, e tutti e due i membri sono $\infty$.
:::

::: lean prop:tail-formula
:::

La formula vale per ogni variabile aleatoria $X \ge 0$: $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$; la dimostrazione generale è in N6. La @fig:exp-tail-formula mostra il significato. L'area tra il grafico di $F$ e la retta $y = 1$ è la media. Nel caso discreto, dividi quest'area in colonne di larghezza 1: la colonna su $[n - 1, n)$ ha altezza $\mathbb{P}(N \ge n)$. Dividila invece in righe: la riga al salto di $F$ in $k$ ha altezza $p(k)$ e lunghezza $k$. I due modi di sommare l'area sono i due membri della dimostrazione della parte 1.

::: figure fig:exp-tail-formula {fig=p1-tail-formula width=1}
La media come area sopra la funzione di ripartizione e sotto 1. (a) La prima testa con una moneta equilibrata: l'area in grigio è $\sum_n \mathbb{P}(N \ge n) = 2$, divisa in colonne. (b) La legge esponenziale di parametro 1: l'area tra $F(x) = 1 - e^{-x}$ e 1 è $\int_0^\infty e^{-x} \, dx = 1$.
:::

## Esempi

::: example ex:exp-tail-examples (Medie dalle code)
1. La prima testa con probabilità di testa $q$: $\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$, quindi $\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n-1} = \frac1q$, per la serie geometrica. Questo è il risultato della @sec:exp-discrete senza il prodotto di Cauchy.
2. Esponenziale di parametro $\lambda$: $\mathbb{P}(X > x) = e^{-\lambda x}$, quindi $\mathbb{E}[X] = \int_0^\infty e^{-\lambda x} \, dx = \frac1\lambda$, senza integrazione per parti.
3. Il massimo $M$ di due dadi: $\mathbb{P}(M \ge n) = 1 - \frac{(n-1)^2}{36}$ per $n = 1, \ldots, 6$, quindi $\mathbb{E}[M] = 6 - \frac{0 + 1 + 4 + 9 + 16 + 25}{36} = \frac{161}{36}$, come nell'@ex:exp-two-dice.
:::

Per una variabile con tutti e due i segni, applica la formula a $X^+$ e $X^-$. Si ottiene $\mathbb{E}[X] = \int_0^\infty (1 - F(x)) \, dx - \int_{-\infty}^0 F(x) \, dx$ quando tutti e due gli integrali sono finiti: l'area sopra $F$ a destra meno l'area sotto $F$ a sinistra.

## Il gioco di San Pietroburgo

Un casinò offre un gioco. Si lancia una moneta equilibrata fino alla prima testa. Se la testa esce al lancio $N$, vinci $Y = 2^N$ euro. Qual è un prezzo equo (@fig:exp-st-petersburg)? Daniel Bernoulli pubblicò il problema nel 1738, negli Atti dell'accademia di San Pietroburgo [@bernoulli1738]. Il premio $2^n$ ha probabilità $2^{-n}$, quindi ogni lancio aggiunge 1 euro alla media:
$$ \mathbb{E}[Y] = \sum_{n=1}^{\infty} 2^n \cdot 2^{-n} = 1 + 1 + 1 + \cdots = \infty . $$
Con le code: per $2^{k-1} < y \le 2^k$, l'evento $Y \ge y$ è l'evento $N \ge k$, con probabilità $2^{1-k}$. Quindi $\frac1y < \mathbb{P}(Y \ge y) \le \frac2y$, e l'area sotto la coda diverge come l'integrale di $\frac1y$.

::: figure fig:exp-st-petersburg {fig=p1-st-petersburg width=1}
Il gioco di San Pietroburgo. (a) Le probabilità $2^{-n}$ dei premi $2^n$ (barre) e i contributi $2^n \cdot 2^{-n} = 1$ di questi premi alla media (punti): le somme parziali della media crescono senza limite. (b) Il premio medio dei primi $n$ giochi in una simulazione (colore), rispetto a $\log_2 n$ (in grigio). La media cresce con $n$ e salta a ogni premio grande e raro.
:::

Quindi nessun prezzo finito è equo nel senso dell'introduzione di questo capitolo. Eppure pochi sono disposti a pagare anche solo 20 euro per giocare. La risposta di Bernoulli fu di valutare il denaro secondo il suo logaritmo, non secondo la somma: la media di $\log_2 Y = N$ è 2, un numero modesto. Una seconda risposta considera il casinò. Un casinò con $2^{30}$ euro, circa un miliardo, non può pagare di più. Il premio $\min(2^N, 2^{30})$ ha media $\sum_{n=1}^{30} 1 + 2^{30} \cdot 2^{-30} = 31$ euro. Una terza risposta, di William Feller nel 1945 [@feller1945], chiede quale prezzo per $n$ giochi sia equo a lungo andare. È circa $\log_2 n$ euro per ogni gioco, come mostra l'@exr:exp-st-petersburg. La @fig:exp-st-petersburg (b) confronta il premio medio con $\log_2 n$.

::: pitfall pit:exp-tail-index (Da dove parte la somma della coda)
La somma nella parte 1 parte da $n = 1$, con $\mathbb{P}(N \ge 1)$. Una somma che parte da $n = 0$ aggiunge $\mathbb{P}(N \ge 0) = 1$, e dà $\mathbb{E}[N] + 1$. Una forma equivalente è $\mathbb{E}[N] = \sum_{n \ge 0} \mathbb{P}(N > n)$. Inoltre, la parte 1 è per valori in $\{0, 1, 2, \ldots\}$: per altri valori usa la parte 2 o la forma generale.
:::

::: check chk:exp-tail
1. Usa la formula della coda per trovare la media di un dado equilibrato.
2. Sia $X \ge 0$ con $\mathbb{P}(X > x) = (1 + x)^{-2}$ per $x \ge 0$. Trova $\mathbb{E}[X]$. La stessa formula con esponente 1 dà una media finita?
3. Nel gioco di San Pietroburgo con un casinò che può pagare al massimo $2^{20}$ euro, trova il premio medio.
:::
