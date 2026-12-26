---
title: Misure di Lebesgue-Stieltjes
source: content/N6-measure/03-lebesgue-measure/06-omeas-stieltjes.md
source_hash: "00fac2ec"
translator: agent
reviewed_by: ""
---

Una funzione crescente $F$ può dare all'intervallo $(a, b]$ il peso $F(b) - F(a)$, come nell'integrale di Riemann-Stieltjes di N3. Dove $F$ è costante, gli intervalli pesano zero, e dove $F$ salta, un singolo punto porta peso. Questa sezione trasforma questi pesi in misure. La @fig:omeas-stieltjes mostra una funzione $F$ con una parte liscia e due salti, e la misura che essa determina.

::: figure fig:omeas-stieltjes {fig=n6-omeas-stieltjes width=0.95}
A sinistra: $F(x) = \frac14\big(1 - \cos\frac{\pi x}{3}\big) + 0.3\,[x \ge 1] + 0.2\,[x \ge 2]$ su $[0, 3]$, con $F = 0$ prima di $0$ e $F = 1$ dopo $3$. In ogni salto il punto pieno è $F(x)$ e il punto vuoto è il limite a sinistra. A destra: la misura $\mu_F$, data dalla densità $F'(x) = \frac{\pi}{12} \sin\frac{\pi x}{3}$ su $(0, 3)$ insieme alle masse puntuali $0.3$ in $1$ e $0.2$ in $2$.
:::

Per questa $F$, l'intervallo $(0.5, 2]$ ha misura
$$ \mu_F((0.5, 2]) = F(2) - F(0.5) = 0.875 - 0.0335 = 0.8415. $$
Le masse puntuali contribuiscono per $0.5$. L'intervallo $(0.5, 2)$ non contiene la massa in $2$ e ha misura $0.6415$.

## Continuità a destra

Quali funzioni possono dare una misura? Supponi che $\mu$ sia una misura sugli insiemi di Borel, finita sugli insiemi limitati, e che $\mu((a, b]) = F(b) - F(a)$ per ogni $a < b$. Allora $F$ è crescente. Gli intervalli $(a, b + \frac1n]$ decrescono a $(a, b]$, quindi per la continuità dall'alto $F(b + \frac1n) \to F(b)$: $F$ è continua a destra. Gli intervalli $(b - \frac1n, b]$ decrescono a $\{b\}$, quindi
$$ \mu(\{b\}) = F(b) - F(b-), $$ {#eq:omeas-atom}
cioè l'ampiezza del salto di $F$ in $b$. Non servono altre condizioni.

::: definition def:omeas-stieltjes (Misura di Lebesgue-Stieltjes)
Sia $F : \mathbb{R} \to \mathbb{R}$ crescente e continua a destra. Una **misura di Lebesgue-Stieltjes** di $F$ è una misura $\mu_F$ sugli insiemi di Borel di $\mathbb{R}$ tale che
$$ \mu_F((a, b]) = F(b) - F(a) \quad \text{per ogni } a < b. $$ {#eq:omeas-stieltjes}
:::

## Esistenza e unicità

::: theorem thm:omeas-stieltjes (Misure di Lebesgue-Stieltjes)
1. Per ogni funzione crescente e continua a destra $F : \mathbb{R} \to \mathbb{R}$ esiste esattamente una misura di Borel $\mu_F$ con l'@eq:omeas-stieltjes. Due funzioni $F$ e $G$ di questo tipo danno la stessa misura esattamente quando $F - G$ è costante.
2. Ogni misura di Borel $\mu$ su $\mathbb{R}$ finita sugli insiemi limitati è $\mu_F$ per la sua funzione di ripartizione
$$ F_\mu(x) = \mu((0, x]) \text{ per } x \ge 0, \qquad F_\mu(x) = -\mu((x, 0]) \text{ per } x < 0. $$ {#eq:omeas-distribution-function}
:::

La dimostrazione definisce $\mu_0$ sull'algebra $\mathcal{A}$ della @sec:omeas-extension e la estende. Solo l'additività numerabile di $\mu_0$ richiede lavoro, e si ottiene con la catena di intervalli del @thm:omeas-interval con $F$ al posto della lunghezza.

::: proof
*La premisura.* Estendi $F$ ponendo $F(\infty) = \lim_{x \to \infty} F(x)$ e $F(-\infty) = \lim_{x \to -\infty} F(x)$, che esistono in $[-\infty, \infty]$ poiché $F$ è crescente. Per un'unione disgiunta $A = \bigcup_{i=1}^{p} (a_i, b_i]$ poni $\mu_0(A) = \sum_i (F(b_i) - F(a_i))$. La somma relativa a una partizione di $(a, b]$ è telescopica e dà $F(b) - F(a)$, e due modi di scrivere $A$ ammettono un raffinamento comune, quindi $\mu_0$ è ben definita e finitamente additiva.

*Additività numerabile.* Sia $(a, b] = \bigcup_j (a_j, b_j]$, un'unione disgiunta, prima con $a, b$ finiti. Per ogni $n$, i primi $n$ pezzi sono disgiunti e contenuti in $(a, b]$, quindi per l'additività finita $\sum_{j \le n} (F(b_j) - F(a_j)) \le F(b) - F(a)$, e al limite $\sum_j \mu_0((a_j, b_j]) \le \mu_0((a, b])$.

Per la disuguaglianza opposta fissa $\varepsilon > 0$. Qui usiamo la continuità a destra. Scegli $\delta > 0$ con $F(a + \delta) - F(a) < \varepsilon$, e per ogni $j$ scegli $\eta_j > 0$ con $F(b_j + \eta_j) - F(b_j) < \varepsilon 2^{-j}$. Gli intervalli aperti $(a_j, b_j + \eta_j)$ ricoprono l'intervallo compatto $[a + \delta, b]$, quindi ne basta un numero finito. Come nella dimostrazione del @thm:omeas-interval, scegli da essi una catena $(\alpha_1, \beta_1), \dots, (\alpha_N, \beta_N)$ con $\alpha_1 < a + \delta$, $\beta_N > b$ e $\alpha_{i+1} < \beta_i$. Poiché $F$ è crescente, $F(\beta_i) - F(\alpha_{i+1}) \ge 0$ e
$$ F(b) - F(a + \delta) \le F(\beta_N) - F(\alpha_1) \le \sum_{i=1}^{N} \big(F(\beta_i) - F(\alpha_i)\big) \le \sum_{j} \big(F(b_j + \eta_j) - F(a_j)\big). $$
L'ultima somma è al più $\sum_j (F(b_j) - F(a_j)) + \varepsilon$. Con la scelta di $\delta$,
$$ \mu_0((a, b]) = F(b) - F(a) < \sum_j \mu_0((a_j, b_j]) + 2\varepsilon. $$
Fai tendere $\varepsilon$ a $0$. Se $a = -\infty$ oppure $b = \infty$, applica il caso limitato a $(a, b] \cap (-n, n] = \bigcup_j (a_j, b_j] \cap (-n, n]$ e fai tendere $n$ a $\infty$; il primo membro tende a $F(b) - F(a)$. Un insieme generico di $\mathcal{A}$ è un'unione finita e disgiunta di intervalli, e le sue decomposizioni numerabili si spezzano in decomposizioni di ciascun intervallo. Quindi $\mu_0$ è una premisura. È σ-finita, poiché $\mu_0((-n, n]) = F(n) - F(-n) < \infty$.

*Estensione.* Per il @thm:omeas-extension, $\mu_0$ si estende a una misura su $\sigma(\mathcal{A})$, gli insiemi di Borel, e l'estensione è unica. Ogni misura di Borel che soddisfa l'@eq:omeas-stieltjes coincide con $\mu_0$ su $\mathcal{A}$, quindi è questa estensione. Aggiungere una costante a $F$ non cambia $\mu_0$. Se $\mu_F = \mu_G$, allora $F(x) - F(0) = G(x) - G(0)$ per ogni $x$, dagli intervalli $(0, x]$ oppure $(x, 0]$.

*Punto 2.* $F_\mu$ è crescente e continua a destra, come all'inizio di questa sezione, e $F_\mu(b) - F_\mu(a) = \mu((a, b])$ in ciascuno dei casi $0 \le a$, $a < 0 \le b$ e $b < 0$. Per l'unicità del punto 1, $\mu = \mu_{F_\mu}$.
:::

## Esempi

::: example ex:omeas-stieltjes-examples
1. $F(x) = x$ dà la misura di Lebesgue sugli insiemi di Borel, per il @cor:omeas-length-unique.
2. $F = 1_{[0, \infty)}$ dà la misura di Dirac $\delta_0$: per l'@eq:omeas-atom il punto $0$ ha massa $1$, e $\mu_F((a, b]) = 0$ per ogni intervallo che non contiene $0$.
3. $F(x) = \lfloor x \rfloor$ dà la misura di conteggio su $\mathbb{Z}$: ogni intero ha massa $1$ e gli intervalli aperti $(n, n + 1)$ hanno massa $0$.
4. Se $F$ ha una derivata continua $f \ge 0$, allora $\mu_F((a, b]) = \int_a^b f$. Il Capitolo 6 mostra che $B \mapsto \int_B f \, dm$ è una misura. Coincide con $\mu_F$ sugli intervalli $(a, b]$, quindi le due sono uguali su ogni boreliano (@prop:salg-sigma-finite-uniqueness).
:::

La funzione di Cantor dà un esempio di tipo nuovo. Estendi la funzione di Cantor $c$ (@prop:bv-cantor-function) con $0$ a sinistra di $0$ e con $1$ a destra di $1$. È crescente e continua, quindi ha una misura di Lebesgue-Stieltjes $\mu_c$. La @fig:omeas-cantor-measure mostra $c$ e il modo in cui $\mu_c$ distribuisce la sua massa.

::: figure fig:omeas-cantor-measure {fig=n6-omeas-cantor-measure width=0.95}
A sinistra: la funzione di Cantor $c$. A destra: la massa di $\mu_c$ alla tappa $4$. Ciascuno dei $16$ intervalli di $C_4$, di lunghezza $\frac1{81}$, riceve la massa $\frac1{16}$, quindi le barre di densità media hanno altezza $\frac{81}{16}$. Le lacune hanno massa $0$. Alla tappa $n$ le barre hanno altezza $(3/2)^n$ e larghezza totale $(2/3)^n$.
:::

::: proposition prop:omeas-cantor-measure
La misura $\mu_c$ non ha atomi, dà all'insieme di Cantor $C$ la misura $1$ e dà al suo complementare la misura $0$. Quindi $\mu_c$ e la misura di Lebesgue vivono su insiemi disgiunti: $\mu_c(\mathbb{R} \setminus C) = 0$ e $m(C) = 0$.
:::

::: proof
La funzione $c$ è continua, quindi per l'@eq:omeas-atom nessun punto ha massa positiva. Il complementare di $C$ è un'unione numerabile di intervalli aperti su cui $c$ è costante: i terzi centrali rimossi, e le semirette $(-\infty, 0)$ e $(1, \infty)$. Per un intervallo aperto $(a, b)$ su cui $c$ è costante, $\mu_c((a, b)) = c(b-) - c(a) = 0$. Quindi $\mu_c(\mathbb{R} \setminus C) = 0$, e $\mu_c(C) = c(1) - c(0) = 1$. Inoltre $m(C) = 0$ per la @prop:omeas-cantor.
:::

Quindi $\mu_c$ non è una somma di masse puntuali e non è data da una densità, poiché un integrale sull'insieme di misura nulla $C$ vale $0$ (Capitolo 5). I Capitoli 9 e 10 scompongono ogni misura di Lebesgue-Stieltjes in tre parti di questo tipo: masse puntuali, una parte con densità e una parte simile a $\mu_c$.

## Calcolo di $\mu_F$ su un'unione di intervalli

Se gli intervalli $(a_i, b_i]$ si sovrappongono, la somma $\sum_i (F(b_i) - F(a_i))$ conta le sovrapposizioni due volte, quindi prima uniamo gli intervalli.

::: example ex:omeas-stieltjes-merge
Sia $F(x) = \frac{x}{2}$ su $[0, 1)$, $F = \frac34$ su $[1, 2)$, $F(x) = \frac34 + \frac{x - 2}{4}$ su $[2, 3)$, con $F = 0$ prima di $0$ e $F = 1$ da $3$ in poi. In $1$ ha un salto di $\frac14$. Prendi l'unione $(\frac12, \frac32] \cup (0, 1]$. La somma semplice è $(F(\frac32) - F(\frac12)) + (F(1) - F(0)) = \frac12 + \frac34 = \frac54$, che conta $(\frac12, 1]$, con il suo atomo in $1$, due volte. L'unione è $(0, \frac32]$, di misura $F(\frac32) - F(0) = \frac34$.
:::

::: algorithm alg:omeas-stieltjes (Misura di Lebesgue-Stieltjes di un'unione finita di intervalli)
1. dati $F$ e gli intervalli $(a_1, b_1], \dots, (a_p, b_p]$
2. elimina gli intervalli vuoti e ordina i restanti per $a_i$
3. poni $s = 0$ e $i = 1$
4. finché $i \le p$
5. | poni $(a, b) = (a_i, b_i)$ e $j = i + 1$
6. | finché $j \le p$ e $a_j \le b$: poni $b = \max(b, b_j)$ e $j = j + 1$
7. | poni $s = s + F(b) - F(a)$ e $i = j$
8. restituisci $s$
:::

Il pacchetto Go `outer` esegue questi passi con frazioni esatte. I suoi test verificano l'@ex:omeas-stieltjes-merge e $\mu_F((\frac12, 3]) = 3$ per $F = \lfloor x \rfloor$.

::: check chk:omeas-stieltjes
1. Per la $F$ della @fig:omeas-stieltjes, trova $\mu_F(\{1\})$, $\mu_F([1, 2))$ e $\mu_F((2, \infty))$.
2. Perché $F$ deve essere continua a destra e non continua a sinistra, dato che usiamo gli intervalli $(a, b]$?
3. Trova una $F$ crescente e continua a destra con $\mu_F = \delta_0 + \delta_1 + m|_{[0,1]}$, dove $m|_{[0,1]}(B) = m(B \cap [0, 1])$.
:::
