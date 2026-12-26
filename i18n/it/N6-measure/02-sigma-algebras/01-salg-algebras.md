---
title: Quali insiemi misurare
source: content/N6-measure/02-sigma-algebras/01-salg-algebras.md
source_hash: "1f4306f8"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha mostrato che nessuna lunghezza su tutti i sottoinsiemi di $\mathbb{R}$ soddisfa le tre regole di Lebesgue. Quindi una misura assegna una grandezza solo ad alcuni insiemi. Questa sezione si chiede quali famiglie di insiemi siano adatte: se possiamo misurare alcuni insiemi, quali altri insiemi dobbiamo saper misurare?

## Un caso concreto

Riprendiamo in esame l'insieme $X = \{1, 2, \dots, 8\}$ della @fig:salg-opening, suddiviso nelle tre celle $A = \{1, 2, 3\}$, $B = \{4, 5\}$ e $C = \{6, 7, 8\}$. Un osservatore vede solo la cella di un punto, non il punto stesso. Sa dire se un punto appartiene a $\{1, 2, 3, 4, 5\}$: appartiene se la cella è $A$ oppure $B$. Non può dire se appartiene a $\{1, 2\}$, poiché i punti $2$ e $3$ stanno nella stessa cella. Gli insiemi che l'osservatore può decidere sono le unioni di celle. Ce ne sono $2^3 = 8$, una per ogni scelta di celle:
$$ \emptyset, \quad A, \quad B, \quad C, \quad A \cup B, \quad A \cup C, \quad B \cup C, \quad X . $$
Il riquadro destro della @fig:salg-opening le disegna, con un segmento da ogni insieme a ciascun insieme che ha una cella in più.

Questa famiglia contiene $X$. Il complementare di un'unione di celle è l'unione delle celle rimanenti, e un'unione di unioni di celle è un'unione di celle. In parole: se l'osservatore può decidere $E$ e $F$, può decidere $E^c$ ed $E \cup F$. Queste sono le regole della definizione seguente.

## Algebre e σ-algebre

Sia $X$ un insieme. Per $E \subseteq X$ indichiamo con $E^c = X \setminus E$ il complementare di $E$ in $X$.

::: definition def:salg-algebra (Algebra di insiemi)
Una famiglia $\mathcal{A}$ di sottoinsiemi di un insieme $X$ è un'**algebra di insiemi** su $X$ se

1. $X \in \mathcal{A}$;
2. $E^c \in \mathcal{A}$ ogni volta che $E \in \mathcal{A}$;
3. $E \cup F \in \mathcal{A}$ ogni volta che $E, F \in \mathcal{A}$.
:::

Dalle tre regole seguono altre proprietà. L'insieme vuoto $\emptyset = X^c$ appartiene a $\mathcal{A}$. Per induzione, un'unione finita $E_1 \cup \dots \cup E_n$ di elementi è un elemento. Per le leggi di De Morgan, $E \cap F = (E^c \cup F^c)^c$, quindi anche le intersezioni finite sono elementi, e così pure $E \setminus F = E \cap F^c$.

I limiti del Capitolo 1 richiedono di più. L'insieme $\{f > 0\}$ di un limite $f = \lim f_n$ è costruito a partire da una quantità numerabile di insiemi $\{f_n > t\}$, e le somme di Lebesgue di una funzione richiedono i suoi insiemi di livello per una quantità numerabile di livelli. Chiediamo quindi le unioni numerabili.

::: definition def:salg-sigma-algebra (σ-algebra)
Una famiglia $\mathcal{A}$ di sottoinsiemi di un insieme $X$ è una **σ-algebra** su $X$ se

1. $X \in \mathcal{A}$;
2. $E^c \in \mathcal{A}$ ogni volta che $E \in \mathcal{A}$;
3. $\bigcup_{n=1}^\infty E_n \in \mathcal{A}$ ogni volta che $E_1, E_2, \dots \in \mathcal{A}$.

La coppia $(X, \mathcal{A})$ è allora uno **spazio misurabile**, e gli elementi di $\mathcal{A}$ sono gli **insiemi misurabili** di $(X, \mathcal{A})$.
:::

La lettera σ sta per «somma», la vecchia parola per l'unione, come il simbolo $\sum$. Una σ-algebra è un'algebra: prendi $E_1 = E$, $E_2 = F$ e $E_n = \emptyset$ per $n \ge 3$. Un'intersezione numerabile è un elemento, poiché $\bigcap_n E_n = \left(\bigcup_n E_n^c\right)^c$. Un'algebra finita è una σ-algebra, poiché una successione di suoi elementi assume solo un numero finito di valori, e quindi la sua unione è un'unione finita.

Le unioni e le intersezioni numerabili danno gli insiemi di cui i limiti hanno bisogno. Eccone uno che i capitoli successivi useranno. Siano $E_1, E_2, \dots$ misurabili. Un punto $x$ appartiene a infiniti degli $E_n$ esattamente quando per ogni $n$ esiste un $k \ge n$ con $x \in E_k$. Quindi
$$ \{x : x \in E_k \text{ per infiniti }  k\} = \bigcap_{n=1}^\infty \bigcup_{k=n}^\infty E_k , $$
e questo insieme è misurabile. Lo è anche l'insieme $\bigcup_n \bigcap_{k \ge n} E_k$ dei punti che appartengono a tutti gli $E_k$ da un certo indice in poi.

## Esempi

::: example ex:salg-examples (Quattro σ-algebre)
Sia $X$ un insieme.

1. L'[[power-set|insieme delle parti]] $\mathcal{P}(X)$, la famiglia di tutti i sottoinsiemi di $X$, è una σ-algebra. È la più grande su $X$.
2. La famiglia $\{\emptyset, X\}$ è una σ-algebra, la più piccola su $X$.
3. Sia $X$ l'unione disgiunta di una quantità numerabile di celle $P_1, P_2, \dots$. Le unioni $\bigcup_{i \in I} P_i$, una per ogni insieme $I$ di indici, formano una σ-algebra. Il complementare di un'unione di questo tipo è l'unione sugli indici rimanenti, e un'unione di unioni di questo tipo è l'unione sull'unione degli insiemi di indici. La famiglia della @fig:salg-opening è il caso di tre celle.
4. La famiglia degli insiemi $E \subseteq X$ tali che $E$ o $E^c$ sia [[countable-set|numerabile]] è una σ-algebra. Contiene $X$, il cui complementare $\emptyset$ è numerabile, ed è chiusa per complementari, poiché la regola è la stessa per $E$ ed $E^c$. Siano $E_1, E_2, \dots$ elementi. Se tutti sono numerabili, lo è anche la loro unione (@prop:card-countable-union). Se qualche $E_m^c$ è numerabile, allora $\left(\bigcup_n E_n\right)^c \subseteq E_m^c$ è numerabile.
:::

Quando $X$ è numerabile, la quarta famiglia coincide con l'insieme delle parti. Quando $X = \mathbb{R}$ è molto più piccola: l'intervallo $[0, 1]$ non vi appartiene, poiché né $[0, 1]$ né il suo complementare sono numerabili.

Ora un'algebra che non è una σ-algebra. Sia $X = (0, 1]$ e sia $\mathcal{E}$ la famiglia delle unioni finite di intervalli $(a, b]$ con $0 \le a \le b \le 1$, dove $(a, a] = \emptyset$.

::: proposition prop:salg-intervals-algebra (Le unioni finite di intervalli)
La famiglia $\mathcal{E}$ è un'algebra su $(0, 1]$. Non è una σ-algebra.
:::

::: proof
L'insieme $(0, 1]$ appartiene a $\mathcal{E}$, e le unioni finite di elementi sono unioni finite di intervalli. L'intersezione di due intervalli $(a, b]$ e $(c, d]$ è l'intervallo $(\max(a, c), \min(b, d)]$, oppure è vuota, quindi l'intersezione di due elementi di $\mathcal{E}$ è di nuovo un'unione finita di intervalli. Il complementare di $(a, b]$ è $(0, a] \cup (b, 1]$, un elemento. Quindi il complementare di $(a_1, b_1] \cup \dots \cup (a_n, b_n]$ è l'intersezione di $n$ elementi, un elemento. Dunque $\mathcal{E}$ è un'algebra.

Per $k \ge 1$ sia $E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$. Questi intervalli sono disgiunti, e tra $E_{k+1}$ ed $E_k$ c'è la lacuna $\left(\frac1{2k+2}, \frac1{2k+1}\right]$, come nella @fig:salg-not-sigma. Supponiamo che $U = \bigcup_k E_k$ sia un'unione di $n$ intervalli $I_1, \dots, I_n$. Ogni $I_j$ è contenuto in $U$ e non incontra alcuna lacuna, quindi ogni $I_j$ è contenuto in un solo $E_k$. Allora gli $n$ intervalli incontrano al più $n$ degli insiemi $E_k$, e non ricoprono $U$. Quindi $U \notin \mathcal{E}$.
:::

::: figure fig:salg-not-sigma {fig=n6-salg-not-sigma width=0.9}
Le unioni $E_1 \cup \dots \cup E_n$ degli intervalli $E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$ per $n = 1, 2, 3, 6$, e in basso l'unione di tutti. Ogni unione finita è un elemento dell'algebra $\mathcal{E}$. L'unione completa ha infinite parti che si accumulano in $0$, e nessun elenco finito di intervalli la dà.
:::

Quindi la σ-additività, la regola di cui i limiti hanno bisogno, non può nemmeno essere enunciata per tutte le successioni in $\mathcal{E}$. Il Capitolo 3 estende la lunghezza da $\mathcal{E}$ a una σ-algebra. La sezione seguente trova la più piccola σ-algebra che contiene una famiglia data, come $\mathcal{E}$.

::: check chk:salg-algebras
1. Sia $X = \{1, 2, 3, 4\}$. La famiglia $\{\emptyset, \{1\}, \{2, 3, 4\}, X\}$ è un'algebra? E $\{\emptyset, \{1\}, \{2\}, X\}$?
2. Dimostra che un'algebra $\mathcal{A}$ è una σ-algebra se è chiusa per unioni di successioni crescenti $E_1 \subseteq E_2 \subseteq \dots$.
3. Sia $X = \mathbb{N}$. La famiglia degli insiemi finiti e dei loro complementari è un'algebra? È una σ-algebra?
:::
