---
title: Ricorrenza
source: content/N10-dynamical-systems/12-area-preserving/03-apm-recurrence.md
source_hash: "ef72a944"
translator: agent
reviewed_by: ""
---

Nella @fig:apm-area il disco (a) ruota attorno a $(\pi, 0)$ e torna vicino al punto di partenza, mentre il disco (b) si allunga lungo una curva che passa per $(0, 0)$. Sul toro anche l'ago del disco (b) ritorna, poiché conserva l'area e il toro ha area finita. Poincaré trasformò questa osservazione in un teorema.

::: theorem thm:apm-recurrence (Teorema di ricorrenza di Poincaré)
Sia $f \colon W \to \mathbb{R}^2$ un'applicazione che conserva l'area, sia $D \subseteq W$ compatto e misurabile secondo Jordan con $f(D) \subseteq D$, e sia $U \subseteq D$ compatto e misurabile secondo Jordan con $v(U) > 0$.

1. Esistono $n$ con $1 \le n \le v(D)/v(U)$ e $\mathbf{x} \in U$ tali che $f^n(\mathbf{x}) \in U$.
2. Se $U$ ha punti interni, allora qualche $\mathbf{y} \in U$ soddisfa $f^n(\mathbf{y}) \in U$ per infiniti valori di $n$.
:::

::: proof
1. Sia $N$ la parte intera di $v(D)/v(U)$. Per il teorema del cambio di variabili (@thm:change-of-variables) gli insiemi $U, f(U), \dots, f^N(U)$ sono compatti e misurabili secondo Jordan, e ognuno ha area $v(U)$. Sono contenuti in $D$. Se fossero a due a due disgiunti, l'additività del volume (@prop:volume-additive) darebbe $v(D) \ge (N + 1) v(U) > v(D)$. Quindi $f^i(U) \cap f^j(U)$ non è vuoto per qualche $0 \le i < j \le N$. Poiché $f^i$ è iniettiva, $U \cap f^{j - i}(U)$ non è vuoto, e $n = j - i$ va bene.
2. Sia $B_0 \subseteq U$ un disco chiuso di raggio positivo. Supponi di aver trovato, per un certo $k \ge 0$, un disco chiuso $B_k$ di raggio positivo. Sia $B'_k$ il disco chiuso con lo stesso centro e metà del raggio. L'applicazione $g = f^{k+1}$ conserva l'area e manda $D$ in $D$, quindi la parte 1, usata per $g$ e $B'_k$, dà $\mathbf{x} \in B'_k$ e $n_k = (k + 1) j$, con $j \ge 1$, tali che $f^{n_k}(\mathbf{x}) \in B'_k$. I due punti sono interni a $B_k$, quindi per continuità esiste un disco chiuso $B_{k+1}$ attorno a $\mathbf{x}$ di raggio positivo con $B_{k+1} \subseteq B_k$ e $f^{n_k}(B_{k+1}) \subseteq B_k$. I dischi compatti annidati $B_k$ hanno un punto comune $\mathbf{y}$. Per ogni $k$, $f^{n_k}(\mathbf{y}) \in B_k \subseteq U$, e $n_k \ge k + 1$, quindi i tempi $n_k$ sono illimitati.
:::

La stessa dimostrazione vale sul toro $\mathbb{S} \times \mathbb{S}$ con $D$ uguale a tutto il toro, di area $4\pi^2$. Quindi con $T_K$ ogni disco del toro incontra una delle sue immagini, qualunque sia $K$, e alcuni dei suoi punti ci tornano infinite volte. Il teorema non dice quanto tempo ci vuole per un singolo punto, e non dice niente sugli altri punti.

::: proposition prop:apm-no-attractor (Niente attrattori)
Un'applicazione $f \colon W \to \mathbb{R}^2$ che conserva l'area non ha punti fissi attrattivi (@def:orb-attracting-point).
:::

::: proof
Supponi che $\mathbf{p}$ sia attrattivo, con un intorno $U$ tale che $f(U) \subseteq U$ e $f^n(\mathbf{x}) \to \mathbf{p}$ per ogni $\mathbf{x} \in U$. Sia $B \subseteq U$ il disco chiuso di raggio $\rho > 0$ attorno a $\mathbf{p}$. Ogni $\mathbf{x} \in B$ ha qualche $n_{\mathbf{x}} \ge 1$ con $f^{n_{\mathbf{x}}}(\mathbf{x})$ nel disco aperto di raggio $\rho/2$ attorno a $\mathbf{p}$, e per continuità lo stesso vale per ogni punto vicino a $\mathbf{x}$. Un numero finito di questi intorni copre $B$, quindi esiste $N$ tale che ogni orbita che parte da $B$ torna in $B$ entro $N$ passi.

Sia $D = B \cup f(B) \cup \dots \cup f^N(B)$, un sottoinsieme di $U$ compatto e misurabile secondo Jordan. Un'orbita che parte da $B$ visita $B$ ai tempi $0 = t_0 < t_1 < \cdots$, con intervalli lunghi al più $N$, quindi tutti i suoi punti stanno in $D$, e $f(D) \subseteq D$. Sia $E \subseteq B$ il disco chiuso di raggio $\rho/4$ attorno a un punto alla distanza $3\rho/4$ da $\mathbf{p}$. Per la parte 2 del teorema di ricorrenza di Poincaré (@thm:apm-recurrence) qualche $\mathbf{y} \in E$ ha $f^n(\mathbf{y}) \in E$ per infiniti valori di $n$. Ma $E$ è chiuso e non contiene $\mathbf{p}$, quindi $f^n(\mathbf{y}) \not\to \mathbf{p}$.
:::

Lo stesso ragionamento, per $f^n$, esclude le orbite periodiche attrattive. Quindi il ritratto di fase di un'applicazione che conserva l'area non ha pozzi. Le sue orbite restano su curve invarianti, come negli anelli della @fig:apm-opening, oppure vagano e ritornano, come nel mare.

::: remark rem:apm-elliptic-stability (Stabilità dei punti ellittici)
Un punto fisso $\mathbf{p}$ è stabile se ogni intorno di $\mathbf{p}$ contiene un intorno più piccolo i cui punti restano per sempre nel primo. Vicino a un punto ellittico la derivata ruota i punti dell'angolo $\beta$ della @prop:apm-trace, e i termini lineari non dicono altro. La stabilità vale se attorno a $\mathbf{p}$ esistono curve chiuse invarianti, piccole quanto si vuole. Ognuna di queste curve racchiude un disco che $f$ manda su se stesso, così le orbite che partono da dentro restano dentro. Moser dimostrò che queste curve esistono se $f$ è abbastanza liscia e $e^{i\beta}$ non è una radice dell'unità d'ordine $3$ o $4$ [@moser1973]. Serve anche che un coefficiente della serie di Taylor di $f$, la torsione, sia diverso da zero. La dimostrazione è simile a quella del @thm:apm-kam. Gli anelli attorno a $(\pi, 0)$ nella @fig:apm-opening sono curve di questo tipo.
:::

::: check chk:apm-recurrence
1. Per l'applicazione $(x, y) \mapsto (x/2, y/2)$ del disco unitario chiuso, con $U$ l'annulo $\frac34 \le |\mathbf{x}| \le 1$, dimostra che la conclusione del teorema di ricorrenza di Poincaré (@thm:apm-recurrence) non vale. Quale ipotesi manca?
2. Quale ipotesi manca per la traslazione $(x, y) \mapsto (x + 1, y)$ del piano?
3. Dimostra direttamente che un'applicazione lineare del piano con determinante $1$ non ha punti fissi attrattivi.
:::
