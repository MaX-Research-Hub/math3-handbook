---
title: "Crescente, decrescente o nessuna delle due"
source: content/S20-sequences-and-series/01-number-patterns/05-npt-behaviour.md
source_hash: "1870b122"
translator: agent
reviewed_by: ""
---

I termini di una successione possono crescere a ogni passo, decrescere a ogni passo, oppure fare un po' l'uno e un po' l'altro. Possono anche avvicinarsi sempre di più a un numero. In questa sezione diamo un nome a questi tipi di comportamento e impariamo a dimostrarli.

## Successioni crescenti e decrescenti

::: definition def:npt-monotone (Successioni crescenti e decrescenti)
Una successione $(a_n)$ è una **successione crescente** quando $a_{n+1} > a_n$ per ogni $n$. È una **successione decrescente** quando $a_{n+1} < a_n$ per ogni $n$.
:::

La @fig:npt-kinds mostra quattro successioni. I quadrati divisi per 8 crescono, e $\frac8n$ decresce. La successione $2(-1)^n$ salta tra $-2$ e 2, quindi non è né crescente né decrescente. L'ultima successione sale e scende, quindi non è né crescente né decrescente, ma i suoi termini si avvicinano sempre di più a 2.

::: figure fig:npt-kinds {fig=s20-npt-kinds width=1}
Quattro successioni per $n = 1, \dots, 8$. (a) $\frac{n^2}{8}$ cresce. (b) $\frac8n$ decresce. (c) $2(-1)^n$ salta tra $-2$ e 2. (d) $2 + \frac{2(-1)^n}{n}$ sale e scende, avvicinandosi sempre di più alla linea tratteggiata all'altezza 2.
:::

Una successione costante, come $3, 3, 3, \dots$, nel nostro senso non è né crescente né decrescente.

In S17 la definizione di [[increasing-function|funzione crescente]] confronta due ingressi qualsiasi: $x_1 < x_2$ dà $f(x_1) < f(x_2)$. La nostra definizione confronta solo ogni termine con quello successivo. Per le successioni basta così.

::: proposition prop:npt-chain (Bastano i vicini)
Sia $(a_n)$ una successione crescente. Allora $a_m < a_n$ per tutte le posizioni $m < n$. Allo stesso modo, una successione decrescente ha $a_m > a_n$ per tutte le posizioni $m < n$.
:::

::: proof
Sia $m < n$. I termini da $a_m$ a $a_n$ formano una catena di $n - m$ passi:
$$ a_m < a_{m+1} < a_{m+2} < \dots < a_n. $$
Ogni passo cresce, per definizione. Quindi l'ultimo termine è maggiore del primo, $a_m < a_n$. Per una successione decrescente ogni passo decresce, e $a_m > a_n$.
:::

Quindi una successione crescente, vista come funzione su $1, 2, 3, \dots$, è una funzione crescente, e lo stesso vale per una successione decrescente e una [[decreasing-function|funzione decrescente]].

## Due criteri

Per dimostrare che una successione cresce, mostriamo che ogni differenza $a_{n+1} - a_n$ è positiva. Per dimostrare che decresce, mostriamo che ogni differenza è negativa. Questo è il criterio delle differenze.

::: example ex:npt-fraction-down
Dimostra che $a_n = \frac{n + 1}{n}$ è una successione decrescente.

Scriviamo $a_n = 1 + \frac1n$. Allora
$$ a_n - a_{n+1} = \frac1n - \frac{1}{n + 1} = \frac{(n + 1) - n}{n(n + 1)} = \frac{1}{n(n + 1)} > 0. $$
Quindi $a_{n+1} < a_n$ per ogni $n$, e la successione decresce.
:::

Quando tutti i termini sono positivi, possiamo confrontarli con una divisione. Se $\frac{a_{n+1}}{a_n} > 1$, allora $a_{n+1} > a_n$, e se $\frac{a_{n+1}}{a_n} < 1$, allora $a_{n+1} < a_n$. Questo è il criterio del rapporto. È utile per formule con potenze, perché le potenze si semplificano.

::: example ex:npt-ratio
La successione $a_n = \frac{n}{2^n}$ è decrescente?

Tutti i termini sono positivi, e
$$ \frac{a_{n+1}}{a_n} = \frac{n + 1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n + 1}{2n}. $$
Per $n = 1$ il rapporto è 1, quindi $a_2 = a_1 = \frac12$. Per $n \ge 2$ si ha $n + 1 < 2n$, quindi il rapporto è minore di 1. La successione non è decrescente, perché i suoi primi due termini sono uguali. Decresce dal secondo termine in poi: $\frac12 > \frac38 > \frac14 > \frac{5}{32} > \dots$
:::

Una successione può anche cambiare verso. I punti di $a_n = n^2 - 6n + 10$ nella @fig:npt-dots scendono e poi salgono. Per la @prop:npt-quadratic le sue differenze sono $2n - 5$, che è negativo per $n = 1, 2$ e positivo per $n \ge 3$. Quindi i termini decrescono fino a $a_3 = 1$, e da $a_3$ in poi crescono.

::: pitfall pit:npt-first-steps (I primi passi non sono tutti i passi)
Minh calcola $a_n = 30n - n^3$ per $n = 1, 2, 3$ e ottiene $29, 52, 63$. Scrive «la successione cresce». Ma $a_4 = 56$ e $a_5 = 25$. Il criterio delle differenze richiede ogni $n$, quindi serve una formula per $a_{n+1} - a_n$ e un motivo per il suo segno. Pochi termini possono solo suggerire la risposta.
:::

## Termini che si stabilizzano

I termini di $a_n = \frac{n + 1}{n} = 1 + \frac1n$ decrescono verso 1, ma non lo raggiungono mai. Quanto si avvicinano? Lo scarto tra $a_n$ e 1 è $\frac1n$. È minore di $0.1$ quando $n > 10$, e minore di $0.001$ quando $n > 1000$. La @fig:npt-settle mostra la fascia di altezze da 0.9 a 1.1. Da $n = 11$ in poi, ogni punto si trova dentro la fascia.

::: figure fig:npt-settle {fig=s20-npt-settle width=0.85}
I punti di $\frac{n + 1}{n}$ per $n = 1, \dots, 20$. L'asse verticale parte da 0.8. La fascia colorata contiene le altezze da 0.9 a 1.1, e i punti da $n = 11$ in poi vi si trovano dentro.
:::

Per ogni fascia intorno a 1, per quanto stretta, da una certa posizione in poi i punti ci entrano e ci restano. Diciamo che i termini si stabilizzano vicino a 1. La successione $2 + \frac{2(-1)^n}{n}$ della @fig:npt-kinds si stabilizza vicino a 2 allo stesso modo, da tutti e due i lati. La successione $2(-1)^n$ non si stabilizza, e i quadrati superano ogni numero. Il Capitolo 10 usa questa idea per somme con un numero infinito di termini, e N1, *Analisi*, dà la definizione esatta di limite.

::: check chk:npt-behaviour
1. La successione $a_n = 7 - 3n$ è crescente, decrescente o nessuna delle due? Dimostra la tua risposta con il criterio delle differenze.
2. Usa il criterio del rapporto per dimostrare che $a_n = \frac{3^n}{n + 1}$ è crescente.
3. La successione $a_n = (-1)^n n$ è crescente, decrescente o nessuna delle due?
4. Da quale posizione in poi i termini di $1 + \frac1n$ sono minori di 1.01?
:::
