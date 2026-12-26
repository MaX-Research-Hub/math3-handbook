---
title: Anelli di valutazione
source: content/A7-commutative-algebra/10-valuations-dedekind/02-dede-valuation.md
source_hash: "a86cf602"
translator: agent
reviewed_by: ""
---

In $\mathbb{Q}$ fissiamo un primo $p$. Ogni frazione non nulla si può scrivere come $p^n a/b$ con $p \nmid a$ e $p \nmid b$. Per $n \ge 0$ essa appartiene a $\mathbb{Z}_{(p)}$, e per $n \le 0$ vi appartiene la sua inversa. Questa proprietà definisce una classe di anelli.

::: definition def:dede-valuation-ring (Anello di valutazione)
Sia $K$ un campo. Un sottoanello $V$ di $K$ è un **anello di valutazione** di $K$ quando per ogni $\alpha \in K$ non nullo almeno uno tra $\alpha$ e $\alpha^{-1}$ appartiene a $V$.
:::

::: lean def:dede-valuation-ring
:::

Allora $K$ è il campo delle frazioni di $V$, poiché $\alpha = \alpha/1$ oppure $\alpha = 1/\alpha^{-1}$. Diciamo quindi che un dominio è un anello di valutazione quando è un anello di valutazione del proprio campo delle frazioni. Il campo $K$ è un anello di valutazione di sé stesso. L'anello $\mathbb{Z}$ non lo è, poiché non contiene né $2/3$ né $3/2$.

::: proposition prop:dede-valuation-local (Prime proprietà)
Sia $V$ un anello di valutazione di $K$.

1. Per ideali $I$ e $J$ di $V$, vale $I \subseteq J$ oppure $J \subseteq I$.
2. $V$ è un anello locale.
3. Ogni ideale finitamente generato di $V$ è principale.
4. $V$ è integralmente chiuso.
:::

::: proof
1. Supponiamo $I \not\subseteq J$ e prendiamo $a \in I$ con $a \notin J$. Sia $b \in J$ non nullo. Se $a/b \in V$, allora $a = (a/b)b \in J$, il che è falso. Quindi $b/a \in V$, e $b = (b/a)a \in I$. Dunque $J \subseteq I$.
2. L'anello $V$ non è nullo, quindi possiede un ideale massimale. Di due ideali massimali uno contiene l'altro per il punto 1, quindi coincidono.
3. Tra gli ideali generati da ciascuno dei generatori dati ce n'è uno più grande di tutti, per il punto 1. Contiene tutti i generatori.
4. Sia $\alpha \in K$ tale che $\alpha^n + c_1\alpha^{n-1} + \dots + c_n = 0$ con $c_i \in V$ e $n \ge 1$. Se $\alpha \notin V$, allora $\alpha^{-1} \in V$. Moltiplicando l'equazione per $\alpha^{-(n-1)}$ si ottiene $\alpha = -(c_1 + c_2\alpha^{-1} + \dots + c_n\alpha^{-(n-1)}) \in V$, una contraddizione.
:::

::: lean prop:dede-valuation-local
:::

## Valutazioni

L'esponente $n$ di $p^n a/b$ diventa, in generale, un elemento di un gruppo ordinato. Un *gruppo abeliano ordinato* è un gruppo abeliano $\Gamma$ munito di un ordine totale tale che $\gamma \le \delta$ implica $\gamma + \varepsilon \le \delta + \varepsilon$. Esempi sono $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$, e $\mathbb{Z}^2$ con l'ordine lessicografico: $(i, j) < (i', j')$ quando $i < i'$, oppure $i = i'$ e $j < j'$. In un gruppo di questo tipo $n\gamma = 0$ con $n \ge 1$ implica $\gamma = 0$, poiché $\gamma > 0$ dà $n\gamma > 0$.

::: definition def:dede-valuation (Valutazione, gruppo dei valori)
Sia $K$ un campo e $\Gamma$ un gruppo abeliano ordinato. Una **valutazione** su $K$ con valori in $\Gamma$ è un'applicazione $v \colon K^\times \to \Gamma$ tale che per ogni $\alpha, \beta \in K^\times$

1. $v(\alpha\beta) = v(\alpha) + v(\beta)$;
2. $v(\alpha + \beta) \ge \min(v(\alpha), v(\beta))$ se $\alpha + \beta \ne 0$.

Il sottogruppo $v(K^\times)$ di $\Gamma$ è il **gruppo dei valori** di $v$. Una **valutazione discreta** è una valutazione con gruppo dei valori $\mathbb{Z}$. Poniamo $v(0) = \infty$, maggiore di ogni elemento di $\Gamma$.
:::

::: lean def:dede-valuation
:::

Abbiamo $v(1) = 0$ e $2v(-1) = v(1) = 0$, quindi $v(-1) = 0$ e $v(-\alpha) = v(\alpha)$. Nella regola 2 vale l'uguaglianza quando i due valori sono distinti:
$$ v(\alpha) < v(\beta) \implies v(\alpha + \beta) = v(\alpha) . $$ {#eq:dede-min}
Infatti $\alpha = (\alpha + \beta) - \beta$ dà $v(\alpha) \ge \min(v(\alpha + \beta), v(\beta))$. Poiché $v(\beta) > v(\alpha)$, il minimo è $v(\alpha + \beta)$, quindi $v(\alpha) \ge v(\alpha + \beta) \ge v(\alpha)$.

Ecco tre esempi. La valutazione $p$-adica $v_p(p^n a/b) = n$ su $\mathbb{Q}$ è discreta. Su $k(x)$, l'ordine di annullamento in $0$ è discreto, con $v(x^n f/g) = n$ per $f(0) \ne 0$ e $g(0) \ne 0$. Su ogni campo la *valutazione banale* ha $v(\alpha) = 0$ per ogni $\alpha \ne 0$, con gruppo dei valori $0$.

La prossima proposizione afferma che anelli di valutazione e valutazioni sono la stessa cosa. La @fig:dede-valuation lo mostra per $\mathbb{Z}_{(p)}$.

::: figure fig:dede-valuation {fig=a7-dede-valuation width=0.85}
La valutazione $2$-adica su $\mathbb{Q}$. Ogni numero è collocato sopra il proprio valore nel gruppo dei valori $\mathbb{Z}$. I punti pieni, con valore almeno $0$, appartengono all'anello di valutazione $\mathbb{Z}_{(2)}$. Sul valore $0$, cerchiato, stanno gli elementi invertibili, e i punti vuoti corrispondono ai numeri fuori dall'anello.
:::

::: proposition prop:dede-value-group (Gli anelli di valutazione provengono da valutazioni)
1. Sia $v$ una valutazione su $K$. Allora $V = \{\alpha \in K : v(\alpha) \ge 0\}$ è un anello di valutazione di $K$. I suoi elementi invertibili sono gli $\alpha$ con $v(\alpha) = 0$, e il suo ideale massimale è $\{\alpha : v(\alpha) > 0\}$.
2. Sia $V$ un anello di valutazione di $K$. Ordiniamo il gruppo $K^\times/V^\times$ ponendo $\alpha V^\times \le \beta V^\times$ quando $\beta/\alpha \in V$. Si ottiene un gruppo abeliano ordinato, e $K^\times \to K^\times/V^\times$ è una valutazione il cui anello di valutazione è $V$.
3. Siano $v$ e $v'$ due valutazioni su $K$ con lo stesso anello di valutazione. Esiste allora un isomorfismo di gruppi ordinati $\varphi \colon v(K^\times) \to v'(K^\times)$ tale che $v' = \varphi \circ v$ su $K^\times$.
:::

::: proof
1. Le due regole e $v(-1) = 0$ mostrano che $V$ è un sottoanello. Poiché $v(\alpha^{-1}) = -v(\alpha)$, uno tra $\alpha$ e $\alpha^{-1}$ appartiene a $V$, ed entrambi vi appartengono esattamente quando $v(\alpha) = 0$. L'ideale massimale di un anello locale è l'insieme dei suoi elementi non invertibili.
2. La relazione non dipende dai rappresentanti. È transitiva poiché $V$ è chiuso per prodotto, e antisimmetrica poiché $\beta/\alpha$ e $\alpha/\beta$ in $V$ sono invertibili. È totale poiché $V$ è un anello di valutazione, ed è compatibile con la moltiplicazione. Per la regola 2 sia $v(\alpha) \le v(\beta)$. Allora $(\alpha + \beta)/\alpha = 1 + \beta/\alpha \in V$, quindi $v(\alpha + \beta) \ge v(\alpha)$. Gli elementi di valore almeno $v(1)$ sono quelli di $V$.
3. Per il punto 1 entrambe le applicazioni hanno nucleo $V^\times$, quindi entrambi i gruppi dei valori sono $K^\times/V^\times$ come gruppi. In entrambi, $v(\alpha) \le v(\beta)$ significa $\beta/\alpha \in V$.
:::

::: lean prop:dede-value-group
:::

Possiamo quindi parlare del gruppo dei valori di $V$. È $0$ esattamente quando $V = K$. Il prossimo esempio ha un gruppo dei valori che non è un sottogruppo di $\mathbb{R}$.

::: example ex:dede-lex (Una valutazione con gruppo dei valori $\mathbb{Z}^2$)
Sia $K = k(x, y)$. Per un polinomio non nullo $f = \sum c_{ij}x^iy^j$ sia $v(f)$ la più piccola coppia $(i, j)$ con $c_{ij} \ne 0$ nell'ordine lessicografico su $\mathbb{Z}^2$. Il prodotto dei termini minimi di $f$ e $g$ è il termine minimo di $fg$, quindi $v(fg) = v(f) + v(g)$. Un termine di $f + g$ è un termine di $f$ oppure di $g$, quindi vale la regola 2. Poniamo $v(f/g) = v(f) - v(g)$. Questo non dipende dalla frazione, e dopo aver portato due frazioni a denominatore comune la regola 2 segue dal caso dei polinomi. Abbiamo $v(x) = (1, 0)$ e $v(y) = (0, 1)$, quindi il gruppo dei valori è $\mathbb{Z}^2$.

Sia $V$ l'anello di valutazione. Ogni valore positivo è almeno $(0, 1)$, quindi l'ideale massimale è $(y)$. Ma $v(x) > nv(y)$ per ogni $n$, quindi $x$ è divisibile per ogni potenza di $y$ (@fig:dede-lex). In
$$ (x) \subset (x/y) \subset (x/y^2) \subset \cdots $$
ogni inclusione è propria, quindi $V$ non è noetheriano. Insieme a $0$, gli elementi il cui valore ha prima coordinata positiva formano un primo $\mathfrak{p}$, l'unione di questa catena, e $0 \subset \mathfrak{p} \subset (y)$. Dunque $\dim V \ge 2$. L'@exr:dede-lex descrive $V$ per sostituzione.
:::

::: figure fig:dede-lex {fig=a7-dede-lex width=0.6}
Il gruppo dei valori $\mathbb{Z}^2$ con l'ordine lessicografico, dove $x$ ha valore $(1, 0)$ e $y$ ha valore $(0, 1)$. I punti pieni nella regione ombreggiata sono i valori maggiori o uguali a $0$: l'origine, i punti sopra di essa e tutti quelli alla sua destra. I punti vuoti sono negativi. Il valore di $x$ è maggiore di tutti i valori di $y, y^2, y^3$ e così via.
:::

## Ogni anello locale sta sotto un anello di valutazione

Siano $B \subseteq C$ anelli locali con ideali massimali $\mathfrak{m}_B$ e $\mathfrak{m}_C$. Diciamo che $C$ *domina* $B$ quando $\mathfrak{m}_C \cap B = \mathfrak{m}_B$. Per questo basta che $\mathfrak{m}_B \subseteq \mathfrak{m}_C$, poiché allora $\mathfrak{m}_C \cap B$ è un ideale proprio di $B$ che contiene $\mathfrak{m}_B$. Per esempio $\mathbb{Z}_{(p)}$ è dominato da $\mathbb{Z}_{(p)}$ e non da $\mathbb{Q}$.

::: theorem thm:dede-existence (Esistenza degli anelli di valutazione)
Sia $K$ un campo e $A$ un sottoanello di $K$ che è un anello locale. Esiste allora un anello di valutazione $V$ di $K$ che contiene $A$ e lo domina.
:::

::: proof
L'idea è prendere un sottoanello locale il più grande possibile rispetto alla relazione di dominanza, e mostrare che è un anello di valutazione.

*Esiste un anello massimale.* Sia $S$ l'insieme dei sottoanelli locali di $K$ che dominano $A$, ordinato per dominanza. Contiene $A$. Sia $(B_i)$ una catena non vuota in $S$ con ideali massimali $\mathfrak{m}_i$, e poniamo $C = \bigcup B_i$ e $\mathfrak{n} = \bigcup \mathfrak{m}_i$. Allora $C$ è un sottoanello e $\mathfrak{n}$ è un ideale di $C$, poiché un numero finito di elementi sta sempre in un solo $B_i$. Se $c \in B_i$ non appartiene a $\mathfrak{n}$, allora $c \notin \mathfrak{m}_i$, quindi $c$ è un elemento invertibile di $B_i$ e di $C$. Inoltre $1 \notin \mathfrak{n}$. Dunque $C$ è un anello locale con ideale massimale $\mathfrak{n}$, e domina ogni $B_i$ perché $\mathfrak{m}_i \subseteq \mathfrak{n}$. Per il [[zorns-lemma|lemma di Zorn]], $S$ ha un elemento massimale $V$, con ideale massimale $\mathfrak{m}$.

*Uno tra due ideali è proprio.* Sia $\alpha \in K$ non nullo. Dimostriamo che $\mathfrak{m}V[\alpha] \ne V[\alpha]$ oppure $\mathfrak{m}V[\alpha^{-1}] \ne V[\alpha^{-1}]$. Supponiamo il contrario. Allora esistono le equazioni
$$ 1 = a_0 + a_1\alpha + \dots + a_r\alpha^r, \qquad 1 = b_0 + b_1\alpha^{-1} + \dots + b_s\alpha^{-s} $$ {#eq:dede-two-equations}
con tutti $a_i, b_j \in \mathfrak{m}$. Prendiamo $r$ e $s$ il più piccoli possibile. Entrambi sono almeno $1$, poiché $1 \notin \mathfrak{m}$. Scambiando $\alpha$ e $\alpha^{-1}$ se necessario, possiamo supporre $r \ge s$. L'elemento $1 - b_0$ è invertibile in $V$. Quindi la seconda equazione, moltiplicata per $\alpha^r(1 - b_0)^{-1}$, dà
$$ \alpha^r = c_1\alpha^{r-1} + \dots + c_s\alpha^{r-s}, \qquad c_j = (1 - b_0)^{-1}b_j \in \mathfrak{m} . $$
Sostituiamo questa espressione nel termine $a_r\alpha^r$ della prima equazione. Il risultato è un'equazione della stessa forma con un $r$ più piccolo, una contraddizione.

*L'anello massimale è un anello di valutazione.* Scambiando $\alpha$ e $\alpha^{-1}$ se necessario, sia $\mathfrak{m}V[\alpha] \ne V[\alpha]$. Scegliamo un ideale massimale $\mathfrak{n}$ di $V[\alpha]$ che contiene $\mathfrak{m}V[\alpha]$. Allora la localizzazione $V[\alpha]_{\mathfrak{n}} \subseteq K$ è un anello locale il cui ideale massimale contiene $\mathfrak{m}$, quindi domina $V$. Per massimalità coincide con $V$. Dunque $\alpha \in V$.
:::

::: lean thm:dede-existence
:::

Se $\mathfrak{p}$ è un ideale primo di un qualsiasi sottoanello $A$ di $K$, il teorema applicato ad $A_{\mathfrak{p}}$ dà un anello di valutazione $V \supseteq A$ di $K$ il cui ideale massimale ha intersezione $\mathfrak{p}$ con $A$.

::: corollary cor:dede-intersection (Chiusura integrale come intersezione)
Sia $A$ un sottoanello di un campo $K$. La chiusura integrale di $A$ in $K$ è l'intersezione di tutti gli anelli di valutazione di $K$ che contengono $A$.
:::

::: proof
Se $\alpha \in K$ è intero su $A$ e $V \supseteq A$ è un anello di valutazione di $K$, allora $\alpha$ è intero su $V$, quindi $\alpha \in V$ per la @prop:dede-valuation-local. Per il viceversa, supponiamo che $\alpha$ non sia intero su $A$. L'@exr:dede-intersection trova un anello di valutazione di $K$ che contiene $A[\alpha^{-1}]$ e ha $\alpha^{-1}$ nel proprio ideale massimale. Non contiene $\alpha$.
:::

::: lean cor:dede-intersection
:::

Per $A = \mathbb{Z}$ e $K = \mathbb{Q}$ gli anelli di valutazione sono $\mathbb{Q}$ e gli anelli $\mathbb{Z}_{(p)}$. Per vederlo, sia $V \ne \mathbb{Q}$ uno di questi anelli, con ideale massimale $\mathfrak{m}$. Contiene $\mathbb{Z}$, e $\mathfrak{m} \cap \mathbb{Z}$ è un ideale primo. Non è $0$, altrimenti tutti gli interi non nulli sarebbero elementi invertibili di $V$. Quindi è $(p)$ per un primo $p$, e $\mathbb{Z}_{(p)} \subseteq V$. Se $V$ fosse più grande, conterrebbe un $p^{-n}u$ con $n \ge 1$ e $u$ elemento invertibile di $\mathbb{Z}_{(p)}$, quindi $p^{-1} \in V$, contro $p \in \mathfrak{m}$. Il corollario afferma allora che una frazione il cui denominatore non è divisibile per nessun primo è un intero.

::: check chk:dede-valuation
1. Nell'anello di valutazione dell'@ex:dede-lex, quali tra $y/x$, $x/y$ e $(x + y)/y$ appartengono all'anello, e quali sono invertibili?
2. Calcola $v_2(12/5 + 3/4)$ con l'@eq:dede-min.
3. $\mathbb{Z}_{(2)} \cap \mathbb{Z}_{(3)}$ è un anello di valutazione di $\mathbb{Q}$?
:::
