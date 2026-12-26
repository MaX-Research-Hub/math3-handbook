---
title: Il problema della parola
source: content/A3-groups/11-free-groups/06-pres-word-problem.md
source_hash: "6c4de72e"
translator: agent
reviewed_by: ""
---

Una presentazione descrive un gruppo con un numero finito di simboli. Ma poi si può calcolare nel gruppo? La prima domanda è se una data parola sia uguale a $e$. Dehn pose questa domanda nel 1911, insieme ad altre due, per i gruppi che si incontrano in topologia [@dehn1911].

::: definition def:pres-word-problem
Sia $G = \langle S \mid R \rangle$ con $S$ e $R$ finiti. Il *problema della parola* per la presentazione consiste nel trovare un algoritmo che, data una parola $w$ in $S$ stabilisca se $w = e$ in $G$, cioè se $w \in \langle\langle R \rangle\rangle$.
:::

Due parole $u$ e $v$ sono uguali in $G$ esattamente quando $u v^{-1} = e$. Quindi un algoritmo per il problema della parola decide anche l'uguaglianza.

## Gruppi in cui è risolubile

*Gruppi liberi.* In $F(S)$ una parola è uguale a $e$ esattamente quando la sua forma ridotta è la parola vuota, per il @thm:pres-reduced-unique. L'algoritmo della pila, l'@alg:pres-reduce, lo decide in un tempo proporzionale alla lunghezza di $w$.

*Gruppi abeliani liberi.* Il gruppo $\langle a, b \mid a b a^{-1} b^{-1} \rangle$ è isomorfo a $\mathbb{Z}^2$ per la @prop:pres-z2, con $a \mapsto (1, 0)$ e $b \mapsto (0, 1)$. Una parola è uguale a $e$ esattamente quando gli esponenti di $a$ hanno somma 0 e gli esponenti di $b$ hanno somma 0. Per esempio, $a b^2 a^{-1} b^{-2} = e$, ma $a b a b^{-1} \neq e$.

*Gruppi finiti.* Supponiamo di sapere che $G$ è finito. Eseguiamo il metodo di Todd-Coxeter rispetto al sottogruppo $\{e\}$. Si ferma, per l'osservazione dopo l'@alg:pres-todd-coxeter, e la sua tabella ha una riga per ogni elemento di $G$. La riga 1 è l'identità, e una parola $w$ è uguale a $e$ esattamente quando il cammino di $w$ a partire dalla riga 1 torna alla riga 1. La funzione `Trace` nel pacchetto `toddcoxeter` segue un cammino di questo tipo. Per $\langle a, b \mid a^2, b^3, (ab)^3 \rangle \cong A_4$, la parola $(ab^{-1})^3$ ritorna alla riga 1 mentre $(ab)^2$ no.

Il caso finito presenta una lacuna: il metodo non fornisce alcuna risposta finché non si ferma, e non sempre si può sapere in anticipo se si fermerà.

## Gruppi in cui non è risolubile

::: theorem thm:pres-novikov-boone (Teorema di Novikov-Boone)
Esiste una presentazione finita $\langle S \mid R \rangle$ con problema della parola insolubile: nessun algoritmo decide, per ogni parola $w$ in $S$, se $w = e$.
:::

Novikov lo dimostrò nel 1955 e Boone lo dimostrò indipendentemente [@boone1959]. Entrambe le costruzioni codificano il problema dell'arresto per le macchine di Turing nelle relazioni, e noi non le presentiamo qui. Adian nel 1955 e Rabin nel 1958 dimostrarono un risultato vicino: nessun algoritmo decide se una presentazione finita definisce il gruppo banale.

Questo risultato limita il metodo di Todd-Coxeter. Per ogni presentazione finita del gruppo banale, l'enumerazione su $\{e\}$ termina. Supponiamo che qualche funzione calcolabile della lunghezza di una presentazione limiti il numero di righe che essa definisce. Allora si potrebbe decidere la banalità: si esegue il metodo fino a quel limite e si controlla se resta una sola riga. Quindi non esiste un limite di questo tipo, e il gruppo banale della @sec:pres-presentations con le sue 12 righe è un esempio modesto.

## Trecce

Una treccia a tre fili collega tre punti in alto a tre punti in basso con tre fili che scendono senza tornare indietro. La @fig:pres-braids disegna due trecce. Si possono muovere i fili senza tagliarli e senza farne passare uno attraverso l'altro, e due trecce sono uguali quando una si trasforma nell'altra. Due trecce si compongono mettendo la prima sopra la seconda.

Sia $\sigma_1$ la treccia in cui il filo in posizione 1 passa sopra il filo in posizione 2, e sia $\sigma_2$ la treccia analoga per le posizioni 2 e 3. La @fig:pres-braids mostra che $\sigma_1 \sigma_2 \sigma_1$ e $\sigma_2 \sigma_1 \sigma_2$ danno la stessa treccia: in entrambi i casi, le stesse coppie di fili si incrociano con lo stesso filo sopra. Artin dimostrò nel 1925 che questa è l'unica relazione necessaria [@artin1925]. Il gruppo delle trecce a tre fili è
$$ B_3 = \langle \sigma_1, \sigma_2 \mid \sigma_1 \sigma_2 \sigma_1 = \sigma_2 \sigma_1 \sigma_2 \rangle . $$ {#eq:pres-braid-group}

::: figure fig:pres-braids {fig=a3-pres-braids width=0.9}
La relazione delle trecce. (a) La treccia $\sigma_1 \sigma_2 \sigma_1$, letta dall'alto verso il basso. (b) La treccia $\sigma_2 \sigma_1 \sigma_2$. In entrambe il filo 1 passa sopra i fili 2 e 3, e il filo 2 passa sopra il filo 3. Ogni filo conserva il suo colore.
:::

Due omomorfismi dal teorema di von Dyck mostrano che cosa contiene $B_3$.

1. *Suriettiva su $S_3$.* L'applicazione $\sigma_1 \mapsto (1\ 2)$, $\sigma_2 \mapsto (2\ 3)$ rispetta la relazione, poiché entrambi i membri vanno in $(1\ 3)$. Registra dove termina ogni filo. Aggiungendo le relazioni $\sigma_1^2 = \sigma_2^2 = e$ si ottiene $\langle a, b \mid a^2, b^2, (ab)^3 \rangle \cong S_3$ (@exr:pres-two-reflections).
2. *Suriettiva su $\mathbb{Z}$.* L'applicazione $\sigma_1, \sigma_2 \mapsto 1$ rispetta la relazione, poiché entrambi i membri hanno tre lettere. Conta i passi con il segno. Quindi $\sigma_1^m \mapsto m$, e $\sigma_1$ ha ordine infinito in $B_3$.

Il problema della parola per i gruppi di trecce è risolubile e si conoscono algoritmi rapidi per risolverlo. Quindi $B_3$ è un gruppo infinito in cui si può calcolare, mentre il metodo di Todd-Coxeter non termina mai su di esso.

::: check chk:pres-word-problem
1. Decidi se $a b a^{-1} b^{-1} a b^{-1} a^{-1} b = e$ in $F_2$ e in $\mathbb{Z}^2$.
2. Dimostra che $\sigma_1 \sigma_2 \neq \sigma_2 \sigma_1$ in $B_3$.
3. Dimostra che $(\sigma_1 \sigma_2)^3$ e $(\sigma_1 \sigma_2 \sigma_1)^2$ hanno la stessa immagine in $S_3$ e in $\mathbb{Z}$.
:::
