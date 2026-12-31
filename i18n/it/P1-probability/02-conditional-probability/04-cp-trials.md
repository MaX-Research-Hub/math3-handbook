---
title: Prove indipendenti
source: content/P1-probability/02-conditional-probability/04-cp-trials.md
source_hash: "1a9b3adc"
translator: agent
reviewed_by: ""
---

Un giocatore guarda una roulette dare il rosso dieci volte di seguito e punta sul nero, perché «ormai deve uscire il nero». Il nostro modello della ruota dice che i lanci sono indipendenti. Allora i dieci rossi non cambiano niente, e il nero ha la stessa probabilità che aveva al primo lancio. Per dirlo in modo preciso ci serve un modello con infiniti lanci, tutti indipendenti. Nel Capitolo 1 abbiamo incontrato un modello così per il lancio di una moneta. Questa sezione dice che cosa significa lì l'indipendenza, e ci fa i calcoli.

## Il modello {#sec:cp-coin-model}

Fissa un numero $p$ con $0 < p < 1$, la probabilità di testa. Un esito è una successione infinita $\omega = (\omega_1, \omega_2, \dots)$ di zeri e uni, dove $\omega_n = 1$ significa testa al lancio $n$. Quindi $\Omega = \{0, 1\}^{\mathbb{N}_{\ge 1}}$, l'insieme di tutte queste successioni. Per una parola finita $a_1 a_2 \dots a_n$ di zeri e uni, l'insieme
$$[a_1 \dots a_n] = \{\omega \in \Omega : \omega_1 = a_1, \dots, \omega_n = a_n\}$$
contiene gli esiti che iniziano con questa parola. I primi $n$ lanci danno la parola, e il resto è libero. Se i lanci sono indipendenti, la probabilità di questo insieme deve essere
$$\mathbb{P}([a_1 \dots a_n]) = p^{k} (1 - p)^{n - k}, \quad \text{dove } k = a_1 + \dots + a_n \text{ è il numero di teste.}$$

::: theorem thm:cp-coin-tossing (Il modello degli infiniti lanci di una moneta)
Sia $\mathcal{F}$ la più piccola $\sigma$-algebra su $\Omega = \{0, 1\}^{\mathbb{N}_{\ge 1}}$ che contiene tutti gli insiemi $[a_1 \dots a_n]$. Esiste una e una sola misura di probabilità $\mathbb{P}$ su $(\Omega, \mathcal{F})$ tale che $\mathbb{P}([a_1 \dots a_n]) = p^k (1 - p)^{n - k}$ per ogni parola finita. In questo spazio gli eventi $H_n = \{\omega : \omega_n = 1\}$, per $n = 1, 2, \dots$, sono mutuamente indipendenti, e $\mathbb{P}(H_n) = p$.
:::

::: lean thm:cp-coin-tossing
:::

L'esistenza e l'unicità di $\mathbb{P}$ sono un enunciato dello stesso tipo dell'esistenza della probabilità uniforme su $[0, 1]$ nel Capitolo 1, e si dimostrano in N6 nello stesso modo. Dimostriamo la seconda parte a partire dalla prima.

::: proof
Prendiamo l'esistenza e l'unicità di $\mathbb{P}$ da N6. L'evento $H_n$ è l'unione disgiunta dei $2^{n-1}$ insiemi $[a_1 \dots a_{n-1} 1]$. L'insieme con $k$ teste tra $a_1, \dots, a_{n-1}$ ha probabilità $p^{k+1} (1-p)^{n-1-k}$, e ci sono $\binom{n-1}{k}$ parole di questo tipo, quindi per la formula del binomio
$$\mathbb{P}(H_n) = p \sum_{k=0}^{n-1} \binom{n-1}{k} p^k (1-p)^{n-1-k} = p \, (p + 1 - p)^{n-1} = p.$$
Ora siano $n_1 < n_2 < \dots < n_m$ un numero finito di lanci. L'evento $H_{n_1} \cap \dots \cap H_{n_m}$ fissa $m$ posizioni delle prime $n_m$ lettere a 1 e lascia libere le altre $n_m - m$ posizioni. Somma nello stesso modo le probabilità delle parole di lunghezza $n_m$ che ne fanno parte: ogni posizione libera dà un fattore $p + (1 - p) = 1$, e ogni posizione fissa un fattore $p$. Quindi $\mathbb{P}(H_{n_1} \cap \dots \cap H_{n_m}) = p^m = \mathbb{P}(H_{n_1}) \cdots \mathbb{P}(H_{n_m})$.
:::

Per la @prop:cp-independent-complements gli eventi «croce» $T_n = H_n^c$, e qualsiasi combinazione di teste e croci in lanci distinti, sono ancora mutuamente indipendenti. Quindi in questo modello il giocatore sbaglia: per ogni parola $a_1 \dots a_{10}$,
$$\mathbb{P}(H_{11} \mid [a_1 \dots a_{10}]) = \frac{p^{k+1} (1-p)^{10-k}}{p^k (1-p)^{10-k}} = p.$$
I lanci passati non cambiano quello successivo.

## Aspettando la prima testa {#sec:cp-first-head}

Sia $W_n$ l'evento «la prima testa esce al lancio $n$», cioè $T_1 \cap \dots \cap T_{n-1} \cap H_n$. Per indipendenza,
$$\mathbb{P}(W_n) = (1 - p)^{n-1} p.$$
Gli eventi $W_1, W_2, \dots$ sono disgiunti, e per la serie geometrica $\sum_{n \ge 1} (1-p)^{n-1} p = p/(1 - (1 - p)) = 1$. Quindi con probabilità 1 prima o poi esce testa. Possiamo vederlo anche in un altro modo. L'evento «mai testa» è l'intersezione degli eventi decrescenti $T_1 \cap \dots \cap T_n$, che hanno probabilità $(1 - p)^n$. Per la continuità dall'alto della probabilità (Capitolo 1),
$$\mathbb{P}(\text{mai testa}) = \lim_{n \to \infty} (1 - p)^n = 0.$$

::: example ex:cp-taking-turns (A turno)
Anna e Ben lanciano a turno una moneta con $\mathbb{P}(\text{testa}) = p$. Anna lancia per prima, e vince chi per primo ottiene testa. Anna vince quando la prima testa esce in un lancio di posto dispari, quindi
$$\mathbb{P}(\text{vince Anna}) = \sum_{j=0}^{\infty} \mathbb{P}(W_{2j+1}) = \sum_{j=0}^{\infty} (1-p)^{2j} p = \frac{p}{1 - (1 - p)^2} = \frac{1}{2 - p}.$$
Con una moneta equilibrata Anna vince con probabilità $2/3$. Lanciare per primi è un grande vantaggio. Quando $p$ tende a $0$, il gioco si allunga, la probabilità che Anna vinca tende a $1/2$ e il vantaggio del primo lancio tende a 0.
:::

## Altre prove {#sec:cp-other-trials}

Il modello non ha bisogno che gli esiti siano due. Prendi un dado lanciato più volte, lettere battute a caso, o i pazienti di uno studio clinico, ognuno con la stessa probabilità di guarire. Ognuno di questi è una successione di prove indipendenti, costruita nello stesso modo sull'insieme delle successioni infinite di esiti. Da qui in poi useremo modelli di questo tipo, prendendo l'esistenza da N6.

::: example ex:cp-first-double-six (Il primo doppio sei)
Lancia due dadi più e più volte. Un doppio sei ha probabilità $1/36$ a ogni lancio, e i lanci sono indipendenti. La probabilità che non esca nessun doppio sei nei primi $n$ lanci è $(35/36)^n$. Questa scende sotto $1/2$ per la prima volta quando $n = 25$: $(35/36)^{24} \approx 0.509$ e $(35/36)^{25} \approx 0.494$. Quindi 25 lanci danno una probabilità maggiore di un mezzo di ottenere un doppio sei. Questa domanda, posta da un giocatore del tempo di Pascal, contribuì a far nascere la teoria della probabilità.
:::

::: pitfall
«Ormai deve uscire il nero» è l'errore del giocatore (in inglese *gambler's fallacy*). In un modello di prove indipendenti il passato non cambia il futuro. Supponi che una ruota reale dia il rosso molto più spesso della metà delle volte. Allora la conclusione giusta è che il modello può essere sbagliato, per esempio che la ruota sia sbilanciata. In tal caso il rosso è più probabile, non meno.
:::

::: check chk:cp-trials
1. Si lancia una moneta equilibrata. Trova la probabilità che la prima testa esca al lancio 4.
2. Si lancia un dado equilibrato fino al primo sei. Trova la probabilità che servano più di 6 lanci.
3. Nell'@ex:cp-taking-turns con un dado equilibrato invece di una moneta (vince il primo sei), trova la probabilità che vinca il primo giocatore.
:::
