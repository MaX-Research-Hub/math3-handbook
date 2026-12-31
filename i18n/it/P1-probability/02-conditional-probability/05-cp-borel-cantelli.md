---
title: I lemmi di Borel e Cantelli
source: content/P1-probability/02-conditional-probability/05-cp-borel-cantelli.md
source_hash: "6aa91d29"
translator: agent
reviewed_by: ""
---

Ecco due giochi con infiniti lanci. Nel primo gioco, il lancio $n$ usa una moneta che mostra testa con probabilità $1/n^2$. Nel secondo, il lancio $n$ usa una moneta con probabilità $1/n$. I lanci sono indipendenti. In tutti e due i giochi la probabilità di testa tende a $0$. Da un certo punto in poi le teste finiscono, o continuano per sempre?

La @fig:cp-borel-cantelli mostra venti simulazioni di ogni gioco, fino al lancio 200. Nel primo gioco le teste arrivano presto e poi finiscono. Nel secondo gioco si fanno più rare, ma non finiscono. I due lemmi di questa sezione dimostrano che è proprio ciò che accade con probabilità 1. La differenza sta nella serie $\sum 1/n^2$, che converge, e la serie $\sum 1/n$, che diverge (N1, Capitolo 4).

::: figure fig:cp-borel-cantelli {fig=p1-borel-cantelli width=1}
Venti simulazioni di ogni gioco, una per riga, con un punto per ogni testa tra i primi 200 lanci. (a) $\mathbb{P}(\text{testa al lancio } n) = 1/n^2$: la somma delle probabilità è finita e in ogni simulazione le teste finiscono dopo pochi lanci. (b) $\mathbb{P}(\text{testa al lancio } n) = 1/n$: la somma è infinita e le teste continuano a comparire.
:::

## Infinite volte {#sec:cp-infinitely-often}

Siano $A_1, A_2, \dots$ eventi. Vogliamo l'evento «si verificano infiniti $A_n$». Un esito $\omega$ appartiene a infiniti $A_n$ esattamente quando, per ogni $m$, appartiene a qualche $A_n$ con $n \ge m$: non esiste un ultimo $n$ tale che $\omega \in A_n$. Questo traduce le parole in unioni e intersezioni.

::: definition def:limsup-events (Limite superiore di eventi)
Siano $A_1, A_2, \dots$ eventi. Il **limite superiore degli eventi** $A_n$ è
$$\limsup_{n \to \infty} A_n = \bigcap_{m=1}^{\infty} \bigcup_{n=m}^{\infty} A_n.$$
:::

::: lean def:limsup-events
:::

::: proposition prop:cp-limsup-infinitely-often (Il limite superiore vuol dire «infinite volte»)
Un esito $\omega$ appartiene a $\limsup_n A_n$ esattamente quando $\omega \in A_n$ per infiniti $n$. Quindi leggiamo $\limsup_n A_n$ come «$A_n$ si verifica infinite volte».
:::

::: proof
Se $\omega$ appartiene ad $A_n$ per infiniti $n$, allora per ogni $m$ uno di questi $n$ è almeno $m$, quindi $\omega \in \bigcup_{n \ge m} A_n$ per ogni $m$, e $\omega$ appartiene all'intersezione. Se $\omega$ appartiene ad $A_n$ solo per un numero finito di $n$, sia $N$ maggiore di tutti questi. Allora $\omega \notin \bigcup_{n \ge N} A_n$, quindi $\omega$ non appartiene all'intersezione.
:::

::: lean prop:cp-limsup-infinitely-often
:::

L'insieme $\limsup A_n$ è un evento, perché una $\sigma$-algebra è chiusa rispetto a unioni numerabili e intersezioni numerabili. Le unioni $U_m = \bigcup_{n \ge m} A_n$ decrescono al crescere di $m$, e la loro intersezione è $\limsup A_n$. Quindi per la continuità della probabilità dall'alto (Capitolo 1),
$$\mathbb{P}\big(\limsup_{n \to \infty} A_n\big) = \lim_{m \to \infty} \mathbb{P}(U_m).$$
Il complementare di $\limsup A_n$ è l'evento in cui solo un numero finito di $A_n$ si verifica: $\bigcup_{m} \bigcap_{n \ge m} A_n^c$, «da un certo $m$ in poi, nessun $A_n$ si verifica».

## Il primo lemma {#sec:cp-first-lemma}

::: theorem thm:borel-cantelli-first (Il primo lemma di Borel e Cantelli)
Siano $A_1, A_2, \dots$ eventi con $\sum_{n=1}^{\infty} \mathbb{P}(A_n) < \infty$. Allora $\mathbb{P}(\limsup_n A_n) = 0$: con probabilità 1, si verifica solo un numero finito di eventi $A_n$.
:::

::: proof
Per ogni $m$, l'evento $\limsup_n A_n$ è contenuto in $U_m = \bigcup_{n \ge m} A_n$. Per la monotonia e la disuguaglianza di Boole per una quantità numerabile di eventi (Capitolo 1),
$$\mathbb{P}\big(\limsup_n A_n\big) \le \mathbb{P}(U_m) \le \sum_{n=m}^{\infty} \mathbb{P}(A_n).$$
Il secondo membro è la coda di una serie convergente, quindi tende a $0$ al crescere di $m$ (N1, Capitolo 4). Il primo membro non dipende da $m$, quindi è $0$.
:::

::: lean thm:borel-cantelli-first
:::

Il primo lemma non richiede indipendenza. Nel primo gioco, $\sum 1/n^2 = \pi^2/6$ è finita, quindi con probabilità 1 esce solo un numero finito di teste.

::: example ex:cp-long-runs (Serie lunghe di teste)
Lancia una moneta equilibrata all'infinito. Sia $A_n$ l'evento «gli $n$ lanci $n, n+1, \dots, 2n-1$ danno tutti testa». Allora $\mathbb{P}(A_n) = 2^{-n}$ e $\sum 2^{-n} = 1$. Per il primo lemma, con probabilità 1 si verifica solo un numero finito di $A_n$. Le sequenze di lanci si sovrappongono, quindi gli eventi non sono indipendenti, e il lemma non richiede che lo siano.
:::

## Il secondo lemma {#sec:cp-second-lemma}

Il viceversa del primo lemma non vale senza indipendenza. Prendi un evento $A$ con $\mathbb{P}(A) = 1/2$ e poni $A_n = A$ per ogni $n$. Allora $\sum \mathbb{P}(A_n) = \infty$, ma $\limsup A_n = A$ ha probabilità $1/2$, non $1$. Con l'indipendenza il viceversa vale. Nella dimostrazione usiamo la disuguaglianza
$$1 - x \le e^{-x} \quad \text{per ogni reale } x.$$
Per dimostrarla, poni $g(x) = e^{-x} - 1 + x$. Allora $g(0) = 0$ e $g'(x) = 1 - e^{-x}$, che è negativa per $x < 0$ e positiva per $x > 0$. Quindi $g$ decresce fino al valore $0$ in $x = 0$ e cresce dopo, e $g(x) \ge 0$ per ogni $x$.

::: theorem thm:borel-cantelli-second (Il secondo lemma di Borel e Cantelli)
Siano $A_1, A_2, \dots$ eventi mutuamente indipendenti con $\sum_{n=1}^{\infty} \mathbb{P}(A_n) = \infty$. Allora $\mathbb{P}(\limsup_n A_n) = 1$: con probabilità 1, si verificano infiniti eventi $A_n$.
:::

::: proof
Mostriamo che il complementare $\bigcup_{m} \bigcap_{n \ge m} A_n^c$ ha probabilità $0$. Per la disuguaglianza di Boole basta mostrare che $\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = 0$ per ogni $m$.

Fissa $m$, e sia $N \ge m$. Per la @prop:cp-independent-complements gli eventi $A_n^c$ sono mutuamente indipendenti, quindi
$$\mathbb{P}\Big(\bigcap_{n=m}^{N} A_n^c\Big) = \prod_{n=m}^{N} \big(1 - \mathbb{P}(A_n)\big) \le \prod_{n=m}^{N} e^{-\mathbb{P}(A_n)} = \exp\Big(-\sum_{n=m}^{N} \mathbb{P}(A_n)\Big).$$
La serie diverge, quindi le sue somme parziali da $m$ a $N$ tendono a $\infty$ per $N \to \infty$, e il secondo membro tende a $0$. Gli eventi $\bigcap_{n=m}^{N} A_n^c$ si restringono al crescere di $N$, e la loro intersezione è $\bigcap_{n \ge m} A_n^c$. Per la continuità dall'alto della probabilità, $\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = \lim_{N} \mathbb{P}\big(\bigcap_{n=m}^{N} A_n^c\big) = 0$.
:::

::: lean thm:borel-cantelli-second
:::

Nel secondo gioco i lanci sono indipendenti e $\sum 1/n = \infty$, quindi con probabilità 1 escono infinite teste. I due lemmi insieme danno una regola netta per eventi indipendenti: se ne verificano infiniti con probabilità $0$ oppure $1$, a seconda che $\sum \mathbb{P}(A_n)$ sia finita o infinita.

::: example ex:cp-monkey (Una scimmia alla macchina da scrivere)
Una scimmia batte all'infinito su una macchina da scrivere con 26 tasti. Ogni battuta colpisce ogni tasto con probabilità $1/26$, indipendentemente dalle altre battute. La parola MATH appare nel testo, e quante volte?

Dividi il testo in blocchi di quattro lettere: lettere da 1 a 4, lettere da 5 a 8, e così via. Sia $A_k$ l'evento «il blocco $k$ compone MATH». I blocchi usano insiemi di battute disgiunti, quindi gli eventi $A_k$ sono mutuamente indipendenti (lo dimostriamo nell'@exr:cp-blocks), e $\mathbb{P}(A_k) = 26^{-4} = 1/456976$ per ogni $k$. La somma di questi numeri positivi uguali è infinita. Per il secondo lemma, con probabilità 1 la parola MATH riempie infiniti blocchi. La @fig:cp-infinite-monkey mostra la divisione in blocchi. La parola può anche apparire a cavallo di due blocchi; questi casi in più possono solo aumentare il conteggio.
:::

::: figure fig:cp-infinite-monkey (Un testo casuale diviso in blocchi di quattro lettere) {fig=p1-infinite-monkey width=1}
Un testo casuale diviso in blocchi di quattro lettere. Gli eventi «il blocco $k$ compone MATH» usano lettere disgiunte, quindi sono indipendenti, ognuno con probabilità $26^{-4}$. La somma delle loro probabilità è infinita, e il secondo lemma dice che MATH riempie infiniti blocchi.
:::

Lo stesso ragionamento funziona per qualsiasi parola finita, per esempio il testo di un libro, purché le battute siano indipendenti e ogni tasto abbia probabilità positiva. L'attesa è lunga. Per MATH è circa $26^4$, quasi mezzo milione di lettere; per un libro è molto più lunga dell'età dell'universo. Ma con probabilità 1 la parola arriva, e poi arriva ancora.

::: pitfall (Attenzione)
Il secondo lemma richiede l'indipendenza. Un errore comune è applicarlo a eventi che non sono indipendenti, come $A_n = \{U < 1/n\}$ per un singolo punto uniforme $U$ in $[0, 1]$. Qui $\sum \mathbb{P}(A_n) = \sum 1/n = \infty$, ma un esito con $U > 0$ appartiene solo a un numero finito di $A_n$, e $\mathbb{P}(U = 0) = 0$. Quindi $\mathbb{P}(\limsup A_n) = 0$.
:::

::: check chk:cp-borel-cantelli
1. Degli eventi indipendenti hanno $\mathbb{P}(A_n) = 1/n^{3/2}$. Se ne verificano infiniti?
2. Degli eventi indipendenti hanno $\mathbb{P}(A_n) = 1/\sqrt{n}$. Se ne verificano infiniti? E se gli eventi non sono indipendenti?
3. Scrivi l'evento «si verificano tutti gli $A_n$ tranne un numero finito» con unioni e intersezioni.
:::
