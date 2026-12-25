---
title: Soluzioni
source: content/F2-logic/10-peano-arithmetic/solutions.md
source_hash: "8c672023"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pa-two-kinds
1. Il successore è iniettivo su $\mathbb{N}$ e manda $\infty$ in sé stesso, quindi è iniettivo, e $0$ non è un valore. L'assioma di induzione non vale: $\mathbb{N}$ contiene $0$ ed è chiuso rispetto a $s$, ma non contiene $\infty$.
2. L'enunciato è $\bigl( (0 = 0 \vee \exists y \, (0 = S(y))) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x)$. È vero in $\mathfrak{N}$ perché la sua conclusione è vera: ogni $n$ è $0$ oppure $m + 1$.
3. Con parametri $\bar{b}$, l'enunciato $\mathrm{I}_\varphi$ inizia con $\forall \bar{y}$, ed è vero in $\mathfrak{N}$, quindi vale in $\mathfrak{M}$ per ogni scelta di $\bar{b}$. Se $\varphi(x, \bar{b})$ definisse l'insieme $A$, varrebbe in $0$ e passerebbe da $x$ a $S(x)$, quindi per $\mathrm{I}_\varphi$ varrebbe anche in $c$.
:::

::: answer chk:pa-axioms
1. $\bar{1} + \bar{1} = \bar{1} + S(0) = S(\bar{1} + 0)$ per Q5, e $S(\bar{1} + 0) = S(\bar{1}) = \bar{2}$ per Q4.
2. Q1 non vale, poiché $S(-1) = 0$. Q8 non dà l'ordine: $x + S(z) = y$ ha la soluzione $z = y - x - 1$ in $\mathbb{Z}$ per ogni $x$ e $y$, quindi Q8 renderebbe vera $x < y$ per ogni coppia.
3. $\mathrm{I}_\varphi$ è $\forall y \, \bigl( (y + 0 = 0 + y \wedge \forall x \, (y + x = x + y \to y + S(x) = S(x) + y)) \to \forall x \, (y + x = x + y) \bigr)$. Per un $y$ fissato in un modello, parla dell'insieme degli $x$ che commutano con $y$.
:::

::: answer chk:pa-proves
1. L'assioma $\mathrm{I}_\varphi$ per $\varphi(x)$ uguale a $0 + x = x$, senza parametri.
2. $x \neq 0 \wedge \forall d < S(x) \; \bigl( (\exists w < S(x) \; (d \cdot w = x) \wedge d \neq \bar{1}) \to \exists v < d \; (d = v + v) \bigr)$.
3. Non è limitata, perché il quantificatore $\forall x$ non è limitato. È vera in $\mathfrak{N}$. La teoria $\mathsf{PA}$ la dimostra per la @prop:pa-division, poiché il quoziente $q$ soddisfa $q \leq x$.
:::

::: answer chk:pa-nonstandard
1. $c \neq 0$, quindi $c = S(d)$ per Q3, e $d = c - \bar{1}$. Se $d$ fosse standard, lo sarebbe anche $c = S(d)$. Quindi non esiste un elemento non standard minimo.
2. Se $a = \bar{m}$ e $b = \bar{n}$, allora $a + b = \overline{m + n}$ per la @prop:pa-numerals.
3. No. $c \cdot c = c \cdot (c - \bar{1}) + c$ per Q7, e $c \cdot (c - \bar{1}) \geq c - \bar{1}$ è non standard. Quindi $c \cdot c$ si trova a una distanza non standard sopra $c$, come nella dimostrazione del @thm:pa-order-type.
:::

::: answer chk:pa-overspill
1. Sia $\varphi(x)$ la formula $x \cdot x < d$, con il parametro $d$. Per ogni $n$ standard, $\bar{n} \cdot \bar{n} = \overline{n^2}$ è standard e quindi sta sotto $d$. Per l'overspill, $\varphi[c]$ vale per un certo $c$ non standard.
2. Senza $y \neq 0$ il testimone $y = 0$ funziona per ogni $x$, poiché ogni $z$ divide $0$. Allora $d$ potrebbe essere $0$, che è standard.
3. Gli elementi pari sono definiti da $\exists y \, (x = y + y)$. L'insieme degli elementi pari standard non è definibile: se $\psi$ lo definisse, allora $\psi(x) \vee \exists y \, (x = S(y) \wedge \psi(y))$ definirebbe la parte standard, contro la @prop:pa-standard-not-definable.
:::

::: answer chk:pa-presburger
1. Sì: $\exists z \, (x = z + z + z + S(0))$.
2. No. Se i primi fossero periodici da $N$ con periodo $p$, prendiamo un primo $q \geq N$. Allora $q + p$, $q + 2p$, $\dots$ sarebbero tutti primi. Ma $q + qp = q(1 + p)$ non è primo.
3. Per ottenere $n^2 + p < (n + 1)^2$ serve $p < 2n + 1$, che vale quando $n \geq p$.
:::

::: answer chk:pa-independent
1. $35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1$. Quindi $\beta_2(35) = 3^{3^3 + 1} + 3 + 1 = 3^{28} + 4 = 22\,876\,792\,454\,965$.
2. $2 = 2^1$ diventa $3$, quindi $g_1 = 2$. In base $3$, $2$ è una cifra, quindi $g_2 = 1$ e $g_3 = 0$.
3. Per il @cor:henk-strong-completeness, l'enunciato non è conseguenza di $\mathsf{PA}$. Quindi qualche modello di $\mathsf{PA}$ soddisfa la sua negazione. In quel modello, la successione di Goodstein a partire da qualche elemento non raggiunge mai $0$.
:::

## Esercizi

::: solution exr:pa-numerals
1. $\bar{2} + \bar{2} = S(\bar{2} + \bar{1})$ per Q5, $\bar{2} + \bar{1} = S(\bar{2} + 0)$ per Q5, e $\bar{2} + 0 = \bar{2}$ per Q4. Quindi $\bar{2} + \bar{2} = S(S(\bar{2})) = \bar{4}$. Inoltre, $\bar{2} \cdot \bar{2} = \bar{2} \cdot \bar{1} + \bar{2}$ per Q7, $\bar{2} \cdot \bar{1} = \bar{2} \cdot 0 + \bar{2}$ per Q7, $\bar{2} \cdot 0 = 0$ per Q6, e $0 + \bar{2} = \bar{2}$ per Q5 e Q4 due volte. Quindi $\bar{2} \cdot \bar{2} = \bar{2} + \bar{2} = \bar{4}$.
2. Se $S(0) = S(\bar{2})$, allora $0 = \bar{2} = S(\bar{1})$ per Q2, contro Q1.
3. Con $z = \bar{1}$: $\bar{1} + S(\bar{1}) = S(\bar{1} + \bar{1}) = S(\bar{2}) = \bar{3}$ per Q5 e il calcolo del @chk:pa-axioms. Per Q8, $\bar{1} < \bar{3}$.
:::

::: solution exr:pa-bounded
1. La prima e la seconda sono limitate: la seconda è $\forall y < x \; (y + y < x + x)$. La terza non lo è, poiché il limite $y$ è la variabile legata. La quarta non lo è.
2. $\exists z < S(y) \; (x \cdot z = y)$; $\exists y < S(x) \; (y \cdot y = x)$. Per il massimo comun divisore: $z$ divide $x$ e $y$, e ogni $w < S(x + y)$ che divide $x$ e $y$ divide $z$, dove «divide» è la prima formula.
3. L'enunciato è limitato e vero in $\mathfrak{N}$, con $y = 3$. Per la @prop:pa-delta-zero-absolute $\mathsf{Q}$ lo dimostra.
:::

::: solution exr:pa-periodic
1. Periodica da $0$ con periodo $3$; definibile con $\exists y \, (x = y + y + y)$.
2. Periodica da $0$ con periodo $10$; definibile.
3. Non periodica, per la risposta alla domanda 2 del @chk:pa-presburger; non definibile.
4. Periodica da $10$ con periodo $1$; definibile.
5. Non periodica: l'intervallo tra $2^k$ e $2^{k + 1}$ cresce. Non definibile, per la @prop:dfn-presburger-periodic.
:::

::: solution exr:pa-successor
1. Per $x = 0$, $S(0) \neq 0$ per Q1. Se $S(S(x)) = S(x)$, allora $S(x) = x$ per Q2. Quindi il passo vale, e l'induzione dà l'enunciato.
2. Se $x + y = x$ e $y = S(z)$, allora $x + S(z) = x$, quindi $x < x$ per Q8, contro il punto 1 della @prop:pa-order. Quindi $y = 0$ per Q3. Se $x + y = 0$ e $y = S(z)$, allora $S(x + z) = 0$, contro Q1. Quindi $y = 0$, e $x = x + 0 = 0$.
3. Nel modello della @prop:pa-q-not-commutative, $a + \bar{1} = a$ e $\bar{1} \neq 0$.
:::

::: solution exr:pa-q-model
1. Per $x = a$, $y = 3$: $a \cdot 4 = a$, e $a \cdot 3 + a = a + a = a$. Per $x = 2$, $y = b$: $2 \cdot S(b) = 2 \cdot b = b$, e $2 \cdot b + 2 = b + 2 = b$.
2. $0 + a = a$ e $0 + b = b$, quindi sì. La moltiplicazione non è commutativa: $a \cdot b = a$ e $b \cdot a = b$.
3. Prendi $\varphi(x, y)$ uguale a $y + x = x + y$. Con $y = a$, la formula vale in $0$, poiché $a + 0 = a = 0 + a$. Se $a + n = n + a$ per $n \in \mathbb{N}$, allora entrambi i membri sono $a$ anche in $n + 1$; e per $x$ nuovo il passo vale poiché $S(x) = x$. Ma non vale per $x = b$. Quindi $\mathrm{I}_\varphi$ è falso.
:::

::: solution exr:pa-sigma-one
1. Il testimone è $x = 4$: $16 = 8 + 8$. La formula $\bar{4} \cdot \bar{4} = \bar{2} \cdot \bar{4} + \bar{8}$ è limitata e vera, quindi $\mathsf{Q}$ la dimostra, e quindi dimostra $\sigma$.
2. Nel modello della @prop:pa-q-not-commutative, $S(a) = a$. Quindi quel modello di $\mathsf{Q}$ soddisfa l'enunciato, e $\mathsf{Q}$ non ne dimostra la negazione. Quindi $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero ma non confuta ogni enunciato falso.
3. Sì, per l'@exr:pa-successor.
:::

::: solution exr:pa-no-sup
1. Ogni $c$ non standard è un maggiorante della parte standard (@prop:pa-standard-initial), e lo è anche $c - \bar{1}$, che è non standard per il @chk:pa-nonstandard. Quindi nessun maggiorante è minimo. Un elemento standard non è un maggiorante, poiché il suo successore è standard.
2. Se $c$ fosse minimo, $c - \bar{1}$ sarebbe più piccolo e non standard.
3. Il principio del minimo si applica solo agli insiemi definiti da una formula. L'insieme degli elementi non standard non è definibile (@prop:pa-standard-not-definable).
:::

::: solution exr:pa-descending
1. Sia $c_{k + 1}$ il $d$ della dimostrazione del @thm:pa-order-type per $c = c_k$: $c_k = d + d$ oppure $c_k = d + d + \bar{1}$. La dimostrazione mostra che $c_{k + 1}$ è non standard e sta in un blocco più basso.
2. Sia $c_{k + 1}' = c_k' + c_k'$, partendo da $c_0' = c$.
3. In $\mathbb{N}$ l'insieme dei termini della successione ha un elemento minimo, e la successione finisce lì. In $\mathfrak{M}$ l'insieme $\{c_0, c_1, \dots\}$ non è definibile, quindi il principio del minimo non si applica.
:::

::: solution exr:pa-goodstein-hand
1. $35 = 2^{2^2 + 1} + 2 + 1$ e $100 = 2^6 + 2^5 + 2^2 = 2^{2^2 + 2} + 2^{2^2 + 1} + 2^2$.
2. $5 = 2^2 + 1$ dà $3^3 + 1 - 1 = 27$. In base $3$, $27 = 3^3$ dà $4^4 - 1 = 255$. In base $4$, $255 = 3 \cdot 4^3 + 3 \cdot 4^2 + 3 \cdot 4 + 3$ dà $3 \cdot 125 + 3 \cdot 25 + 3 \cdot 5 + 3 - 1 = 467$. Quindi la successione inizia con $5, 27, 255, 467$.
3. Per $m \geq 4$ il termine principale di $m$ è $2^e$ con $e \geq 2$, e diventa $3^{\beta_2(e)} \geq 3^e \geq 2^e + 2$. Gli altri termini non diminuiscono. Quindi $\beta_2(m) \geq m + 2$ e $g_1 \geq m + 1$.
:::

::: solution exr:pa-compute
1. Le successioni sono $1, 0$; $2, 2, 1, 0$; e $3, 3, 3, 2, 1, 0$. Da $4$ i primi termini sono $4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348, \dots$; per esempio $41 = 2 \cdot 4^2 + 2 \cdot 4 + 1$ in base $4$.
2. Il primo termine sopra $10^4$ è $g_{88} = 10\,085$, scritto in base $90$. Il primo termine sopra $10^5$ è $g_{305} = 100\,465$, in base $307$.
3. L'elenco è $0$, $1$ e i primi minori di $100$. Per $x = 0$ non esiste $y < 0$, e per $x = 1$ l'unico prodotto è $0 \cdot 0 = 0$. Quindi la formula è vera per entrambi, e «primo» richiede in più la condizione $\bar{1} < x$.
:::

::: solution exr:pa-arith-laws
1. Induzione su $z$: per $z = 0$ usa Q4. Se $x + S(z) = y + S(z)$, allora $S(x + z) = S(y + z)$ per Q5, e $x + z = y + z$ per Q2.
2. Prima la legge distributiva $x \cdot (y + z) = x \cdot y + x \cdot z$, per induzione su $z$, con Q6, Q7 e l'associatività di $+$. Poi $0 \cdot x = 0$ per induzione su $x$. Poi $S(x) \cdot y = x \cdot y + y$ per induzione su $y$: il passo è $S(x) \cdot S(y) = S(x) \cdot y + S(x) = x \cdot y + y + S(x) = x \cdot y + x + S(y) = x \cdot S(y) + S(y)$, per le leggi di $+$. La commutatività segue per induzione su $y$ da queste due, come nella @prop:pa-add-commutative. L'associatività segue per induzione su $z$ con la legge distributiva.
3. Se $x + S(u) = y$, allora $(x + z) + S(u) = y + z$ per le leggi di $+$. Per il prodotto, $y \cdot z = (x + S(u)) \cdot z = x \cdot z + S(u) \cdot z$, e $S(u) \cdot z = u \cdot z + z$ con $z = S(v)$, quindi $S(u) \cdot z = S(u \cdot z + v)$ e $x \cdot z < y \cdot z$.
:::

::: solution exr:pa-underspill
1. Se $\varphi$ non valesse per elementi standard grandi quanto si vuole, sia $\chi(x)$ la formula $\exists y \, (x \leq y \wedge \neg \varphi(y, \bar{b}))$. Allora $\chi$ vale per ogni elemento standard. Per l'overspill $\chi$ vale per un certo $c$ non standard, quindi $\neg \varphi$ vale per un certo $y \geq c$, che è non standard. Ciò contraddice l'ipotesi.
2. Sia $\chi(x)$ la formula del suggerimento. Vale per ogni $\bar{n}$ standard, con un certo $y \geq \bar{n}$ standard. Per l'overspill vale per un certo $c$ non standard, e allora $\varphi$ vale per un certo $y \geq c$, che è non standard.
:::

::: solution exr:pa-nonstandard-prime
1. Per ogni $n$ esiste un primo $q > n$ in $\mathbb{N}$, quindi l'enunciato $\Sigma_1$ è vero in $\mathfrak{N}$(la parte dopo $\exists p$ è limitata). Per la @prop:pa-delta-zero-absolute vale in $\mathfrak{M}$.
2. Sia $\varphi(x)$ la formula $\exists p \, (x < p \wedge \pi(p))$. Vale per ogni elemento standard per il punto 1. Per l'overspill vale per un certo $c$ non standard, che dà un primo $p > c$ di $\mathfrak{M}$, e $p$ è non standard.
3. Se $d$ divide $p$ con $d \neq \bar{1}, p$, allora $p = d \cdot w$ con $d, w < p$, cosa che $\pi(p)$ esclude. Un $\bar{n}$ standard con $n \geq 2$ non è $p$ e non è $\bar{1}$, quindi non divide $p$.
:::

::: solution exr:pa-divisible-induction
1. Per $x = 0$ prendi $y = \bar{1}$. Se $y$ vale per $x$, allora $y \cdot S(x)$ vale per $S(x)$: ogni $z \leq x$ divide $y$, e $S(x)$ divide $y \cdot S(x)$.
2. Prendi $x$ non standard e un testimone $y$. Ogni $\bar{n}$ standard con $n \geq 1$ è al massimo $x$, quindi divide $y$. Come nella dimostrazione della @prop:pa-divisible-element, $y$ è non standard.
3. Se $\bar{n}$ con $n \geq 2$ dividesse $k d + \bar{1}$, allora, poiché divide $k d$, dividerebbe anche $\bar{1}$.
:::

::: solution exr:pa-order-only
1. Per l'@exr:dfn-ehrenfeucht, $\mathbb{N} + \mathbb{Z} \equiv (\mathbb{N}, <)$, quindi è un modello di $\operatorname{Th}(\mathbb{N}, <)$. I suoi elementi non standard sono quelli della copia di $\mathbb{Z}$, che formano un unico blocco.
2. I passi «nessun blocco minimo», «nessun blocco massimo» e «densità» usano $d$ con $c = d + d$ o $d + d + 1$, l'elemento $c + c$, e $a + f$. Tutti usano l'addizione. In $\mathbb{N} + \mathbb{Z}$ l'unico blocco è minimo e massimo, quindi i primi due non valgono.
3. Sì. Il Duplicatore vince il gioco di $n$ turni su $\mathbb{N} + \mathbb{Z}$ e $\mathbb{N} + \mathbb{Z} + \mathbb{Z}$ con la strategia per $\mathbb{N}$ e $\mathbb{N} + \mathbb{Z}$. Due punti in blocchi diversi sono a distanza maggiore di $2^n$, e quindi si comportano come due punti lontani in un unico blocco.
:::

::: solution exr:pa-paris-harrington
Supponiamo che per certi $n$, $k$ e $m$ ogni $N$ abbia una colorazione cattiva $C_N$: nessun insieme $H \subseteq \{1, \dots, N\}$ con $|H| \geq m$ e $|H| \geq \min H$ ha i suoi sottoinsiemi di $n$ elementi di un solo colore. Le colorazioni dei sottoinsiemi di $\{1, \dots, N\}$ formano, per restrizione, un albero in cui ogni nodo ha un numero finito di figli, e il lemma di König dà una colorazione $C$ dei sottoinsiemi di $n$ elementi di $\mathbb{N}$ la cui restrizione a ogni $\{1, \dots, N\}$ è cattiva. Per il teorema di Ramsey infinito, $C$ ha un insieme infinito $H$ di un solo colore. Prendiamo i primi $\max(m, \min H)$ elementi di $H$, e sia $N$ il loro massimo. Questo insieme è buono per la restrizione di $C$ a $\{1, \dots, N\}$, una contraddizione. La parte difficile è l'indipendenza, che [@paris1977] dimostra con modelli non standard di $\mathsf{PA}$.
:::

::: solution exr:pa-kirby-paris
Si parte da $4$: in base $2$, $4 = 2^2$ dà l'ordinale $\omega^{\omega}$. Poi $26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$ dà $\omega^2 \cdot 2 + \omega \cdot 2 + 2$, $41$ dà $\omega^2 \cdot 2 + \omega \cdot 2 + 1$, $60 = 2 \cdot 5^2 + 2 \cdot 5$ dà $\omega^2 \cdot 2 + \omega \cdot 2$, e $83 = 2 \cdot 6^2 + 6 + 5$ dà $\omega^2 \cdot 2 + \omega + 5$. Gli ordinali decrescono. [@kirby1982] dimostra l'indipendenza con modelli non standard di $\mathsf{PA}$. Il motivo di fondo: la funzione che manda $m$ nel numero di passi da $m$ cresce più velocemente di ogni funzione che $\mathsf{PA}$ dimostra essere totale.
:::

::: solution exr:pa-tennenbaum
Sia $p_n$ l'$n$-esimo primo. Per ogni $N$, l'enunciato che qualche $c$ soddisfa $p_n \mid c$ per $n \in A$, $n < N$ e $p_n \nmid c$ per $n \in B$, $n < N$ è vero in $\mathfrak{N}$ ed è $\Sigma_1$. Scrivendolo con una formula che elenca $A$ e $B$ entro un limite, l'overspill dà un $c$ che funziona per ogni $n$ standard. Sia $C$ l'insieme degli $n$ con $p_n \mid c$. Allora $A \subseteq C$ e $C \cap B = \emptyset$. Se $+^{\mathfrak{M}}$ fosse calcolabile, allora $c = q \cdot p_n + r$ con $r < p_n$ si potrebbe trovare provando i vari $q$ e $r$, calcolando $q \cdot p_n$ come somma di $p_n$ copie di $q$. Quindi $C$ sarebbe decidibile, contro la scelta di $A$ e $B$. [@kaye1991] dà i dettagli, inclusa la formula che elenca $A$ e $B$.
:::
