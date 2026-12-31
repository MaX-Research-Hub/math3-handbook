---
title: Tre tipi di convergenza
source: content/P1-probability/10-laws-of-large-numbers/01-lln-modes.md
source_hash: "39803435"
translator: agent
reviewed_by: ""
---

Una successione di numeri $a_n$ converge ad $a$ quando $|a_n - a|$ diventa piccolo e resta piccolo. Una successione di variabili aleatorie $X_n$ è una successione di funzioni su $\Omega$, e per ogni esito $\omega$ si ottiene una successione di numeri $X_n(\omega)$. Potremmo chiedere che $X_n(\omega) \to X(\omega)$ per ogni $\omega$. Per il lancio di monete questa richiesta è eccessiva. L'esito «tutte teste» appartiene a $\Omega$, e per questo esito la frazione di teste è 0 per ogni $n$. Quindi la frazione di teste non converge a $\frac12$ in ogni esito. Converge per la maggior parte degli esiti, in un senso che dobbiamo rendere preciso. La teoria delle probabilità usa tre tipi di convergenza, e questa sezione li definisce.

## Convergenza in probabilità

Il primo tipo chiede che un errore grande sia improbabile per ogni $n$ grande.

::: definition def:convergence-in-probability (Convergenza in probabilità)
Siano $X, X_1, X_2, \ldots$ variabili aleatorie su uno stesso spazio di probabilità. La successione **converge in probabilità** ad $X$ quando per ogni $\varepsilon > 0$,
$$ \mathbb{P}(|X_n - X| > \varepsilon) \to 0 \quad \text{per } n \to \infty . $$
Si scrive $X_n \xrightarrow{\mathbb{P}} X$.
:::

::: lean def:convergence-in-probability
:::

Sia $X_n$ uniforme su $[0, \frac1n]$. Allora $\mathbb{P}(|X_n - 0| > \varepsilon) = 0$ appena $\frac1n \le \varepsilon$, quindi $X_n \xrightarrow{\mathbb{P}} 0$. Sia $X_n$ uguale a $n$ con probabilità $\frac1n$ e a 0 altrimenti. Allora $\mathbb{P}(|X_n| > \varepsilon) \le \frac1n$, quindi di nuovo $X_n \xrightarrow{\mathbb{P}} 0$, anche se $\mathbb{E}[X_n] = 1$ per ogni $n$. La convergenza in probabilità non dice niente sulle medie: un valore grande con probabilità piccola non la disturba.

## Convergenza quasi certa

Il secondo tipo esamina tutta la successione $X_1(\omega), X_2(\omega), \ldots$ per un dato esito.

::: definition def:almost-sure-convergence (Convergenza quasi certa)
Siano $X, X_1, X_2, \ldots$ variabili aleatorie su uno stesso spazio di probabilità. La successione **converge quasi certamente** ad $X$ quando
$$ \mathbb{P}\big(\{\omega : X_n(\omega) \to X(\omega)\}\big) = 1 . $$
Si scrive $X_n \to X$ q.c., oppure $X_n \xrightarrow{\text{q.c.}} X$.
:::

::: lean def:almost-sure-convergence
:::

L'insieme nella definizione è un evento. Per la definizione di limite, $X_n(\omega) \to X(\omega)$ quando per ogni $k \ge 1$ esiste un $N$ tale che $|X_n(\omega) - X(\omega)| \le \frac1k$ per ogni $n \ge N$. Quindi
$$ \{X_n \to X\} = \bigcap_{k \ge 1} \bigcup_{N \ge 1} \bigcap_{n \ge N} \Big\{ |X_n - X| \le \tfrac1k \Big\} , $$
e unioni e intersezioni numerabili di eventi sono eventi (@def:sigma-algebra). Il suo complementare è l'evento per cui la successione non converge ad $X$.

Per il lancio di monete, la legge forte della @sec:lln-strong-law dice che la frazione di teste converge a $\frac12$ quasi certamente. L'esito «tutte teste» appartiene all'insieme eccezionale, e come questo molti altri esiti, per esempio tutte le successioni che hanno testa solo nelle posizioni $1, 4, 9, 16, \ldots$. Ma l'insieme eccezionale ha probabilità 0.

## Convergenza in distribuzione

Il terzo tipo confronta solo le distribuzioni. Non richiede che le variabili siano definite su uno stesso spazio di probabilità.

::: definition def:convergence-in-distribution (Convergenza in distribuzione)
Siano $X, X_1, X_2, \ldots$ variabili aleatorie con funzioni di ripartizione $F, F_1, F_2, \ldots$. La successione **converge in distribuzione** ad $X$ quando
$$ F_n(x) \to F(x) \quad \text{per ogni } x \text{ in cui } F \text{ è continua.} $$
Si scrive $X_n \xrightarrow{d} X$.
:::

::: lean def:convergence-in-distribution
:::

Perché solo nei punti di continuità? Sia $X_n = \frac1n$ e $X = 0$, come costanti. Ogni nozione sensata di convergenza dovrebbe dare $X_n \to X$. Ma $F_n(0) = \mathbb{P}(\frac1n \le 0) = 0$ per ogni $n$, mentre $F(0) = 1$. Il punto 0 è un salto di $F$, e la definizione lo ignora. Per ogni $x \ne 0$ si ha $F_n(x) \to F(x)$. Il Capitolo 11 studia a fondo la convergenza in distribuzione, perché il teorema del limite centrale è un enunciato di questo tipo.

## Come sono legati i tre tipi

::: proposition prop:as-implies-probability (La convergenza quasi certa implica quella in probabilità)
Se $X_n \to X$ quasi certamente, allora $X_n \xrightarrow{\mathbb{P}} X$.
:::

::: proof
Fissa $\varepsilon > 0$ e sia $A_N = \bigcup_{n \ge N} \{|X_n - X| > \varepsilon\}$, l'evento che qualche errore dopo il tempo $N$ sia maggiore di $\varepsilon$. Gli eventi $A_N$ decrescono. Se $\omega$ appartiene a ogni $A_N$, allora $|X_n(\omega) - X(\omega)| > \varepsilon$ per infiniti $n$, e $X_n(\omega) \not\to X(\omega)$. Quindi $\bigcap_N A_N \subseteq \{X_n \not\to X\}$, un evento di probabilità 0. Per la continuità della probabilità dall'alto (@thm:continuity-of-probability), $\mathbb{P}(A_N) \to \mathbb{P}(\bigcap_N A_N) = 0$. Poiché $\{|X_N - X| > \varepsilon\} \subseteq A_N$, anche $\mathbb{P}(|X_N - X| > \varepsilon) \to 0$.
:::

::: lean prop:as-implies-probability
:::

::: proposition prop:lln-probability-implies-distribution (La convergenza in probabilità implica quella in distribuzione)
Se $X_n \xrightarrow{\mathbb{P}} X$, allora $X_n \xrightarrow{d} X$.
:::

::: proof
Siano $F_n$ e $F$ le funzioni di ripartizione, sia $x$ un punto di continuità di $F$ e sia $\varepsilon > 0$. Se $X_n \le x$, allora $X \le x + \varepsilon$ oppure $|X_n - X| > \varepsilon$. Quindi
$$ F_n(x) \le F(x + \varepsilon) + \mathbb{P}(|X_n - X| > \varepsilon) . $$
Allo stesso modo, se $X \le x - \varepsilon$, allora $X_n \le x$ oppure $|X_n - X| > \varepsilon$, quindi $F(x - \varepsilon) \le F_n(x) + \mathbb{P}(|X_n - X| > \varepsilon)$. Fai tendere $n \to \infty$. Le probabilità di un errore grande tendono a 0, e
$$ F(x - \varepsilon) \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le F(x + \varepsilon) . $$
Ora fai tendere $\varepsilon \to 0$. Poiché $F$ è continua in $x$, il primo e l'ultimo membro tendono a $F(x)$, e quindi $F_n(x) \to F(x)$.
:::

::: lean prop:lln-probability-implies-distribution
:::

Le implicazioni inverse sono false. La @fig:lln-modes mostra le implicazioni e gli esempi che bloccano il ritorno indietro.

::: figure fig:lln-modes {fig=p1-modes-of-convergence width=0.9}
I tre tipi di convergenza. Una freccia piena è un'implicazione. Una freccia barrata è un'implicazione che non vale, con l'esempio che lo dimostra. La freccia tratteggiata vale sotto la condizione aggiuntiva indicata nella sua etichetta, che il @lem:lln-fast-convergence dimostra.
:::

::: example ex:lln-typewriter (La macchina da scrivere: in probabilità ma non quasi certamente)
Sia $\Omega = [0, 1]$ con la probabilità uniforme. Dividi $[0, 1]$ in 2 metà, poi in 4 quarti, poi in 8 ottavi, e così via, ed elenca i pezzi in questo ordine: $[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \ldots$. Sia $X_n$ l'indicatrice del pezzo numero $n$. La @fig:lln-typewriter mostra i primi pezzi. Il pezzo numero $n$ ha lunghezza $2^{-k}$, dove $2^k \le n + 1 < 2^{k+1}$. Quindi $\mathbb{P}(X_n > \varepsilon) \le 2^{-k} \to 0$ per ogni $\varepsilon \in (0, 1)$, e $X_n \xrightarrow{\mathbb{P}} 0$.

Ma ogni $\omega \in [0, 1]$ appartiene ad almeno un pezzo di ogni generazione. Quindi $X_n(\omega) = 1$ per infiniti $n$, e $X_n(\omega) = 0$ per infiniti $n$, poiché ogni generazione a partire dalla seconda ha pezzi che non contengono $\omega$. La successione $X_n(\omega)$ non converge per nessun $\omega$. Un blocco di lunghezza piccola percorre l'intervallo più e più volte, come la testa di una macchina da scrivere, e colpisce ogni punto a ogni passaggio.
:::

::: figure fig:lln-typewriter {fig=p1-typewriter width=1}
La successione della macchina da scrivere. Ogni riga è un $X_n$: la barra colorata è l'insieme dove $X_n = 1$. Le barre diventano più corte, quindi $\mathbb{P}(X_n = 1) \to 0$. Ma ogni generazione percorre tutto $[0, 1]$, quindi la linea verticale grigia in $\omega = 0.6$ incontra una barra in ogni generazione, e $X_n(0.6)$ non converge.
:::

::: example ex:lln-flip (In distribuzione ma non in probabilità)
Sia $X$ uguale a 0 o 1 con probabilità $\frac12$ ognuna, e sia $X_n = 1 - X$ per ogni $n$. Allora $X_n$ ha la stessa distribuzione di $X$, quindi $F_n = F$ e $X_n \xrightarrow{d} X$. Ma $|X_n - X| = 1$ in ogni esito, quindi $X_n$ non converge ad $X$ in probabilità. La convergenza in distribuzione vede solo le distribuzioni, non i valori in ogni esito.
:::

C'è un modo per tornare indietro dalla convergenza in probabilità. Se le probabilità di un errore grande tendono a 0 così in fretta che la loro somma è finita, la convergenza è quasi certa. Questo è lo strumento per la legge forte.

::: lemma lem:lln-fast-convergence (Convergenza rapida in probabilità)
Siano $X, X_1, X_2, \ldots$ variabili aleatorie su uno stesso spazio di probabilità. Se $\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$ per ogni $\varepsilon > 0$, allora $X_n \to X$ quasi certamente.
:::

::: proof
Fissa $k \ge 1$ e sia $B_k$ l'evento che $|X_n - X| > \frac1k$ per infiniti $n$. Per il primo lemma di Borel e Cantelli (@thm:borel-cantelli-first), $\mathbb{P}(B_k) = 0$. Sia $B = \bigcup_k B_k$. Per la disuguaglianza di Boole (@thm:union-bound), $\mathbb{P}(B) \le \sum_k \mathbb{P}(B_k) = 0$. Se $\omega \notin B$, allora per ogni $k$ solo un numero finito di $n$ soddisfa $|X_n(\omega) - X(\omega)| > \frac1k$. Quindi $X_n(\omega) \to X(\omega)$, e questo vale fuori da un evento di probabilità 0.
:::

::: lean lem:lln-fast-convergence
:::

::: pitfall pit:lln-same-space (Due variabili su uno stesso spazio)
La convergenza in probabilità e la convergenza quasi certa confrontano i valori $X_n(\omega)$ e $X(\omega)$ nello stesso esito, quindi tutte le variabili devono essere definite su uno stesso spazio di probabilità. La convergenza in distribuzione confronta solo le funzioni di ripartizione. «Il numero di teste in $n$ lanci, standardizzato, converge in distribuzione a una variabile normale» ha senso. «Converge in probabilità a una variabile normale» no, finché non diciamo quale variabile normale, su quale spazio.
:::

::: check chk:lln-modes
1. Sia $X_n$ uniforme su $[-\frac1n, \frac1n]$. $X_n$ converge in probabilità? A quale limite?
2. Sia $X_n = X + \frac{1}{n}$ per una variabile aleatoria $X$. Dimostra che $X_n \to X$ quasi certamente.
3. Nell'@ex:lln-typewriter, trova tutti gli $n$ con $X_n(0.6) = 1$ tra le prime 14 variabili.
:::
