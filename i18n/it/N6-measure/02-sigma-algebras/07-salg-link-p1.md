---
title: "Collegamento: probabilità sulla retta e nel piano"
source: content/N6-measure/02-sigma-algebras/07-salg-link-p1.md
source_hash: "e6dc51b4"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra tre risultati che P1 ha enunciato e rimandato a questo volume. I capitoli successivi non dipendono da essa.

## Probabilità sulla retta e nel piano {#sec:salg-probability link=P1}

Un [[probability-space|spazio di probabilità]] $(\Omega, \mathcal{F}, \mathbb{P})$ di P1 (@def:probability-space) è uno spazio di misura con $\mathbb{P}(\Omega) = 1$, e la sua [[sigma-algebra|σ-algebra]] di eventi (@def:sigma-algebra) è una σ-algebra nel senso della @def:salg-sigma-algebra. Quindi tutto ciò che vale in questo capitolo vale per le probabilità. In particolare, il teorema di unicità fornisce le tre dimostrazioni che P1 ha lasciato aperte.

La prima è la metà di unicità del @thm:uniform-interval-exists: esiste al più una probabilità $\mathbb{P}$ su $\mathcal{B}([0, 1])$ tale che $\mathbb{P}([c, d]) = d - c$ per $0 \le c \le d \le 1$. Gli intervalli chiusi in $[0, 1]$, insieme a $\emptyset$, formano un π-sistema che contiene $[0, 1]$. Generano $\mathcal{B}([0, 1])$: un insieme aperto di $[0, 1]$ è un'unione numerabile di intervalli aperti in $[0, 1]$, e ciascuno di questi è un'unione numerabile di intervalli chiusi. Due probabilità di questo tipo coincidono su questo π-sistema, quindi sono uguali per il @thm:salg-uniqueness. Il Capitolo 3 dimostra che una probabilità di questo tipo esiste.

Il secondo è il @thm:rv-uniqueness: due probabilità $\mu$ e $\nu$ su $\mathcal{B}(\mathbb{R})$ con $\mu((-\infty, x]) = \nu((-\infty, x])$ per ogni $x$ sono uguali. Questa è la seconda affermazione del @cor:salg-line. Con le parole di P1, una [[distribution-function|funzione di ripartizione]] determina la [[distribution|distribuzione]] (@def:distribution), come suggerisce il riquadro destro della @fig:salg-uniqueness.

Il terzo è il @thm:jd-joint-cdf-determines, per un [[random-vector|vettore aleatorio]] $(X, Y)$ con la [[joint-distribution-function|funzione di ripartizione congiunta]] $F_{X,Y}$ (@def:joint-cdf). I quadranti $Q(x, y) = (-\infty, x] \times (-\infty, y]$ formano un π-sistema, poiché $Q(x, y) \cap Q(x', y') = Q(\min(x, x'), \min(y, y'))$. Generano $\mathcal{B}(\mathbb{R}^2)$. Ogni quadrante è chiuso, quindi è un insieme di Borel. Viceversa, per $a < b$ e $c < d$,
$$ (a, b] \times (c, d] = \big(Q(b, d) \setminus Q(a, d)\big) \setminus \big(Q(b, c) \setminus Q(a, c)\big) , $$
quindi i rettangoli appartengono alla σ-algebra generata dai quadranti, e lo stesso vale per $\mathcal{B}(\mathbb{R}^2)$, per la @prop:salg-dyadic. La distribuzione congiunta $B \mapsto \mathbb{P}((X, Y) \in B)$ è una probabilità su $\mathcal{B}(\mathbb{R}^2)$. Il suo valore su $Q(x, y)$ è $F_{X,Y}(x, y)$. Dunque due vettori aleatori con la stessa funzione di ripartizione congiunta hanno la stessa distribuzione congiunta, per il @thm:salg-uniqueness.

L'ultima affermazione riguarda gruppi di variabili indipendenti. P1 ha dimostrato l'affermazione seguente solo per variabili discrete, e ha detto dopo la @prop:jd-functions-independent che vale in generale per il teorema di unicità. Ecco la dimostrazione.

Siano $X_1, \dots, X_n$ [[independent-random-variables|variabili casuali indipendenti]] (@def:independent-random-variables), sia $1 \le k < n$ e siano $V = (X_1, \dots, X_k)$ e $W = (X_{k+1}, \dots, X_n)$. Per prima cosa, $\{V \in B\}$ è un evento per ogni insieme di Borel $B \subseteq \mathbb{R}^k$. Infatti gli insiemi $B$ tali che $\{V \in B\} \in \mathcal{F}$ formano una σ-algebra, poiché $\{V \in B^c\} = \{V \in B\}^c$ e $\{V \in \bigcup_j B_j\} = \bigcup_j \{V \in B_j\}$. Contiene ogni rettangolo, dato che $\{V \in (a_1, b_1] \times \dots \times (a_k, b_k]\} = \bigcap_i \{a_i < X_i \le b_i\}$, e quindi contiene $\mathcal{B}(\mathbb{R}^k)$ per la @prop:salg-dyadic.

Ora dimostriamo che
$$ \mathbb{P}(V \in B, \ W \in C) = \mathbb{P}(V \in B) \, \mathbb{P}(W \in C) $$
per tutti gli insiemi di Borel $B \subseteq \mathbb{R}^k$ e $C \subseteq \mathbb{R}^{n-k}$. Per prodotti $B = B_1 \times \dots \times B_k$ e $C = B_{k+1} \times \dots \times B_n$ di insiemi di Borel di $\mathbb{R}$, questa è la formula del prodotto per l'indipendenza. La usiamo tre volte: per tutti gli $n$ insiemi, poi con $B_i = \mathbb{R}$ per gli indici di $W$, e infine per $V$. I prodotti di insiemi di Borel formano un π-sistema in $\mathbb{R}^k$, poiché $(B_1 \times \dots \times B_k) \cap (B_1' \times \dots \times B_k') = (B_1 \cap B_1') \times \dots \times (B_k \cap B_k')$. Contiene $\mathbb{R}^k$ e i rettangoli, quindi genera $\mathcal{B}(\mathbb{R}^k)$.

Passo 1. Fissiamo un prodotto $C$. Le due funzioni $B \mapsto \mathbb{P}(V \in B, W \in C)$ e $B \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$ sono misure finite su $\mathcal{B}(\mathbb{R}^k)$. Coincidono sui prodotti e su $\mathbb{R}^k$. Per il @thm:salg-uniqueness coincidono su tutti gli insiemi di Borel $B$.

Passo 2. Fissiamo un insieme di Borel $B \subseteq \mathbb{R}^k$. Per il passo 1, le due misure $C \mapsto \mathbb{P}(V \in B, W \in C)$ e $C \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$ coincidono sui prodotti di insiemi di Borel di $\mathbb{R}^{n-k}$, quindi coincidono su tutti gli insiemi di Borel $C$.

Infine, siano $G : \mathbb{R}^k \to \mathbb{R}$ e $H : \mathbb{R}^{n-k} \to \mathbb{R}$ funzioni tali che $G^{-1}(D)$ e $H^{-1}(D)$ sono insiemi di Borel per ogni insieme di Borel $D \subseteq \mathbb{R}$, come ad esempio le funzioni continue. Allora $\{G(V) \in D\} = \{V \in G^{-1}(D)\}$, e analogamente per $H$, quindi $G(V)$ e $H(W)$ sono indipendenti. Questa è l'affermazione sul raggruppamento della @prop:jd-functions-independent senza la parola «discrete». Il Capitolo 4 chiama funzioni di questo tipo misurabili secondo Borel, e P3 usa gli stessi due passi per σ-algebre indipendenti.
