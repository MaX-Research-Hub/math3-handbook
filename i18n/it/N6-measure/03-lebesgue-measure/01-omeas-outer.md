---
title: Misura esterna
source: content/N6-measure/03-lebesgue-measure/01-omeas-outer.md
source_hash: "1d283852"
translator: agent
reviewed_by: ""
---

Un intervallo con estremi $a \le b$ ha lunghezza $\ell = b - a$, che sia aperto, chiuso o semiaperto. Gli altri insiemi ricevono una misura tramite i ricoprimenti, come nella @fig:omeas-opening. Le prime sei sezioni lavorano in $\mathbb{R}$, e la @sec:omeas-rn passa a $\mathbb{R}^n$.

## Ricoprimenti con intervalli

Un ricoprimento di $E \subseteq \mathbb{R}$ con intervalli aperti è una successione $I_1, I_2, \dots$ di intervalli aperti con $E \subseteq \bigcup_k I_k$. Ammettiamo l'intervallo vuoto $(a, a)$ di lunghezza $0$, così anche un elenco finito è un ricoprimento.

::: definition def:omeas-lebesgue-outer (Misura esterna di Lebesgue)
La **misura esterna di Lebesgue** di un insieme $E \subseteq \mathbb{R}$ è
$$ m^*(E) = \inf \Big\{ \sum_{k=1}^{\infty} \ell(I_k) : I_1, I_2, \dots \text{ intervalli aperti con } E \subseteq \bigcup_{k=1}^{\infty} I_k \Big\}. $$ {#eq:omeas-outer}
È un numero di $[0, \infty]$ ed è definita per ogni sottoinsieme di $\mathbb{R}$.
:::

::: example ex:omeas-opening-set
Prendi l'insieme $E$ della @fig:omeas-opening, l'intervallo $[0.2, 0.5]$ insieme ai punti $p_n = 0.9 - 0.3 \cdot 2^{-n}$ per $n \ge 0$ e al loro limite $0.9$. Fissa $\delta > 0$. Ricopri $[0.2, 0.5]$ con $(0.2 - \delta, 0.5 + \delta)$, il punto $p_n$ con un intervallo aperto di lunghezza $\delta 2^{-n}$, e il punto $0.9$ con un intervallo aperto di lunghezza $\delta$. La lunghezza totale è
$$ 0.3 + 2\delta + \sum_{n=0}^{\infty} \delta 2^{-n} + \delta = 0.3 + 5\delta. $$
Quindi $m^*(E) \le 0.3 + 5\delta$ per ogni $\delta > 0$, e $m^*(E) \le 0.3$. Il @thm:omeas-interval qui sotto mostra che $m^*([0.2, 0.5]) = 0.3$, e poiché ogni ricoprimento di $E$ ricopre anche $[0.2, 0.5]$, otteniamo $m^*(E) = 0.3$. I punti non aggiungono nulla.
:::

Lo stesso trucco funziona per qualsiasi successione di punti. La @fig:omeas-rationals elenca i razionali di $[0, 1]$ per denominatore, come nel Capitolo 1, e pone un intervallo di lunghezza $\varepsilon 2^{-n}$ attorno all'$n$-esimo.

::: figure fig:omeas-rationals {fig=n6-omeas-rationals width=0.85}
Intervalli aperti attorno ai primi otto razionali di $[0, 1]$. La riga $n$ è l'intervallo di lunghezza $\varepsilon/2^n$ centrato in $r_n$, disegnato per $\varepsilon = 1$. Le lunghezze si dimezzano da riga a riga, così tutti gli intervalli insieme hanno lunghezza totale $\varepsilon$, per quanti razionali si prendano.
:::

::: proposition prop:omeas-countable-null
Ogni insieme numerabile $E \subseteq \mathbb{R}$ ha $m^*(E) = 0$. Un insieme $E$ ha misura nulla nel senso della @def:leb-measure-zero esattamente quando $m^*(E) = 0$.
:::

::: proof
Elenca $E$ come $x_1, x_2, \dots$ (se $E$ è finito, l'elenco è finito). Per $\varepsilon > 0$ poni $I_n = (x_n - \varepsilon 2^{-n-1}, x_n + \varepsilon 2^{-n-1})$. Questi intervalli ricoprono $E$ e le loro lunghezze sommano a $\sum_n \varepsilon 2^{-n} = \varepsilon$. Quindi $m^*(E) \le \varepsilon$ per ogni $\varepsilon > 0$, e $m^*(E) = 0$.

N3 dice che $E$ ha misura nulla se per ogni $\varepsilon > 0$ esiste un ricoprimento di $E$ con intervalli aperti di lunghezza totale minore di $\varepsilon$. Questo dice esattamente che l'estremo inferiore nell'@eq:omeas-outer è $0$.
:::

Quindi $m^*(\mathbb{Q}) = 0$, benché $\mathbb{Q}$ sia denso in $\mathbb{R}$. La misura esterna non vede la densità.

## Tre proprietà

::: proposition prop:omeas-outer-properties
La misura esterna di Lebesgue ha queste proprietà.

1. $m^*(\varnothing) = 0$.
2. Se $A \subseteq B$, allora $m^*(A) \le m^*(B)$.
3. Per ogni successione di insiemi $E_1, E_2, \dots$,
$$ m^*\Big(\bigcup_{j=1}^{\infty} E_j\Big) \le \sum_{j=1}^{\infty} m^*(E_j). $$ {#eq:omeas-subadditive}
:::

::: proof
1. L'intervallo vuoto ricopre $\varnothing$.
2. Ogni ricoprimento di $B$ è un ricoprimento di $A$, quindi l'estremo inferiore per $A$ è preso su una famiglia più grande.
3. Se qualche $m^*(E_j) = \infty$, non c'è nulla da dimostrare. Altrimenti fissa $\varepsilon > 0$. Per ogni $j$ scegli un ricoprimento $I_{j,1}, I_{j,2}, \dots$ di $E_j$ con $\sum_k \ell(I_{j,k}) \le m^*(E_j) + \varepsilon 2^{-j}$. Tutti gli intervalli $I_{j,k}$ insieme formano una famiglia numerabile che ricopre $\bigcup_j E_j$. Elencali in un'unica successione. Una somma di termini non negativi non dipende dall'ordine, quindi
$$ m^*\Big(\bigcup_j E_j\Big) \le \sum_j \sum_k \ell(I_{j,k}) \le \sum_j \big(m^*(E_j) + \varepsilon 2^{-j}\big) = \sum_j m^*(E_j) + \varepsilon. $$
Fai tendere $\varepsilon$ a $0$.
:::

La proprietà 3 è la subadditività numerabile. La dimostrazione distribuisce l'errore $\varepsilon$ in pezzi $\varepsilon 2^{-j}$, uno per ogni insieme, e questo schema ritorna spesso.

I ricoprimenti si spostano con l'insieme. Se $I_k$ ricopre $E$, allora $I_k + x$ ricopre $E + x = \{e + x : e \in E\}$, con le stesse lunghezze, e $r I_k$ ricopre $r E$ per $r \ne 0$, con lunghezze moltiplicate per $|r|$. Entrambe le applicazioni sono invertibili, quindi
$$ m^*(E + x) = m^*(E), \qquad m^*(rE) = |r| \, m^*(E). $$ {#eq:omeas-translate}

## La misura esterna di un intervallo

Dobbiamo ancora verificare che la misura esterna dia a un intervallo la sua lunghezza. La disuguaglianza difficile è che nessun ricoprimento con molti intervalli può battere un singolo intervallo, e per questo ci serve la compattezza.

::: theorem thm:omeas-interval (La misura esterna di un intervallo è la sua lunghezza)
Per ogni intervallo $I$ con estremi $a \le b$, aperto, chiuso o semiaperto, $m^*(I) = b - a$. Ogni intervallo non limitato ha misura esterna $\infty$.
:::

::: proof
Sia prima $I = [a, b]$. Il ricoprimento $(a - \varepsilon, b + \varepsilon)$ dà $m^*([a, b]) \le b - a + 2\varepsilon$ per ogni $\varepsilon > 0$.

Per l'altra disuguaglianza siano $I_1, I_2, \dots$ intervalli aperti che ricoprono $[a, b]$. Mostriamo che $\sum_k \ell(I_k) \ge b - a$. L'intervallo $[a, b]$ è compatto, quindi per il teorema di Heine e Borel (@thm:heine-borel) un numero finito degli $I_k$ lo ricopre già. Basta mostrare che questi intervalli hanno lunghezza totale almeno $b - a$.

Scegli tra essi un intervallo $(a_1, b_1)$ che contiene $a$. Se $b_1 > b$, fermati. Altrimenti $b_1 \in [a, b]$, quindi qualche intervallo $(a_2, b_2)$ della famiglia finita contiene $b_1$. Allora $a_2 < b_1 < b_2$. Se $b_2 > b$, fermati; altrimenti scegli $(a_3, b_3)$ che contiene $b_2$, e così via. Gli estremi destri crescono, $b_1 < b_2 < \cdots$, quindi nessun intervallo viene scelto due volte, e il processo si ferma dopo al massimo tanti passi quanti sono gli intervalli della famiglia, in qualche $(a_N, b_N)$ con $b_N > b$. Poiché $a_{i+1} < b_i$ per ogni $i$,
$$ \sum_{i=1}^{N} (b_i - a_i) = b_N - a_1 + \sum_{i=1}^{N-1} (b_i - a_{i+1}) > b_N - a_1 > b - a. $$
Gli intervalli scelti sono alcuni degli $I_k$, quindi $\sum_k \ell(I_k) \ge b - a$. Questo dà $m^*([a, b]) \ge b - a$.

Se $I$ è un intervallo limitato qualsiasi con estremi $a < b$, allora $[a + \varepsilon, b - \varepsilon] \subseteq I \subseteq [a, b]$ per $\varepsilon > 0$ abbastanza piccolo, e per la monotonia $b - a - 2\varepsilon \le m^*(I) \le b - a$. Un intervallo non limitato contiene gli intervalli $[c, c + n]$ per ogni $n$, quindi la sua misura esterna è almeno $n$ per ogni $n$.
:::

N3 ha dimostrato la stessa disuguaglianza nel @thm:leb-interval-not-null. Con l'@eq:omeas-subadditive mostra che gli irrazionali di $[0, 1]$ hanno misura esterna $1$, benché non contengano alcun intervallo (@exr:omeas-rationals-cover).

## La misura esterna non è additiva

Il Capitolo 1 ha costruito un insieme di Vitali $V \subseteq [0, 1)$ le cui traslazioni $V + q$ per i razionali $q \in [-1, 1]$ sono a due a due disgiunte, e la loro unione contiene $[0, 1)$ ed è contenuta in $[-1, 2)$. Se $m^*$ fosse numerabilmente additiva su questi insiemi, allora per l'@eq:omeas-translate
$$ 1 \le \sum_{q} m^*(V + q) = \sum_q m^*(V) \le 3, $$
il che è impossibile: una somma di infinite copie di un numero è $0$ o $\infty$. La sezione successiva trova un'ampia famiglia di insiemi su cui $m^*$ è additiva.

## Misure esterne in generale

Le tre proprietà della @prop:omeas-outer-properties sono tutte quelle che usa la sezione successiva. Diamo loro un nome.

::: definition def:omeas-outer-measure (Misura esterna)
Una **misura esterna** su un insieme $X$ è una funzione $\mu^*$ da tutti i sottoinsiemi di $X$ a $[0, \infty]$ tale che $\mu^*(\varnothing) = 0$, $\mu^*(A) \le \mu^*(B)$ ogni volta che $A \subseteq B$, e $\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j)$ per ogni successione di sottoinsiemi $E_j$.
:::

::: example ex:omeas-outer-examples
1. La misura esterna di Lebesgue $m^*$ è una misura esterna su $\mathbb{R}$.
2. La funzione che conta, con $\mu^*(E)$ uguale al numero di punti di $E$ (o a $\infty$), è una misura esterna su ogni insieme.
3. Su un insieme $X$ con almeno due punti, poni $\mu^*(\varnothing) = 0$ e $\mu^*(E) = 1$ per ogni $E$ non vuoto. Questa è una misura esterna: un'unione di insiemi è vuota solo se lo sono tutti.
4. Su $\mathbb{R}$, poni $\mu^*(E) = 0$ se $E$ è numerabile e $\mu^*(E) = 1$ altrimenti. Un'unione numerabile di insiemi numerabili è numerabile, quindi la subadditività vale.
:::

La costruzione di $m^*$ funziona per ogni famiglia di insiemi con cui ricoprire. Sia $\mathcal{C}$ una famiglia di sottoinsiemi di $X$ che contiene $\varnothing$, e sia $\rho : \mathcal{C} \to [0, \infty]$ con $\rho(\varnothing) = 0$. Supponi che ogni insieme $E \subseteq X$ sia ricoperto da qualche successione in $\mathcal{C}$. Poni
$$ \mu^*(E) = \inf \Big\{ \sum_{k} \rho(C_k) : C_k \in \mathcal{C}, \ E \subseteq \bigcup_k C_k \Big\}. $$ {#eq:omeas-outer-from-cover}

::: proposition prop:omeas-outer-from-cover
La funzione $\mu^*$ dell'@eq:omeas-outer-from-cover è una misura esterna su $X$, e $\mu^*(C) \le \rho(C)$ per ogni $C \in \mathcal{C}$.
:::

::: proof
La dimostrazione della @prop:omeas-outer-properties usa solo che i ricoprimenti si possono combinare e che ogni insieme ha un ricoprimento; sostituisci $\ell$ con $\rho$. L'insieme $C$ ricopre se stesso, quindi $\mu^*(C) \le \rho(C)$.
:::

La disuguaglianza può essere stretta, poiché i ricoprimenti con insiemi più piccoli possono costare meno. Per la lunghezza, il @thm:omeas-interval dà l'uguaglianza, e la @sec:omeas-extension trova una condizione su $\rho$ che dà l'uguaglianza in generale.

::: check chk:omeas-outer
1. Usa i ricoprimenti per mostrare che $m^*(\{1/n : n \ge 1\} \cup [2, 5]) = 3$.
2. Perché la dimostrazione del @thm:omeas-interval ha bisogno del sottoricoprimento finito? Dove si spezzerebbe la catena di intervalli per una famiglia infinita?
3. Poni $\mu^*(E) = 0$ per $E \subseteq \mathbb{N}$ finito e $\mu^*(E) = 1$ per $E$ infinito. La funzione $\mu^*$ è una misura esterna su $\mathbb{N}$?
:::
