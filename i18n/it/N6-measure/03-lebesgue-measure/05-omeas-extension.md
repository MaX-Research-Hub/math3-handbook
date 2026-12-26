---
title: Estensione di una premisura
source: content/N6-measure/03-lebesgue-measure/05-omeas-extension.md
source_hash: "3e954e32"
translator: agent
reviewed_by: ""
---

La misura di Lebesgue nasce da una ricetta: si conosce la misura degli insiemi semplici, si ricoprono gli altri insiemi con insiemi semplici e si applica il criterio di Carathéodory. Questa sezione mostra che la ricetta funziona ogni volta che la misura degli insiemi semplici è numerabilmente additiva e che la misura così ottenuta è l'unica.

Sulla retta gli insiemi semplici sono unioni finite di intervalli semiaperti, che si incastrano senza sovrapposizioni: $(0, 1] \cup (1, 2] = (0, 2]$. Sia $\mathcal{A}$ la famiglia delle unioni finite e disgiunte di intervalli $(a, b]$ con $-\infty \le a < b \le \infty$, dove $(a, \infty]$ significa $(a, \infty)$, insieme a $\varnothing$. L'intersezione di due intervalli di questo tipo è un intervallo oppure è vuota, e il complementare di uno è un'unione di al più due intervalli. Quindi $\mathcal{A}$ è un'algebra nel senso del Capitolo 2. Non è una σ-algebra, poiché l'unione degli intervalli $(\frac{1}{2n+1}, \frac{1}{2n}]$ non appartiene a $\mathcal{A}$.

## Premisure

::: definition def:omeas-premeasure (Premisura)
Sia $\mathcal{A}$ un'algebra di sottoinsiemi di $X$. Un **premisura** su $\mathcal{A}$ è una funzione $\mu_0 : \mathcal{A} \to [0, \infty]$ con $\mu_0(\varnothing) = 0$ tale che
$$ \mu_0\Big(\bigcup_{j=1}^{\infty} A_j\Big) = \sum_{j=1}^{\infty} \mu_0(A_j) $$ {#eq:omeas-premeasure}
per ogni successione $A_1, A_2, \dots \in \mathcal{A}$ di insiemi a due a due disgiunti la cui unione appartiene ad $\mathcal{A}$. È σ-finita se $X = \bigcup_k X_k$ per insiemi $X_k \in \mathcal{A}$ con $\mu_0(X_k) < \infty$.
:::

Una premisura è finitamente additiva (si prende $A_j = \varnothing$ per $j$ abbastanza grande), quindi è monotona su $\mathcal{A}$.

::: example ex:omeas-not-premeasure
Su $X = \mathbb{N}$ sia $\mathcal{A}$ la famiglia degli insiemi finiti e degli insiemi a complementare finito. Questa è un'algebra. Sia $\mu_0(A) = 0$ per $A$ finito e $\mu_0(A) = 1$ per $A$ a complementare finito. Due insiemi disgiunti non possono entrambi avere complementare finito, quindi $\mu_0$ è finitamente additiva. Ma $\mathbb{N} = \bigcup_n \{n\}$ dà $1 = \mu_0(\mathbb{N}) \ne \sum_n \mu_0(\{n\}) = 0$. Quindi $\mu_0$ non è una premisura e nessuna misura sui sottoinsiemi di $\mathbb{N}$ la estende.
:::

::: example ex:omeas-length-premeasure
Per $A \in \mathcal{A}$, unione disgiunta di intervalli $(a_i, b_i]$, sia $\mu_0(A) = \sum_i (b_i - a_i)$. Allora $\mu_0(A) = m(A)$, quindi $\mu_0$ è una premisura, σ-finita con $X_k = (-k, k]$. Senza avere a disposizione la misura di Lebesgue, serve il ragionamento di compattezza del @thm:omeas-interval, che la @sec:omeas-stieltjes fornisce per ogni funzione crescente e continua a destra.
:::

## Il teorema di estensione

Dato una premisura $\mu_0$ su $\mathcal{A}$, si ricoprono gli insiemi con insiemi di $\mathcal{A}$, come nell'@eq:omeas-outer-from-cover:
$$ \mu^*(E) = \inf \Big\{ \sum_k \mu_0(A_k) : A_k \in \mathcal{A}, \ E \subseteq \bigcup_k A_k \Big\}. $$ {#eq:omeas-induced-outer}
Per la @prop:omeas-outer-from-cover questa è una misura esterna, la misura esterna indotta da $\mu_0$. Per la lunghezza si ottiene $m^*$: l'intervallo $(a, b]$ è contenuto in $(a, b + \varepsilon)$, e $(a, b)$ è un'unione disgiunta di intervalli $(a + \frac{b - a}{k + 1}, a + \frac{b - a}{k}]$ della stessa lunghezza totale.

::: theorem thm:omeas-extension (Estensione di una premisura)
Sia $\mu_0$ una premisura su un'algebra $\mathcal{A}$ di sottoinsiemi di $X$ e sia $\mu^*$ la misura esterna indotta da $\mu_0$.

1. $\mu^*(A) = \mu_0(A)$ per ogni $A \in \mathcal{A}$.
2. Ogni insieme di $\mathcal{A}$ è $\mu^*$-misurabile. Quindi la restrizione $\mu$ di $\mu^*$ alla σ-algebra $\sigma(\mathcal{A})$ generata da $\mathcal{A}$ è una misura che estende $\mu_0$.
3. Se $\nu$ è una misura su $\sigma(\mathcal{A})$ che estende $\mu_0$, allora $\nu(E) \le \mu(E)$ per ogni $E \in \sigma(\mathcal{A})$, con uguaglianza quando $\mu(E) < \infty$. Se $\mu_0$ è σ-finita, allora $\nu = \mu$.
:::

::: proof
*Parte 1.* L'insieme $A$ ricopre se stesso, quindi $\mu^*(A) \le \mu_0(A)$. Per la disuguaglianza opposta sia $A \subseteq \bigcup_k A_k$ con $A_k \in \mathcal{A}$. Gli insiemi $B_k = A \cap A_k \setminus (A_1 \cup \dots \cup A_{k-1})$ appartengono ad $\mathcal{A}$, sono a due a due disgiunti, sono contenuti in $A_k$ e la loro unione è $A$. Qui si usa che $\mu_0$ è una premisura:
$$ \mu_0(A) = \sum_k \mu_0(B_k) \le \sum_k \mu_0(A_k). $$
Prendendo l'estremo inferiore sui ricoprimenti si ottiene $\mu_0(A) \le \mu^*(A)$.

*Parte 2.* Come nel @lem:omeas-half-line, sia $A \in \mathcal{A}$, sia $\mu^*(E) < \infty$ e prendi un ricoprimento $A_k \in \mathcal{A}$ di $E$ con $\sum_k \mu_0(A_k) \le \mu^*(E) + \varepsilon$. Gli insiemi $A_k \cap A$ ricoprono $E \cap A$, gli insiemi $A_k \setminus A$ ricoprono $E \setminus A$, e $\mu_0(A_k) = \mu_0(A_k \cap A) + \mu_0(A_k \setminus A)$. Quindi
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \sum_k \mu_0(A_k \cap A) + \sum_k \mu_0(A_k \setminus A) \le \mu^*(E) + \varepsilon. $$
Dunque $\mathcal{A} \subseteq \mathcal{M}_{\mu^*}$. Per il @thm:omeas-caratheodory, $\mathcal{M}_{\mu^*}$ è una σ-algebra, quindi contiene $\sigma(\mathcal{A})$, e $\mu^*$ è una misura su di essa. Con la parte 1, $\mu$ estende $\mu_0$.

*Parte 3.* Sia $E \in \sigma(\mathcal{A})$ e siano $A_k \in \mathcal{A}$ insiemi che ricoprono $E$. Allora $\nu(E) \le \sum_k \nu(A_k) = \sum_k \mu_0(A_k)$, e l'estremo inferiore sui ricoprimenti dà $\nu(E) \le \mu(E)$.

Ora sia $\mu(E) < \infty$ e $\varepsilon > 0$. Prendi un ricoprimento con $\sum_k \mu_0(A_k) < \mu(E) + \varepsilon$ e sia $B = \bigcup_k A_k$. Le unioni finite $A_1 \cup \dots \cup A_n$ appartengono ad $\mathcal{A}$, dove $\nu$ e $\mu$ coincidono, e crescono verso $B$; per la continuità dal basso $\nu(B) = \mu(B)$. Inoltre $\mu(B) \le \sum_k \mu_0(A_k) < \mu(E) + \varepsilon$, quindi $\mu(B \setminus E) < \varepsilon$, e per la prima parte $\nu(B \setminus E) \le \mu(B \setminus E) < \varepsilon$. Perciò
$$ \mu(E) \le \mu(B) = \nu(B) = \nu(E) + \nu(B \setminus E) < \nu(E) + \varepsilon. $$
Quindi $\mu(E) \le \nu(E)$, e le due sono uguali.

Se $\mu_0$ è σ-finita, si possono supporre gli $X_k$ a due a due disgiunti (sostituendo $X_k$ con $X_k \setminus (X_1 \cup \dots \cup X_{k-1})$). Per ogni $E \in \sigma(\mathcal{A})$ gli insiemi $E \cap X_k$ hanno misura finita, quindi
$$ \nu(E) = \sum_k \nu(E \cap X_k) = \sum_k \mu(E \cap X_k) = \mu(E). $$
:::

Il teorema è spesso attribuito a Carathéodory e Hahn. Il teorema $\pi$-$\lambda$ dà una seconda strada verso l'unicità (@thm:salg-uniqueness, @cor:salg-line).

::: corollary cor:omeas-length-unique
La misura di Lebesgue è l'unica misura $\nu$ sugli insiemi di Borel di $\mathbb{R}$ con $\nu((a, b]) = b - a$ per ogni $a < b$.
:::

::: proof
Una $\nu$ di questo tipo assegna a ogni insieme di $\mathcal{A}$ la misura $\mu_0$ dell'@ex:omeas-length-premeasure, per l'additività finita e, per gli intervalli non limitati, per la continuità dal basso. L'algebra $\mathcal{A}$ genera gli insiemi di Borel, poiché ogni intervallo aperto è un'unione numerabile di insiemi $(a, b]$, e $\mu_0$ è σ-finita. Quindi $\nu = m$ sugli insiemi di Borel per il @thm:omeas-extension.
:::

## Quando l'unicità non vale

::: example ex:omeas-not-unique
Sia $X = \mathbb{Q}$, sia $\mathcal{A}$ la famiglia delle unioni finite e disgiunte di insiemi $(a, b] \cap \mathbb{Q}$ e sia $\mu_0(A) = \infty$ per ogni $A \in \mathcal{A}$ non vuoto. Questo è una premisura che non è σ-finita. Poiché $\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$, la σ-algebra $\sigma(\mathcal{A})$ contiene tutti i sottoinsiemi di $\mathbb{Q}$. La misura di conteggio e il doppio della misura di conteggio estendono entrambi $\mu_0$, poiché ogni insieme non vuoto di $\mathcal{A}$ è infinito. Quindi la parte 3 richiede l'ipotesi di σ-finitezza.
:::

La misura $\mu$ è definita su tutto $\mathcal{M}_{\mu^*}$, che può essere più grande di $\sigma(\mathcal{A})$: per la lunghezza è $\mathcal{L}$. Per una premisura σ-finita gli insiemi aggiuntivi differiscono dagli insiemi di $\sigma(\mathcal{A})$ per insiemi di misura nulla, come nel @cor:omeas-borel-modulo-null (@exr:omeas-completion).

::: check chk:omeas-extension
1. La famiglia delle unioni finite di intervalli aperti di $\mathbb{R}$ è un'algebra?
2. Nella parte 1 della dimostrazione, perché non si può scrivere $\mu_0(A) \le \sum_k \mu_0(A_k)$ senza gli insiemi $B_k$?
3. Su $X = \{1, 2, 3\}$ sia $\mathcal{A} = \{\varnothing, \{1\}, \{2, 3\}, X\}$ e $\mu_0(\{1\}) = 1$, $\mu_0(\{2, 3\}) = 2$. Descrivi tutte le misure sui sottoinsiemi di $X$ che estendono $\mu_0$, e la misura $\mu$ del @thm:omeas-extension.
:::
