---
title: "Perché non tutti i sottoinsiemi: l'insieme di Vitali"
source: content/P1-probability/01-probability-spaces/08-ps-vitali.md
source_hash: "ab286c42"
translator: agent
reviewed_by: ""
---

Nei modelli finiti e numerabili ogni sottoinsieme di $\Omega$ è un evento. Per la probabilità uniforme su $[0, 1]$ abbiamo preso solo i boreliani. Era necessaria questa cautela? Possiamo assegnare una probabilità a ogni sottoinsieme di $[0, 1)$, in modo che la probabilità di ogni intervallo sia la sua lunghezza e valga l'additività numerabile? Nel 1905 Giuseppe Vitali dimostrò che non è possibile [@vitali1905]. Questa sezione riporta la sua dimostrazione, che usa uno strumento della teoria degli insiemi, l'assioma di scelta, e nient'altro di nuovo.

## Traslazioni su una circonferenza

Pensa a $[0, 1)$ come a una circonferenza di lunghezza 1, come la ruota della @sec:ps-uniform-interval. Una rotazione di $r \in [0, 1)$ manda il punto $x$ in $x + r$ quando $x + r < 1$, e in $x + r - 1$ quando $x + r \ge 1$. Per $A \subseteq [0, 1)$ scriviamo $A_r$ l'insieme dei punti ruotati di $A$. Una probabilità uniforme non dovrebbe cambiare quando ruotiamo la circonferenza: $\mathbb{P}(A_r) = \mathbb{P}(A)$.

La probabilità uniforme supera questa prova sui boreliani. Per un intervallo $[c, d) \subseteq [0, 1)$, l'insieme ruotato è un intervallo della stessa lunghezza, oppure due intervalli $[c + r, 1)$ e $[0, d + r - 1)$ con lunghezze di somma $d - c$. Così la misura $A \mapsto \mathbb{P}(A_r)$ assegna a ogni intervallo la sua lunghezza. Per l'unicità del @thm:uniform-interval-exists, è la probabilità uniforme, quindi $\mathbb{P}(A_r) = \mathbb{P}(A)$ per ogni boreliano $A$.

## Le classi modulo i razionali

Diciamo che $x$ e $y$ in $[0, 1)$ sono equivalenti quando $x - y$ è razionale. Questa è una [[equivalence-relation|relazione di equivalenza]]: $x - x = 0$ è razionale, $y - x = -(x - y)$, e una somma di due razionali è razionale. La [[equivalence-class|classe di equivalenza]] di $x$ è l'insieme dei punti $x + q$ in $[0, 1)$ con $q$ razionale. Ogni classe è numerabile, perché $\mathbb{Q}$ è numerabile. Quindi c'è una quantità non numerabile di classi, perché $[0, 1)$ non è numerabile e un'unione numerabile di insiemi numerabili è numerabile. Le classi formano una [[partition|partizione]] di $[0, 1)$. La @fig:ps-vitali mostra alcune parti di tre classi: la classe di $0$, che è $\mathbb{Q} \cap [0, 1)$, la classe di $\sqrt2 - 1$ e la classe di $\pi - 3$.

::: figure fig:ps-vitali {fig=p1-vitali width=1.0}
Le classi di $[0, 1)$ modulo i razionali. Le prime tre righe mostrano alcuni punti di tre classi, la classe di $0$, di $\sqrt2 - 1$ e di $\pi - 3$, per i razionali con denominatore fino a 6. Ogni classe è densa in $[0, 1)$. L'ultima riga mostra i punti di un insieme di Vitali $V$ in queste tre classi: un punto per ogni classe, disegnato più grande nelle righe superiori.
:::

::: definition def:ps-vitali-set (Insieme di Vitali)
Un **insieme di Vitali** è un insieme $V \subseteq [0, 1)$ che contiene esattamente un punto di ogni classe: per ogni $x \in [0, 1)$ c'è esattamente un $v \in V$ con $x - v \in \mathbb{Q}$.
:::

::: lean def:ps-vitali-set
:::

Per ottenere un insieme di Vitali scegli un punto da ogni classe, in una sola volta, e le classi sono una quantità non numerabile. L'assioma di scelta dice che una scelta di questo tipo esiste. Nessuno può scrivere un insieme di Vitali punto per punto: è un segno di quanto è strano.

## Il teorema

::: theorem thm:no-uniform-all-subsets (Nessuna probabilità uniforme su tutti i sottoinsiemi)
Non esiste una funzione $\mathbb{P}$ dalla famiglia di tutti i sottoinsiemi di $[0, 1)$ a $[0, 1]$ con le tre proprietà seguenti.

1. $\mathbb{P}([0, 1)) = 1$.
2. $\mathbb{P}$ è numerabilmente additiva.
3. $\mathbb{P}(A_r) = \mathbb{P}(A)$ per ogni $A \subseteq [0, 1)$ e ogni $r \in [0, 1)$.
:::

::: proof
Supponi che esista una $\mathbb{P}$ con queste proprietà, e sia $V$ un insieme di Vitali. Sia $r_1, r_2, r_3, \ldots$ un elenco dei razionali in $[0, 1)$, senza ripetizioni. Mostriamo che gli insiemi ruotati $V_{r_1}, V_{r_2}, \ldots$ sono a due a due disgiunti e che la loro unione è $[0, 1)$.

Disgiunti. Sia $y \in V_r \cap V_s$ per razionali $r, s \in [0, 1)$. Allora $y = v + r - k = w + s - m$ con $v, w \in V$ e $k, m \in \{0, 1\}$. Così $v - w = s - r + k - m$ è razionale, e $v$ e $w$ stanno nella stessa classe. L'insieme $V$ ha un punto in ogni classe, quindi $v = w$. Allora $r - k = s - m$. Poiché $r$ e $s$ stanno in $[0, 1)$, la differenza $r - s = k - m$ sta in $(-1, 1)$ ed è un intero, quindi è 0, e $r = s$.

Unione. Sia $y \in [0, 1)$, e sia $v$ il punto di $V$ nella classe di $y$. Allora $q = y - v$ è razionale e sta in $(-1, 1)$. Se $q \ge 0$, allora $y = v + q$ con $q \in [0, 1)$, quindi $y \in V_q$. Se $q < 0$, allora $y = v + (q + 1) - 1$ con $q + 1 \in [0, 1)$, quindi $y \in V_{q + 1}$.

Ora l'additività numerabile e la proprietà 3 danno
$$ 1 = \mathbb{P}([0, 1)) = \sum_{k=1}^{\infty} \mathbb{P}(V_{r_k}) = \sum_{k=1}^{\infty} \mathbb{P}(V) . $$
Se $\mathbb{P}(V) = 0$, la somma è 0. Se $\mathbb{P}(V) > 0$, la somma è infinita. Nessuna delle due vale 1, quindi una $\mathbb{P}$ così non esiste.
:::

::: lean thm:no-uniform-all-subsets
:::

La probabilità uniforme soddisfa le proprietà da 1 a 3 sui boreliani. Quindi il teorema mostra che un insieme di Vitali non è un boreliano, e che la probabilità uniforme non può essere estesa a tutti i sottoinsiemi di $[0, 1)$ in modo uniforme. Ecco perché gli assiomi della @sec:ps-axioms parlano di una σ-algebra di eventi, e non di tutti i sottoinsiemi.

::: example ex:ps-vitali-where (Dove la dimostrazione usa ogni assioma)
La dimostrazione usa l'additività numerabile nell'ultima riga. Se chiedessimo solo l'additività finita, l'argomento non funzionerebbe, perché la somma ha infiniti termini. La dimostrazione usa l'assioma di scelta per ottenere $V$. Senza di esso, la matematica non può dimostrare che un insieme di Vitali esiste. La dimostrazione usa anche la proprietà 3 per l'insieme $V$, che non è un boreliano.
:::

Un controesempio: l'insieme $\mathbb{Q} \cap [0, 1)$ non è un insieme di Vitali. È una classe intera, quindi ha infiniti punti in quella classe e nessun punto nelle altre. Nella @fig:ps-vitali è la prima riga, mentre un insieme di Vitali ha un punto in ogni riga.

::: pitfall pit:ps-vitali-meaning (Non misurabile non significa probabilità 0)
Un insieme di Vitali non ha probabilità 0, e nemmeno un'altra probabilità: non è un evento. In pratica questi insiemi non compaiono mai, perché ogni insieme che sappiamo descrivere con intervalli, limiti e operazioni numerabili è un boreliano. La lezione riguarda la struttura, non il calcolo: un modello deve dire quali insiemi sono eventi.
:::

::: check chk:ps-vitali
1. $\frac{1}{3}$ e $\frac{5}{6}$ stanno nella stessa classe? E $\sqrt2 - 1$ e $\sqrt2 - \frac54$?
2. Nella dimostrazione, dove usi che $V$ ha al più un punto per ogni classe, e dove usi che ne ha almeno uno?
3. Ruota l'intervallo $[0.7, 0.9)$ di $r = 0.25$. Che insieme ottieni, e quanto è lungo?
:::
