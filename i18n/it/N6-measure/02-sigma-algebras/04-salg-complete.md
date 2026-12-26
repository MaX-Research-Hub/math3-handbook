---
title: Insiemi nulli e completamento
source: content/N6-measure/02-sigma-algebras/04-salg-complete.md
source_hash: "94f44f08"
translator: agent
reviewed_by: ""
---

Gli insiemi di misura nulla non cambiano gli integrali, e molti teoremi di questo libro valgono «tranne su un insieme di misura nulla». Questa sezione definisce insiemi di questo tipo per una misura qualsiasi e pone una domanda che sembra innocua: un sottoinsieme di un insieme di misura nulla è misurabile? La risposta può essere no, e il completamento di una misura vi pone rimedio.

## Insiemi nulli

N3 ha chiamato un insieme di numeri reali un [[measure-zero|insieme di misura nulla]] se è contenuto in unioni di intervalli di lunghezza totale piccola quanto si vuole (@def:leb-measure-zero). Per una misura generale usiamo la misura stessa.

::: definition def:salg-null-set (Insieme nullo di una misura)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura. Un insieme $Z \in \mathcal{A}$ con $\mu(Z) = 0$ è un **insieme nullo della misura** $\mu$, o un insieme di misura $\mu$ nulla. Una proprietà dei punti di $X$ vale $\mu$-quasi ovunque, si scrive $\mu$-q.o., se l'insieme dei punti dove non vale è contenuto in un insieme di misura $\mu$ nulla.
:::

Con la misura di Lebesgue questo è il [[almost-everywhere|quasi ovunque]] (@def:leb-almost-everywhere). Per la parte 3 della @prop:salg-subadditive un'unione numerabile di insiemi nulli è un insieme nullo, quindi una quantità numerabile di proprietà che valgono ciascuna quasi ovunque valgono tutte insieme quasi ovunque. Per la misura di Dirac $\delta_a$, un insieme è nullo esattamente quando non contiene $a$, e una proprietà vale $\delta_a$-q.o. esattamente quando vale in $a$. Per la misura di conteggio solo l'insieme vuoto è nullo.

La definizione dice «è contenuto in un insieme nullo», poiché l'insieme dove una proprietà non vale può non essere misurabile. L'esempio successivo mostra questo su tre punti.

## Misure complete

::: definition def:salg-complete (Misura completa)
Uno spazio di misura $(X, \mathcal{A}, \mu)$ è completo, e $\mu$ è una **misura completa**, se ogni sottoinsieme di un insieme di misura $\mu$ nulla appartiene ad $\mathcal{A}$.
:::

Un sottoinsieme $N$ di un insieme nullo $Z$ ha allora misura $0$ anch'esso, poiché $\mu(N) \le \mu(Z) = 0$. Ogni misura su un insieme delle parti è completa, poiché ogni insieme è misurabile.

::: example ex:salg-not-complete (Una misura che non è completa)
Sia $X = \{1, 2, 3\}$ con la σ-algebra $\mathcal{A} = \{\emptyset, \{1\}, \{2, 3\}, X\}$, le unioni delle celle $\{1\}$ e $\{2, 3\}$, e sia $\mu = \delta_1$. L'insieme $\{2, 3\}$ è nullo, ma il suo sottoinsieme $\{2\}$ non sta in $\mathcal{A}$. Quindi $\mu$ non è completa. La funzione $f$ con $f(1) = f(2) = 0$ e $f(3) = 1$ vale $0$ quasi ovunque, e ciononostante l'insieme $\{f = 0\} = \{1, 2\}$ non è misurabile.
:::

Ecco il guaio. Nel Capitolo 4 una funzione è misurabile quando i suoi insiemi $\{f > t\}$ sono misurabili. Se $f$ è misurabile e $g = f$ quasi ovunque, vorremmo che $g$ fosse misurabile anch'essa. Questo vale per una misura completa, e non vale per la $\mu$ qui sopra.

## Il completamento

Il rimedio è aggiungere ogni sottoinsieme di un insieme nullo, e ogni insieme che differisce da un insieme misurabile per un sottoinsieme di questo tipo, come nella @fig:salg-completion.

::: figure fig:salg-completion {fig=n6-salg-completion width=0.7}
Un insieme misurabile $A$ e un insieme $Z$ di misura nulla, disegnato come una curva sottile. La parte $N$ della curva, a colori, può non essere misurabile. Il completamento aggiunge l'insieme $A \cup N$ e gli dà la misura $\mu(A)$.
:::

::: theorem thm:salg-completion (Completamento di una misura)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura. Sia $\overline{\mathcal{A}}$ la famiglia degli insiemi $A \cup N$ con $A \in \mathcal{A}$ e $N \subseteq Z$ per qualche insieme di misura $\mu$ nulla $Z$. Allora

1. $\overline{\mathcal{A}}$ è una σ-algebra che contiene $\mathcal{A}$;
2. $\bar\mu(A \cup N) = \mu(A)$ definisce una funzione su $\overline{\mathcal{A}}$, cioè il valore non dipende dalla scelta di $A$ e $N$;
3. $\bar\mu$ è una misura completa su $\overline{\mathcal{A}}$ che coincide con $\mu$ su $\mathcal{A}$;
4. se $\nu$ è una misura completa su una σ-algebra $\mathcal{B} \supseteq \mathcal{A}$ che coincide con $\mu$ su $\mathcal{A}$, allora $\overline{\mathcal{A}} \subseteq \mathcal{B}$ e $\nu = \bar\mu$ su $\overline{\mathcal{A}}$.
:::

::: proof
1. Ogni $A \in \mathcal{A}$ è $A \cup \emptyset$, quindi $\mathcal{A} \subseteq \overline{\mathcal{A}}$, e $X \in \overline{\mathcal{A}}$. Sia $E = A \cup N$ con $N \subseteq Z$. Allora
$$ E^c = A^c \cap N^c = (A^c \cap Z^c) \cup (A^c \cap Z \cap N^c) . $$
Il primo insieme sta in $\mathcal{A}$ e il secondo è contenuto in $Z$, quindi $E^c \in \overline{\mathcal{A}}$. Sia $E_n = A_n \cup N_n$ con $N_n \subseteq Z_n$ e $\mu(Z_n) = 0$. Allora $\bigcup_n E_n = \bigcup_n A_n \cup \bigcup_n N_n$, e $\bigcup_n N_n$ è contenuto in $\bigcup_n Z_n$, che è nullo per la parte 3 della @prop:salg-subadditive. Quindi $\bigcup_n E_n \in \overline{\mathcal{A}}$.
2. Sia $A \cup N = A' \cup N'$ con insiemi nulli $Z \supseteq N$ e $Z' \supseteq N'$. Allora $A \subseteq A' \cup N' \subseteq A' \cup Z'$, quindi $\mu(A) \le \mu(A') + \mu(Z') = \mu(A')$. Allo stesso modo $\mu(A') \le \mu(A)$.
3. Abbiamo $\bar\mu(\emptyset) = \mu(\emptyset) = 0$ e $\bar\mu = \mu$ su $\mathcal{A}$. Siano $E_n = A_n \cup N_n$ disgiunti. Allora gli $A_n$ sono disgiunti, e per la parte 2,
$$ \bar\mu\left(\bigcup_n E_n\right) = \mu\left(\bigcup_n A_n\right) = \sum_n \mu(A_n) = \sum_n \bar\mu(E_n) . $$
Quindi $\bar\mu$ è una misura. Per la completezza, sia $S \subseteq E = A \cup N$ con $\bar\mu(E) = 0$, e $N \subseteq Z$. Allora $\mu(A) = 0$, quindi $A \cup Z$ è un insieme di misura $\mu$ nulla che contiene $S$. Dunque $S = \emptyset \cup S$ sta in $\overline{\mathcal{A}}$.
4. Sia $A \cup N \in \overline{\mathcal{A}}$ con $N \subseteq Z$. Allora $\nu(Z) = \mu(Z) = 0$, e $\nu$ è completa, quindi $N \in \mathcal{B}$ e $\nu(N) = 0$. Dunque $A \cup N \in \mathcal{B}$, e $\mu(A) = \nu(A) \le \nu(A \cup N) \le \nu(A) + \nu(N) = \mu(A)$.
:::

Lo spazio di misura $(X, \overline{\mathcal{A}}, \bar\mu)$, e la misura $\bar\mu$, si dicono il **completamento della misura** $\mu$. Per la parte 4 è la più piccola misura completa che estende $\mu$. Nell'@ex:salg-not-complete il completamento aggiunge $\{2\}$ e $\{3\}$, quindi $\overline{\mathcal{A}}$ è l'insieme delle parti di $\{1, 2, 3\}$ e $\bar\mu = \delta_1$ su tutti i sottoinsiemi.

Il completamento conta per le misure che ci interessano? Il Capitolo 3 costruisce la misura di Lebesgue $m$ sugli insiemi di Borel di $\mathbb{R}$ e mostra che l'insieme di Cantor $K$ ha misura $0$ e tanti punti quanti sono quelli di $\mathbb{R}$. Allora $K$ ha più sottoinsiemi di quanti sono i punti di $\mathbb{R}$ (@thm:cantor-power-set), mentre gli insiemi di Borel sono soltanto tanti quanti i punti del continuo, come enunciato nella @sec:salg-generated. Quindi qualche sottoinsieme di $K$ non è un insieme di Borel, e $m$ su $\mathcal{B}(\mathbb{R})$ non è completa. Il suo completamento è la misura di Lebesgue sugli insiemi misurabili secondo Lebesgue, e il Capitolo 3 la incontra in questa forma.

::: check chk:salg-complete
1. Sia $\mu = \delta_0$ su $\mathcal{B}(\mathbb{R})$. Quali insiemi di Borel sono nulli? Vale $x^2 > 0$ $\mu$-q.o.? E $x^2 \ge 0$?
2. Sia $X = \{1, 2, 3, 4\}$, $\mathcal{A} = \{\emptyset, \{1, 2\}, \{3, 4\}, X\}$ e $\mu(\{1, 2\}) = 0$, $\mu(\{3, 4\}) = 1$. Elenca $\overline{\mathcal{A}}$.
3. Dimostra che uno spazio di misura è completo esattamente quando $\overline{\mathcal{A}} = \mathcal{A}$.
:::
