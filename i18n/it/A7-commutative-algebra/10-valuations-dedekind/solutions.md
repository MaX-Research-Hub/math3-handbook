---
title: Soluzioni
source: content/A7-commutative-algebra/10-valuations-dedekind/solutions.md
source_hash: "eb966c74"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dede-opening (Risposta)
1. Il numero $\sqrt{-5}$ non appartiene a nessuno dei tre ideali $P$, $Q$, $Q'$, quindi la sua colonna è $(0, 0, 0)$. Per $1 + 2\sqrt{-5}$, le congruenze mostrano che appartiene a $Q'$ ma non a $P$ né a $Q$. Inoltre $(1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) = 21 = 3 \cdot 7$. L'esponente di $21$ in $Q'$ è $1$, poiché $7$ è un elemento invertibile di $A_{Q'}$. Quindi la colonna è $(0, 0, 1)$.
2. $PQQ' = 3P$. Non è principale: se $3P = (\alpha)$, allora $P = (\alpha/3)$ sarebbe principale.
3. In $A_Q$ i numeri $2$ e $1 - \sqrt{-5}$ sono invertibili, poiché nessuno dei due appartiene a $Q$. Quindi $3 = (1 + \sqrt{-5})(1 - \sqrt{-5})/2$ è un multiplo di $1 + \sqrt{-5}$, e il secondo generatore di $Q$ basta.
:::

::: answer chk:dede-valuation
1. $v(y/x) = (-1, 1) < 0$, quindi $y/x \notin V$. $v(x/y) = (1, -1) > 0$, quindi $x/y$ appartiene a $V$ ma non è invertibile. $v(x + y) = (0, 1)$, quindi $(x + y)/y$ ha valore $0$ ed è invertibile.
2. $v_2(12/5) = 2$ e $v_2(3/4) = -2$. I valori sono diversi, quindi la somma ha valore $-2$. Infatti la somma è $63/20$.
3. No. Non contiene né $2/3$ né $3/2$.
:::

::: answer chk:dede-dvr
1. Tutti tranne $18$. I valori sono $1$, $1$, $2$, $1$ e $1$.
2. $x^2 + x^5 = x^2(1 + x^3)$ ha valore $2$ e $x^3$ ha valore $3$, quindi $n = 2$.
3. L'ideale $(\pi)^n$ contiene $\pi^n$, che non è $0$ in un dominio d'integrità.
:::

::: answer chk:dede-dedekind
1. $\mathbb{Q}$ è un campo e $\mathbb{Z}[1/6]$ è un dominio a ideali principali, quindi sono tutti e due di Dedekind. $\mathbb{Z}[\sqrt 6]$ è di Dedekind, poiché $6 \equiv 2 \pmod 4$. $\mathbb{Z}[\sqrt 5]$ non è integralmente chiuso, poiché $5 \equiv 1 \pmod 4$. $\mathbb{Z}[x]$ ha la catena $0 \subset (2) \subset (2, x)$ di primi, quindi la sua dimensione è almeno $2$.
2. $10 = 2 \cdot 5$ e $5 = -(\sqrt{-5})^2$. In $P$ il numero $5$ è invertibile e $v_P(2) = 2$, quindi $v_P(10) = 2$. In $(\sqrt{-5})$ il numero $2$ è invertibile e $5$ ha valore $2$, quindi il valore è di nuovo $2$.
3. È un dominio, è noetheriano per la @prop:lclz-noetherian ed è integralmente chiuso per la @prop:intx-normal-local. I suoi primi corrispondono ai primi di $A$ con le stesse inclusioni, quindi la sua dimensione è al più $1$. Può essere un campo.
:::

::: answer chk:dede-fractional
1. Da $QQ' = (3)$ si ottiene $Q^{-1} = \tfrac13 Q'$.
2. $\tfrac{12}{5}\mathbb{Z} = (2)^2(3)(5)^{-1}$.
3. Se $\beta x$ e $\beta y$ sono polinomi, scriviamo $\beta = f/g$ ridotta ai minimi termini. Allora $g$ divide $x$ e $y$, quindi $g$ è una costante. Dunque $I^{-1} = k[x, y]$ e $II^{-1} = I \ne k[x, y]$. Quindi $I$ non è invertibile.
:::

::: answer chk:dede-class-group
1. $PQ = (1 + \sqrt{-5})$ è principale. $PQQ' = 3P$ non lo è. Nel gruppo delle classi, tre fattori della classe di $P$ danno la classe di $P$.
2. La classe di $Q$ ha ordine $2$, quindi $Q^2$ è principale. La sua norma è $9$. Il numero $2 - \sqrt{-5}$ ha norma $9$ e appartiene a $Q$, poiché $2 \equiv -1 \pmod 3$. Non appartiene a $Q'$, poiché $2 \not\equiv 1 \pmod 3$. Quindi $(2 - \sqrt{-5})$ è un prodotto di primi la cui norma divide $9$, non è divisibile per $Q'$, e quindi è uguale a $Q^2$.
3. Il reticolo $\mathbb{Z}[i]$ ha area $1$, quindi $N(J) \le 2/\sqrt 3 < 2$. Dunque $J = \mathbb{Z}[i]$ in ogni classe, e il gruppo delle classi è banale.
:::

::: answer chk:dede-modules
1. No. È isomorfo a $R^2 \oplus PQQ'$, e $PQQ' = 3P$ non è principale.
2. Due, cioè $R^5$ e $R^4 \oplus P$, uno per ciascuna classe.
3. Per il punto 3 del teorema con $n = m = 2$, si ha $J' = \lambda J$ per un certo $\lambda \in K$ non nullo. La moltiplicazione per $\lambda$ è un isomorfismo $J \to J'$.
:::

## Esercizi

::: solution exr:dede-p-squared
$P^2$ è generato da $4$, $2(1 + \sqrt{-5})$ e $(1 + \sqrt{-5})^2 = 2(-2 + \sqrt{-5})$. Tutti e tre appartengono a $(2)$. La differenza tra il secondo e il terzo è $6$, e $6 - 4 = 2$, quindi $2 \in P^2$. Dunque $P^2 = (2)$. Moltiplicando per $\tfrac12$ si ottiene $P \cdot \tfrac12 P = A$, quindi $P^{-1} = \tfrac12 P$. Questo è generato da $1$ e $\tfrac12(1 + \sqrt{-5})$.
:::

::: solution exr:dede-z-p
Sia $\alpha = p^na/b$ e $\beta = p^mc/d$ con $p$ che non divide nessuno tra $a, b, c, d$. Per la fattorizzazione unica $n$ dipende solo da $\alpha$. Abbiamo $\alpha\beta = p^{n + m}ac/(bd)$ e $p \nmid ac$, $p \nmid bd$, quindi $v_p(\alpha\beta) = n + m$. Se $n \le m$ e $\alpha + \beta \ne 0$, allora $\alpha + \beta = p^n(ad + p^{m - n}bc)/(bd)$. Il numeratore tra parentesi è un intero, quindi il valore è almeno $n$. Il gruppo dei valori è $\mathbb{Z}$, poiché $v_p(p) = 1$.

Una frazione ridotta ha $v_p \ge 0$ esattamente quando $p$ non divide il suo denominatore. Quindi l'anello di $v_p$ è $\mathbb{Z}_{(p)}$ e $p$ è un uniformizzante perché $v_p(p) = 1$. Per il @lem:dede-powers gli ideali sono $0$ e $(p^n)$ per $n \ge 0$.
:::

::: solution exr:dede-power-series
Sia $f = \sum a_nx^n$ con $a_0 \ne 0$. Cerchiamo $g = \sum b_nx^n$ tale che $fg = 1$. Questo significa $a_0b_0 = 1$ e $a_0b_n = -(a_1b_{n-1} + \dots + a_nb_0)$ per $n \ge 1$. Poiché $a_0$ è invertibile in $k$, queste equazioni determinano $b_0, b_1, \dots$ una dopo l'altra.

Una serie non nulla è della forma $x^nu$, dove $n$ è l'esponente più piccolo con coefficiente non nullo e $u(0) \ne 0$. Un quoziente di due serie di questo tipo è $x^{n - m}u/w$, e $u/w$ è invertibile. Poniamo $v(x^nu) = n$ per $n \in \mathbb{Z}$. Allora $v$ è additiva. Se $n \le m$, allora $x^nu + x^mw = x^n(u + x^{m - n}w)$ ha valore almeno $n$, quando non è $0$. Quindi $v$ è una valutazione discreta. Il suo anello è composto da $0$ e dagli $x^nu$ con $n \ge 0$, cioè $k[[x]]$.
:::

::: solution exr:dede-which
- $\mathbb{Q}$ è un anello di valutazione di sé stesso ed è un dominio di Dedekind. Non è un DVR, poiché un DVR non è un campo.
- $\mathbb{Z}_{(5)}$ possiede tutte e tre le proprietà.
- $\mathbb{Z}[1/5]$ è un dominio a ideali principali, quindi è di Dedekind. Non contiene né $2/3$ né $3/2$, quindi non è un anello di valutazione e non è un DVR.
- $\mathbb{Z}[\sqrt{-3}]$ non è integralmente chiuso, poiché $-3 \equiv 1 \pmod 4$. Quindi non possiede nessuna delle proprietà.
- $k[x, y]$ non contiene né $x/y$ né $y/x$, quindi non è un anello di valutazione e non è un DVR. Ha dimensione almeno $2$, quindi non è di Dedekind.
- L'anello dell'@ex:dede-lex è un anello di valutazione. Non è noetheriano, quindi non è né un DVR né di Dedekind.
:::

::: solution exr:dede-intersection
Poiché $0$ è intero, $\alpha \ne 0$.

1. Supponiamo che $\alpha^{-1}$ sia un elemento invertibile di $A[\alpha^{-1}]$. Allora $\alpha \in A[\alpha^{-1}]$, quindi $\alpha = c_0 + c_1\alpha^{-1} + \dots + c_n\alpha^{-n}$ con $c_i \in A$. Moltiplicando per $\alpha^n$ si ottiene $\alpha^{n + 1} - c_0\alpha^n - \dots - c_n = 0$, quindi $\alpha$ è intero su $A$, una contraddizione.
2. Per il punto 1 esiste un ideale massimale $\mathfrak{n}$ di $B = A[\alpha^{-1}]$ che contiene $\alpha^{-1}$. Applichiamo il @thm:dede-existence all'anello locale $B_{\mathfrak{n}} \subseteq K$. L'anello di valutazione $V$ contiene $A$ e il suo ideale massimale contiene $\alpha^{-1}$. Se $\alpha$ appartenesse a $V$, allora $\alpha^{-1}$ sarebbe un elemento invertibile di $V$, il che è falso.
:::

::: solution exr:dede-lex
1. Il gruppo dei valori contiene $v(x) = (1, 0)$ e $v(y) = (0, 1)$, che generano $\mathbb{Z}^2$. Sia $h = f/g$ di valore $0$. Allora i termini minimi di $f$ e $g$ hanno gli stessi esponenti, con coefficienti $c$ e $c'$. In $c'f - cg$ questi termini si cancellano, quindi $h - c/c' = (c'f - cg)/(c'g)$ è $0$ oppure ha valore positivo. Gli elementi di $V$ di valore positivo appartengono a $(y)$. Quindi ogni elemento di $V$ è congruo a un elemento di $k$ modulo $(y)$, e $k \cap (y) = 0$.
2. Sia $f$ un polinomio non nullo con $v(f) = (i, j)$. Allora $f = x^if_1$, dove $f_1$ è un polinomio e $f_1(0, y) = \sum_l c_{il}y^l$ ha ordine $j$ in $y = 0$. In particolare $f_1$ è un elemento invertibile di $W$. Quindi ogni $h \ne 0$ in $k(x, y)$ con $v(h) = (i, j)$ è della forma $x^iu$ con $u \in W^\times$ e $u(0, y)$ di ordine $j$. Se $i < 0$, allora $h \notin W$ e $h \notin V$. Se $i > 0$, allora $h \in V$, e $h \in W$ con $h(0, y) = 0$. Se $i = 0$, allora $h \in W$ e $h(0, y)$ ha ordine $j$. Appartiene a $k[y]_{(y)}$ esattamente quando $j \ge 0$, che è la condizione perché $h \in V$.
3. Per il punto 2, $xW$ è il nucleo dell'omomorfismo di anelli $V \to k[y]_{(y)}$, $h \mapsto h(0, y)$. Quindi è un primo di $V$, il $\mathfrak{p}$ dell'esempio. Un elemento di $V$ fuori da $\mathfrak{p}$ ha valore $(0, j)$, quindi è un elemento invertibile di $W$. Perciò $V_{\mathfrak{p}} \subseteq W$. Viceversa sia $h \in W$ non nullo, di valore $(i, j)$ con $i \ge 0$. Per $n$ sufficientemente grande il valore $(i, j + n)$ di $y^nh$ è almeno $0$. Quindi $y^nh \in V$, e $y \notin \mathfrak{p}$ dà $h \in V_{\mathfrak{p}}$.
:::

::: solution exr:dede-three-splits
1. L'ideale $QQ'$ è generato da $9$, $3(1 - \sqrt{-5})$, $3(1 + \sqrt{-5})$ e $6$, quindi $QQ' \subseteq (3)$. Entrambi hanno norma $9$ per il @lem:dede-norm, dunque sono uguali. Inoltre $1 + \sqrt{-5}$ appartiene a $P \cap Q$, che è $PQ$ poiché $P$ e $Q$ sono coprimi. Quindi $(1 + \sqrt{-5}) \subseteq PQ$, ed entrambi hanno norma $6$. Per $PQ'$ si usa $1 - \sqrt{-5} \in P \cap Q'$ nello stesso modo.
2. Poiché $3^2 \equiv -5 \pmod 7$, la @prop:dede-quadratic-primes dà $(7) = SS'$ con $S = (7, \sqrt{-5} - 3)$ e $S' = (7, \sqrt{-5} + 3)$. Quindi $(21) = QQ'SS'$, con quattro primi distinti di norme $3, 3, 7, 7$. Nessuno è principale, poiché $a^2 + 5b^2$ non vale mai $3$ né $7$. Per la @prop:dede-class-z-sqrt-5 il prodotto di due qualsiasi tra loro è principale. Quindi l'ideale generato da un fattore irriducibile di $21$ è il prodotto di esattamente due dei quattro primi. Ci sono tre modi di accoppiarli:
$$ QQ' \cdot SS', \qquad QS \cdot Q'S', \qquad QS' \cdot Q'S . $$
Il primo è $3 \cdot 7$. Il numero $4 + \sqrt{-5}$ appartiene a $Q$, poiché $4 \equiv 1 \pmod 3$. Appartiene a $S$, poiché $4 + 3 = 7$. Ha norma $21$, quindi $QS = (4 + \sqrt{-5})$. Il numero $1 + 2\sqrt{-5}$ appartiene a $Q'$ e a $S$, poiché $1 + 2 \cdot 3 = 7$, e ha norma $21$. Quindi $Q'S = (1 + 2\sqrt{-5})$. A meno di ordine ed elementi invertibili, le scomposizioni sono
$$ 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
:::

::: solution exr:dede-two-generators
1. Un ideale primo che contiene $\mathfrak{p}^n$ contiene $\mathfrak{p}$, quindi coincide con $\mathfrak{p}$. Perciò $A/\mathfrak{p}^n$ è un anello locale, e gli elementi fuori da $\mathfrak{p}/\mathfrak{p}^n$ sono invertibili. La localizzazione in $\mathfrak{p}$ non lo cambia, quindi $A/\mathfrak{p}^n \cong A_{\mathfrak{p}}/\mathfrak{p}^nA_{\mathfrak{p}}$. Questo è un quoziente di un DVR, dove ogni ideale è principale.
2. Se $I = A$, il quoziente è $0$. Altrimenti $I = \mathfrak{p}_1^{n_1} \cdots \mathfrak{p}_r^{n_r}$ con primi distinti, e $A/I \cong \prod_i A/\mathfrak{p}_i^{n_i}$ per il teorema cinese dei resti. Un ideale di un prodotto finito di anelli è un prodotto di ideali. Per il punto 1 questi hanno generatori $c_i$, e $(c_1, \dots, c_r)$ genera il prodotto.
3. Sia $\alpha \in I$ non nullo. Per il punto 2 applicato ad $\alpha A$, l'ideale $I/\alpha A$ di $A/\alpha A$ è generato dalla classe di un $\beta \in I$. Quindi $I = \alpha A + \beta A$.
:::

::: solution exr:dede-semilocal
Siano $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ tutti i primi non nulli e $I$ un ideale non nullo. Per il punto 2 della @prop:dede-crt esiste un $\alpha \in I$ non nullo con $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$ per ogni $i$. Per il @thm:dede-factorization $\alpha A$ e $I$ sono uguali, poiché hanno gli stessi esponenti. La dimostrazione vale anche per i campi: in tal caso $r = 0$, $I = A$ e $\alpha$ è un qualsiasi elemento non nullo.
:::

::: solution exr:dede-hyperelliptic
1. Sia $g$ un fattore irriducibile di $f$. Poiché $g^2 \nmid f$, $f$ non è un quadrato in $k(x)$. Dunque $y^2 - f$ è irriducibile su $k(x)$ e $L = k(x)(\sqrt f)$ ha grado $2$. È separabile, poiché la caratteristica non è $2$. L'anello $B$ è libero su $k[x]$ con base $1, y$, quindi la sostituzione $y \mapsto \sqrt f$ identifica $B$ con $k[x] + k[x]\sqrt f \subset L$. L'elemento $\sqrt f$ è intero su $k[x]$, e così lo è tutto $B$.

Viceversa sia $\alpha = a + b\sqrt f$ intero, con $a, b \in k(x)$. Se $b = 0$, allora $a \in k[x]$, poiché $k[x]$ è integralmente chiuso. Se $b \ne 0$, il polinomio minimo di $\alpha$ è $T^2 - 2aT + (a^2 - fb^2)$, e i suoi coefficienti appartengono a $k[x]$ per il @lem:intx-minpoly. Quindi $a \in k[x]$, poiché $2$ è invertibile, e $fb^2 \in k[x]$. Se un $g$ irriducibile dividesse il denominatore ridotto di $b$, allora $g^2$ dividerebbe $f$. Questo è escluso, quindi $b \in k[x]$. Dunque $B$ è la chiusura integrale, ed è un dominio di Dedekind per la @prop:dede-closure.
2. Il polinomio $x + 1$ non è un quadrato in $k(x)$. Quindi $y^2 - x^2(x + 1)$ è irriducibile su $k(x)$, e come sopra l'anello si immerge nel campo $k(x)(\sqrt{x + 1})$ tramite $y \mapsto x\sqrt{x + 1}$. Dunque è un dominio d'integrità. L'elemento $t = y/x$ soddisfa $t^2 = x + 1$, quindi è intero sull'anello. Non appartiene però all'anello, i cui elementi sono $a + by$ con $a, b \in k[x]$, perché $1/x \notin k[x]$. Quindi l'anello non è integralmente chiuso.
:::

::: solution exr:dede-dvr
1. *1 implica 6* per definizione. *6 implica 3*: $\mathfrak{m}$ è finitamente generato, quindi è principale per la @prop:dede-valuation-local. *3 implica 5*: se $\mathfrak{m} = (\pi)$, la classe di $\pi$ genera $\mathfrak{m}/\mathfrak{m}^2$, quindi la dimensione è al più $1$. Non è $0$, poiché $\mathfrak{m} = \mathfrak{m}^2$ darebbe $\mathfrak{m} = 0$ per il lemma di Nakayama. *5 implica 3*: la classe di un certo $\pi$ genera $\mathfrak{m}/\mathfrak{m}^2$. Allora $(\pi) + \mathfrak{m}^2 = \mathfrak{m}$, quindi $(\pi) = \mathfrak{m}$ per il lemma di Nakayama (@thm:jrad-nakayama). Con il @thm:dede-dvr tutte e sei le condizioni sono equivalenti.
2. Prendiamo $a$ e $b$ come nella dimostrazione del teorema, con $b \notin (a)$ e $b\mathfrak{m} \subseteq (a)$. Allora $b/a \in \mathfrak{m}^{-1}$ e $b/a \notin A$, quindi $\mathfrak{m}^{-1} \ne A$. Supponiamo che $A$ sia integralmente chiuso. Poiché $1 \in \mathfrak{m}^{-1}$, si ha $\mathfrak{m} \subseteq \mathfrak{m}\mathfrak{m}^{-1} \subseteq A$, quindi $\mathfrak{m}\mathfrak{m}^{-1}$ è $\mathfrak{m}$ oppure $A$. Nel primo caso ogni $\beta \in \mathfrak{m}^{-1}$ manda il modulo fedele finitamente generato $\mathfrak{m}$ in sé. Allora $\beta$ è intero su $A$, quindi $\beta \in A$. Questo dà $\mathfrak{m}^{-1} = A$, che è falso. Dunque $\mathfrak{m}\mathfrak{m}^{-1} = A$.

Sia $I$ un ideale invertibile di un dominio locale. Allora $\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$ con $\alpha_i \in I$ e $\beta_i \in I^{-1}$. Gli elementi non invertibili formano un ideale, quindi almeno un $u = \alpha_i\beta_i$ è invertibile. Per $\alpha \in I$ si ottiene $\alpha = u^{-1}(\alpha\beta_i)\alpha_i \in (\alpha_i)$. Dunque $I = (\alpha_i)$.
:::

::: solution exr:dede-factorization
Se $A$ è un campo, allora $I = A$ e il prodotto vuoto è l'unico prodotto. Supponiamo che $A$ non sia un campo.

1. Se $I = A$, nessun primo contiene $I$. Altrimenti $I$ ha una decomposizione primaria minimale (@prop:pdec-minimal-exists), quindi i primi minimali sopra $I$ sono in numero finito (@prop:pdec-isolated-minimal). Un primo che contiene $I$ contiene uno di questi per la @prop:prsp-minimal-exist. I primi che contengono $I$ sono non nulli, quindi sono massimali, e ciascuno coincide con uno minimale.
2. Gli esponenti esistono perché $A_{\mathfrak{p}}$ è un DVR. Se $I \not\subseteq \mathfrak{p}$, allora $IA_{\mathfrak{p}} = A_{\mathfrak{p}}$ e $n_{\mathfrak{p}} = 0$. Quindi il prodotto $J = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$ è finito. Sia $\mathfrak{m}$ un ideale massimale. Per $\mathfrak{p} \ne \mathfrak{m}$ si ha $\mathfrak{p} \not\subseteq \mathfrak{m}$, quindi $\mathfrak{p}A_{\mathfrak{m}} = A_{\mathfrak{m}}$. Dunque $JA_{\mathfrak{m}} = \mathfrak{m}^{n_{\mathfrak{m}}}A_{\mathfrak{m}} = IA_{\mathfrak{m}}$. Quindi i moduli $(I + J)/I$ e $(I + J)/J$ sono nulli in ogni ideale massimale. Per la @prop:lclz-exact-local sono nulli, e $I = I + J = J$.
3. Se $I = \prod_{\mathfrak{p}} \mathfrak{p}^{m_{\mathfrak{p}}}$, lo stesso calcolo dà $IA_{\mathfrak{p}} = \mathfrak{p}^{m_{\mathfrak{p}}}A_{\mathfrak{p}}$. Potenze diverse dell'ideale massimale di un DVR sono diverse per il @lem:dede-powers, quindi $m_{\mathfrak{p}} = n_{\mathfrak{p}}$.
:::

::: solution exr:dede-class-group
1. Sottraendo un elemento di $A$ da $\alpha$, possiamo supporre $\alpha = a + b\sqrt{-5}$ con $|a|, |b| \le \tfrac12$. Se $|b| \le \tfrac38$, prendiamo $t = 1$ e $\gamma = 0$, poiché $N(\alpha) \le \tfrac14 + 5 \cdot \tfrac{9}{64} = \tfrac{61}{64}$. Altrimenti $\tfrac34 < |2b| \le 1$. Prendiamo $t = 2$. Sottraendo $\pm\sqrt{-5}$ e un intero da $2\alpha$ si ottiene $a' + b'\sqrt{-5}$ con $|a'| \le \tfrac12$ e $|b'| \le \tfrac14$, di norma al più $\tfrac14 + \tfrac{5}{16} = \tfrac{9}{16}$. Se all'inizio abbiamo sottratto da $\alpha$ un $\varepsilon \in A$, aggiungiamo $t\varepsilon$ a $\gamma$.
2. Sia $\delta \in I$. Scegliamo $t$ e $\gamma$ per $\alpha = \delta/\beta$. Allora $t\delta - \gamma\beta$ appartiene a $I$ e la sua norma è minore di $N(\beta)$. Quindi è $0$, e $t\delta \in \beta A$. Poiché $t$ divide $2$, si ha $2\delta \in \beta A$.
3. Per il punto 2, $J = 2\beta^{-1}I$ è un ideale di $A$. Appartiene alla classe di $I$ e contiene $2\beta^{-1}\beta = 2$. Quindi $J$ divide $(2) = P^2$, e $J$ è $A$, $P$ oppure $(2)$. Dunque ogni classe è $[A]$ oppure $[P]$. L'ideale $P$ non è principale, poiché nessun elemento ha norma $2$. Quindi l'ordine è $2$.
:::

::: solution exr:dede-sum
1. Per $x \in I$ e $y \in J$ sia $bx$ che $ay$ appartengono a $IJ$, quindi l'applicazione va in $R \oplus IJ$. L'applicazione $(u, w) \mapsto (au + w, bu - w)$ va da $R \oplus IJ$ a $I \oplus J$. Le due applicazioni sono inverse l'una dell'altra: $a(x + y) + bx - ay = (a + b)x = x$ e $b(x + y) - bx + ay = y$, e $(au + w) + (bu - w) = u$ e $b(au + w) - a(bu - w) = w$. Per $P$ e $Q$ prendiamo $a = -2$ e $b = 3$. L'applicazione è $(x, y) \mapsto (x + y, 3x + 2y)$, da $P \oplus Q$ a $R \oplus (1 + \sqrt{-5})$.
2. Siano $I$ e $J$ ideali frazionari non nulli. Come nella dimostrazione della @prop:dede-sum, sostituiamo $J$ con un multiplo contenuto in $R$ e $I$ con un multiplo $\lambda I \subseteq R$ coprimo con $J$. Allora vale il punto 1, e $I \oplus J \cong R \oplus \lambda IJ \cong R \oplus IJ$. Un modulo $M \ne 0$ finitamente generato e privo di torsione è $I_1 \oplus \dots \oplus I_n$ per la @prop:dede-torsion-free, e $n - 1$ applicazioni danno $R^{n-1} \oplus I_1 \cdots I_n$.
3. I ranghi si sommano, quindi $M$ e $M'$ hanno lo stesso rango $n$. Se $n = 0$, entrambi sono $0$, e se $N = 0$ non c'è nulla da dimostrare. Altrimenti $M \cong R^{n-1} \oplus J$, $M' \cong R^{n-1} \oplus J'$ e $N \cong R^{m-1} \oplus C$. Per il punto 2, $M \oplus N \cong R^{n + m - 1} \oplus JC$ e $M' \oplus N \cong R^{n + m - 1} \oplus J'C$. Per il punto 3 del @thm:dede-steinitz, $J'C = \lambda JC$ per un certo $\lambda \in K$ non nullo. Moltiplicando per $C^{-1}$ si ottiene $J' = \lambda J$, quindi $M \cong M'$.
:::

::: solution exr:dede-kummer
1. Il polinomio minimo di $\zeta$ è $\Phi_{23} = 1 + x + \dots + x^{22}$, quindi $A \cong \mathbb{Z}[x]/(\Phi_{23})$. Abbiamo $\Phi_{23}(2) = 2^{23} - 1 = 47 \cdot 178481$. Quindi $\zeta \mapsto 2$ definisce un'applicazione da $A$ su $\mathbb{F}_{47}$, e $A/\mathfrak{q} \cong \mathbb{F}_{47}$.
2. Sia $F = \mathbb{Q}(\sqrt{-23})$ e sia $H$ il gruppo degli automorfismi di $\mathbb{Q}(\zeta)$ che fissano $F$. Per $\alpha \in A$ poniamo $\beta = \prod_{\sigma \in H} \sigma(\alpha)$. Ciascun $\sigma(\alpha)$ appartiene ad $A$, quindi $\beta$ è intero su $\mathbb{Z}$, e $\beta$ è fissato da $H$, quindi $\beta \in F$. Poiché $-23 \equiv 1 \pmod 4$, la @prop:intx-quadratic dà $\beta = (a + b\sqrt{-23})/2$ con $a, b \in \mathbb{Z}$. La norma di $\alpha$ è il prodotto di tutti i suoi coniugati. Si distribuiscono nelle due classi laterali di $H$, quindi la norma è $\beta\bar\beta = (a^2 + 23b^2)/4$.
3. Supponiamo $\mathfrak{q} = (\alpha)$. L'anello $A$ è libero su $\mathbb{Z}$ con base $1, \zeta, \dots, \zeta^{21}$. L'indice di $\alpha A$ è il valore assoluto del determinante della moltiplicazione per $\alpha$, cioè della norma di $\alpha$. Quindi $a^2 + 23b^2 = 4 \cdot 47 = 188$. Allora $|b| \le 2$, e $a^2$ vale $188$, $165$ oppure $96$. Nessuno di questi è un quadrato. Quindi $\mathfrak{q}$ non è principale.
:::

::: solution exr:dede-pruefer
1. Sia $A$ un dominio di Prüfer e $\mathfrak{p}$ un primo. Siano $a, b \in A$ non nulli e $I = (a, b)$. Poiché $II^{-1} = A$, esistono $\beta, \gamma \in I^{-1}$ tali che $a\beta + b\gamma = 1$. Tutti gli elementi $a\beta$, $b\beta$, $a\gamma$, $b\gamma$ appartengono ad $A$. Uno tra $a\beta$ e $b\gamma$ non appartiene a $\mathfrak{p}$. Se è $a\beta$, allora $b/a = (b\beta)/(a\beta) \in A_{\mathfrak{p}}$. Altrimenti $a/b = (a\gamma)/(b\gamma) \in A_{\mathfrak{p}}$. Quindi $A_{\mathfrak{p}}$ è un anello di valutazione.

Viceversa, supponiamo che tutti gli $A_{\mathfrak{p}}$ siano anelli di valutazione e che $I$ sia generato da elementi non nulli $\alpha_1, \dots, \alpha_n$. Supponiamo che $II^{-1}$ sia contenuto in un ideale massimale $\mathfrak{m}$. Sia $v$ la valutazione di $A_{\mathfrak{m}}$ e ordiniamo i generatori in modo che $v(\alpha_1)$ sia il valore minimo. Allora $\alpha_i/\alpha_1 = a_i/s$ con $a_i \in A$ e $s \in A \setminus \mathfrak{m}$. Quindi $s/\alpha_1 \in I^{-1}$ e $s \in II^{-1} \subseteq \mathfrak{m}$, una contraddizione.
2. In un dominio noetheriano ogni ideale è finitamente generato e ogni ideale frazionario non nullo è della forma $\alpha I$ con $\alpha \in K^\times$ e $I$ ideale non nullo. Quindi il dominio è di Prüfer esattamente quando ogni ideale frazionario non nullo è invertibile, e questo è il @thm:dede-invertible. Nell'anello dell'@ex:dede-lex ogni ideale finitamente generato è principale, quindi, se non è nullo, è invertibile. L'anello è un dominio di Prüfer e non è noetheriano.
:::

::: solution exr:dede-compute
Per la @prop:dede-quadratic-primes esiste un primo di norma $p$ esattamente quando $-5$ è un quadrato modulo $p$. I programmi dell'@alg:dede-factor e dell'@alg:dede-principal producono questa tabella.

| $p$ | Primi di norma $p$ | Principale | $p \bmod 20$ |
| --- | --- | --- | --- |
| 2 | $P$ | no | 2 |
| 3 | $Q$, $Q'$ | no | 3 |
| 5 | $(\sqrt{-5})$ | sì | 5 |
| 7 | $(7, \sqrt{-5} \pm 3)$ | no | 7 |
| 11, 13, 17, 19 | nessuno | | 11, 13, 17, 19 |
| 23 | $(23, \sqrt{-5} \pm 8)$ | no | 3 |
| 29 | $(3 + 2\sqrt{-5})$, $(3 - 2\sqrt{-5})$ | sì | 9 |

Per $p \ne 2, 5$ la tabella suggerisce questa regola. Esistono primi di norma $p$ quando $p \equiv 1, 3, 7, 9 \pmod{20}$, e sono principali quando $p \equiv 1, 9 \pmod{20}$. Una metà della regola è facile: se $p = a^2 + 5b^2$, allora $p \equiv a^2 \pmod 5$, quindi $p \equiv \pm 1 \pmod 5$. Inoltre $p$ è dispari, dunque uno tra $a$ e $b$ è pari e l'altro è dispari, e $p \equiv a^2 + b^2 \equiv 1 \pmod 4$. Insieme, si ha $p \equiv 1$ oppure $9 \pmod{20}$. Il primo numero primo nella classe di $1$ è $41 = 6^2 + 5$.
:::

::: solution exr:dede-lean
La dimostrazione in Mathlib è un'istanza. Unisce tre fatti: un dominio a ideali principali è noetheriano, i suoi ideali primi non nulli sono massimali, ed è integralmente chiuso. Quest'ultimo segue dalla fattorizzazione unica, come nell'@ex:dede-dedekind.

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  exact IsPrincipalIdealRing.isDedekindDomain A
```
:::
