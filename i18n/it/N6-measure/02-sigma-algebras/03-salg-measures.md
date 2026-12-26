---
title: Misure
source: content/N6-measure/02-sigma-algebras/03-salg-measures.md
source_hash: "ad2b0caf"
translator: agent
reviewed_by: ""
---

Una misura assegna a ogni insieme misurabile una grandezza, e la grandezza di un'unione disgiunta numerabile è la somma delle grandezze. Questa sezione inizia con pesi su un insieme finito, dà la definizione e gli esempi principali, e dimostra le regole che riguardano i limiti di insiemi.

## Pesi su un insieme finito

Assegna un peso a ogni punto di $X = \{a, b, c, d, e\}$:
$$ w(a) = 0.10, \quad w(b) = 0.30, \quad w(c) = 0.15, \quad w(d) = 0.25, \quad w(e) = 0.20 . $$
Per $E \subseteq X$ sia $\mu(E)$ la somma dei pesi dei punti di $E$, come nella @fig:salg-weights. Quindi $\mu(\{b, d\}) = 0.30 + 0.25 = 0.55$, $\mu(\emptyset) = 0$ e $\mu(X) = 1$. Se $E$ e $F$ sono disgiunti, i punti di $E \cup F$ sono i punti di $E$ insieme a quelli di $F$, quindi $\mu(E \cup F) = \mu(E) + \mu(F)$. Per esempio $\mu(\{a, c\}) + \mu(\{b, d\}) = 0.25 + 0.55 = 0.80 = \mu(\{a, b, c, d\})$. Se $E$ e $F$ si intersecano, i pesi di $E \cap F$ vengono contati due volte in $\mu(E) + \mu(F)$, quindi $\mu(E \cup F) \le \mu(E) + \mu(F)$.

::: figure fig:salg-weights {fig=n6-salg-weights width=0.7}
Misure su cinque punti $a, \dots, e$, disegnati come barre di altezze $0.10$, $0.30$, $0.15$, $0.25$ e $0.20$. La misura di un insieme è l'altezza totale delle sue barre. Le barre sopra $b$ e $d$ sono a colori: $\mu(\{b, d\}) = 0.55$.
:::

Su un insieme infinito chiediamo la stessa regola con una quantità numerabile di insiemi. Le grandezze possono essere infinite, quindi una misura assume valori in $[0, \infty]$, i numeri $t \ge 0$ e un simbolo $\infty$ maggiore di tutti, con $t + \infty = \infty + t = \infty$. Una serie di termini in $[0, \infty]$ ha sempre una somma: $\infty$ se un termine è $\infty$ o se le somme parziali non sono limitate, e il limite delle somme parziali negli altri casi. Possiamo sommare una serie di questo tipo in qualsiasi ordine. Possiamo anche sommare una serie doppia $\sum_{m, n} t_{mn}$ prima rispetto a $m$ o prima rispetto a $n$, poiché ogni somma parziale in un ordine è al più la somma completa nell'altro ordine.

::: definition def:salg-measure (Misura)
Sia $(X, \mathcal{A})$ uno spazio misurabile. Una **misura** su $\mathcal{A}$ è una funzione $\mu : \mathcal{A} \to [0, \infty]$ tale che

1. $\mu(\emptyset) = 0$;
2. $\mu\left(\bigcup_{n=1}^\infty E_n\right) = \sum_{n=1}^\infty \mu(E_n)$ per ogni $E_1, E_2, \dots \in \mathcal{A}$ disgiunti.

La terna $(X, \mathcal{A}, \mu)$ è uno **spazio di misura**. La misura $\mu$ è una **misura finita** se $\mu(X) < \infty$, e una **misura σ-finita** se $X = \bigcup_n X_n$ per insiemi $X_n \in \mathcal{A}$ con $\mu(X_n) < \infty$.
:::

La regola 2 è l'additività numerabile, la terza regola di Lebesgue del Capitolo 1. Ponendo $E_n = \emptyset$ per $n > N$ si ottiene l'additività finita: $\mu(E_1 \cup \dots \cup E_N) = \mu(E_1) + \dots + \mu(E_N)$ per insiemi disgiunti $E_1, \dots, E_N$. Una misura con $\mu(X) = 1$ è la probabilità di P1, e la misura della @fig:salg-weights lo è.

## Esempi

::: example ex:salg-measure-examples (Conteggio, Dirac e masse puntuali)
Sia $X$ un insieme con la σ-algebra $\mathcal{P}(X)$.

1. La **misura di conteggio** assegna a un insieme finito $E$ il suo numero di punti $\#E$, e a un insieme infinito il valore $\infty$. Siano $E_1, E_2, \dots$ disgiunti. Se sono tutti finiti e solo un numero finito di essi è non vuoto, il numero di punti dell'unione è la somma dei numeri. Altrimenti l'unione è infinita e la somma dei numeri è $\infty$, poiché o qualche $E_n$ è infinito o infiniti termini sono almeno $1$.
2. Fissa $a \in X$. La **misura di Dirac** in $a$ è $\delta_a(E) = 1$ se $a \in E$ e $\delta_a(E) = 0$ se $a \notin E$. Per insiemi disgiunti $E_n$, il punto $a$ appartiene ad al più uno di essi, quindi esattamente un termine di $\sum \delta_a(E_n)$ è $1$ se $a$ appartiene all'unione, e nessuno se non vi appartiene.
3. Siano $x_1, x_2, \dots$ punti di $X$ e $w_1, w_2, \dots \ge 0$. Allora $\mu = \sum_i w_i \delta_{x_i}$, cioè $\mu(E) = \sum_{i : x_i \in E} w_i$, è una misura. L'additività numerabile è lo scambio delle due somme in $\sum_n \sum_i w_i \delta_{x_i}(E_n)$. I pesi della @fig:salg-weights sono il caso di cinque punti.
:::

La misura di conteggio su $\mathbb{N}$ è σ-finita, poiché $\mathbb{N}$ è l'unione degli insiemi $\{n\}$ di misura $1$. La misura di conteggio su $\mathbb{R}$ non lo è: un insieme di misura di conteggio finita è finito, e un'unione numerabile di insiemi finiti è numerabile, mentre $\mathbb{R}$ non lo è. La misura di Lebesgue su $\mathbb{R}$ (Capitolo 3) è σ-finita, poiché $\mathbb{R} = \bigcup_n [-n, n]$.

## Regole per le misure

::: proposition prop:salg-subadditive (Monotonia e subadditività numerabile)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura e siano $E, F, E_1, E_2, \dots \in \mathcal{A}$.

1. Se $E \subseteq F$, allora $\mu(E) \le \mu(F)$, e $\mu(F \setminus E) = \mu(F) - \mu(E)$ quando $\mu(E) < \infty$.
2. $\mu(E \cup F) + \mu(E \cap F) = \mu(E) + \mu(F)$.
3. $\mu\left(\bigcup_n E_n\right) \le \sum_n \mu(E_n)$.
:::

::: proof
1. Gli insiemi $E$ e $F \setminus E$ sono disgiunti con unione $F$, quindi $\mu(F) = \mu(E) + \mu(F \setminus E) \ge \mu(E)$. Se $\mu(E)$ è finita, sottraila.
2. I tre insiemi disgiunti $E \setminus F$, $E \cap F$ e $F \setminus E$ hanno unione $E \cup F$, quindi il primo membro è $\mu(E \setminus F) + 2 \mu(E \cap F) + \mu(F \setminus E)$. Il secondo membro è lo stesso, poiché $\mu(E) = \mu(E \setminus F) + \mu(E \cap F)$ e analogamente per $F$.
3. Rendiamo disgiunti gli insiemi: poni $F_1 = E_1$ e $F_n = E_n \setminus (E_1 \cup \dots \cup E_{n-1})$ per $n \ge 2$. Un punto di $\bigcup_n E_n$ appartiene a $F_n$ per il primo $n$ tale che $x \in E_n$, e a nessun altro $F_m$. Quindi gli $F_n$ sono disgiunti, hanno la stessa unione degli $E_n$, e $F_n \subseteq E_n$. Per la regola 2 della @def:salg-measure e la parte 1, $\mu\left(\bigcup_n E_n\right) = \sum_n \mu(F_n) \le \sum_n \mu(E_n)$.
:::

## Continuità

Ora la regola di cui hanno bisogno i limiti, illustrata nella @fig:salg-continuity. Supponi che la lunghezza sia una misura su una σ-algebra che contiene gli intervalli, come dimostra il Capitolo 3. Gli intervalli $A_n = [0, 1 - 2^{-n})$ crescono verso $[0, 1)$, e le loro lunghezze $\frac12, \frac34, \frac78, \dots$ crescono verso $1$, la lunghezza dell'unione.

::: figure fig:salg-continuity {fig=n6-salg-continuity width=0.95}
(a) Gli intervalli crescenti $A_n = [0, 1 - 2^{-n})$ per $n = 1, \dots, 5$, con lunghezze che crescono verso $1$, la lunghezza della loro unione $[0, 1)$. (b) Gli insiemi decrescenti $A_n = \{n, n + 1, \dots\}$ di $\mathbb{N}$ per $n = 1, \dots, 4$. Ognuno ha misura di conteggio $\infty$, e la loro intersezione è vuota.
:::

::: theorem thm:salg-continuity (Continuità delle misure)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura.

1. Se $A_1 \subseteq A_2 \subseteq \dots$ sono in $\mathcal{A}$, allora $\mu\left(\bigcup_n A_n\right) = \lim_n \mu(A_n)$.
2. Se $A_1 \supseteq A_2 \supseteq \dots$ sono in $\mathcal{A}$ e $\mu(A_1) < \infty$, allora $\mu\left(\bigcap_n A_n\right) = \lim_n \mu(A_n)$.
:::

::: proof
1. Spezza l'unione nelle differenze $F_1 = A_1$ e $F_n = A_n \setminus A_{n-1}$ per $n \ge 2$. Sono disgiunti, e $A_n = F_1 \cup \dots \cup F_n$. Quindi
$$ \mu\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty \mu(F_n) = \lim_{N \to \infty} \sum_{n=1}^N \mu(F_n) = \lim_{N \to \infty} \mu(A_N) . $$
2. Gli insiemi $A_1 \setminus A_n$ crescono, con unione $A_1 \setminus \bigcap_n A_n$. Per la parte 1 e la parte 1 della @prop:salg-subadditive, con tutti i valori finiti,
$$ \mu(A_1) - \mu\left(\bigcap_n A_n\right) = \lim_n \left(\mu(A_1) - \mu(A_n)\right) = \mu(A_1) - \lim_n \mu(A_n) . $$
Semplifica $\mu(A_1)$, che è finito.
:::

La parte 2 richiede un insieme di misura finita. Sia $\mu$ la misura di conteggio su $\mathbb{N}$ e $A_n = \{n, n + 1, \dots\}$, come nella @fig:salg-continuity (b). Ogni $A_n$ è infinito, quindi $\mu(A_n) = \infty$ per ogni $n$. Nessun numero appartiene a ogni $A_n$, quindi $\bigcap_n A_n = \emptyset$ ha misura $0$, e $0 \ne \lim \infty$. È sufficiente che qualche $A_m$ abbia misura finita, poiché possiamo iniziare la successione da $A_m$.

Vale anche un viceversa, utile nel Capitolo 3: una funzione finitamente additiva $\mu$ con $\mu(\emptyset) = 0$ che è continua lungo successioni crescenti è una misura. Infatti per $E_n$ disgiunti le unioni finite $A_N = E_1 \cup \dots \cup E_N$ crescono verso $\bigcup_n E_n$, e $\mu(A_N) = \sum_{n \le N} \mu(E_n)$.

::: check chk:salg-measures
1. Per i pesi della @fig:salg-weights, calcola $\mu(\{a, b, c\})$, $\mu(\{c, d, e\})$ e $\mu(\{a, b, c\} \cup \{c, d, e\})$, e verifica la parte 2 della @prop:salg-subadditive.
2. Sia $\mu = 2 \delta_0 + 3 \delta_1$ su $\mathcal{P}(\mathbb{R})$. Trova $\mu([0, 1])$, $\mu((0, 1))$ e $\mu(\{1, 2, 3\})$.
3. Sia $\mu$ la misura di conteggio su $\mathbb{N}$ e $A_n = \{1, \dots, n\}$. Che cosa dice la parte 1 del @thm:salg-continuity?
:::
