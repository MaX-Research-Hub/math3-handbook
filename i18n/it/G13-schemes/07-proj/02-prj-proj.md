---
title: Proj di un anello graduato
source: content/G13-schemes/07-proj/02-prj-proj.md
source_hash: "d0158d14"
translator: agent
reviewed_by: ""
---

## Primi omogenei

Sia $S_\bullet = \bigoplus_{n \ge 0} S_n$ un anello graduato (@def:hsam-graded-ring). L'ideale $S_+$ è generato dagli elementi di grado positivo. È l'**ideale irrilevante** di $S_\bullet$. Per $S_\bullet = k[x_0, \dots, x_n]$ è $(x_0, \dots, x_n)$, e il suo unico zero è il vettore $0$, che non è un punto di $\mathbb{P}^n$.

Sia $f$ omogeneo di grado $d \ge 1$. L'anello $S_f$ è graduato da tutti gli interi, e $a/f^m$ ha grado $\deg a - md$. La sua parte di grado $0$ è l'anello
$$ S_{(f)} = \{ a/f^m : m \ge 0, \ a \in S_{md} \} \subseteq S_f . $$ {#eq:prj-degree-zero}

::: definition def:prj-proj (L'insieme Proj e la sua topologia)
Come insieme, $\operatorname{Proj} S_\bullet$ è formato dagli ideali primi omogenei $\mathfrak{p}$ di $S_\bullet$ con $S_+ \not\subseteq \mathfrak{p}$. Per un ideale omogeneo $I$ e un elemento omogeneo $f$ poni
$$ V_+(I) = \{ \mathfrak{p} : I \subseteq \mathfrak{p} \} , \qquad D_+(f) = \{ \mathfrak{p} : f \notin \mathfrak{p} \} . $$ {#eq:prj-topology}
I chiusi di $\operatorname{Proj} S_\bullet$ sono gli insiemi $V_+(I)$.
:::

::: lean def:prj-proj
:::

Questa è la topologia di un sottospazio dello spettro. Un $\mathfrak{p}$ omogeneo contiene un ideale esattamente quando contiene tutte le parti omogenee dei suoi elementi. Quindi $V_+(I)$ è l'intersezione degli insiemi $V_+(f)$ per gli $f \in I$ omogenei, e gli insiemi $D_+(f)$ formano una base. Bastano quelli con $f$ di grado *positivo*. Sia $f$ di grado $0$ e $\mathfrak{p} \in D_+(f)$. Qualche $g$ omogeneo di grado positivo non appartiene a $\mathfrak{p}$, e allora $\mathfrak{p} \in D_+(fg) \subseteq D_+(f)$. Per la definizione di ideale primo $D_+(f) \cap D_+(g) = D_+(fg)$.

Per verificare se un ideale omogeneo $\mathfrak{p} \ne S_\bullet$ è primo, bastano gli elementi omogenei. Siano $a, b \notin \mathfrak{p}$, e siano $a_i$ e $b_j$ le loro parti di grado più alto che non stanno in $\mathfrak{p}$. La parte di grado $i + j$ di $ab$ è $a_ib_j$ più elementi di $\mathfrak{p}$. Quindi se $a_ib_j \notin \mathfrak{p}$, allora $ab \notin \mathfrak{p}$.

::: example ex:prj-first (Tre anelli piccoli)
1. Sia $S_\bullet = A[x]$ con $x$ di grado $1$. Un primo omogeneo senza $x$ è $\mathfrak{q}[x]$ con $\mathfrak{q}$ primo di $A$. Quindi $\operatorname{Proj} A[x] = D_+(x)$, e i suoi punti sono quelli di $\operatorname{Spec} A$. L'anello $S_{(x)}$ è $A$.
2. Per $S_\bullet = k[x, y]$ con $k$ algebricamente chiuso i punti sono l'ideale $0$ e gli ideali $(bx - ay)$ con $(a : b) \in \mathbb{P}^1(k)$ (@fig:prj-homogeneous mostra questi ideali su una conica).
3. Se $S_n = 0$ per ogni $n \ge 1$, allora $S_+ = 0$ e $\operatorname{Proj} S_\bullet$ è vuoto.
:::

::: figure fig:prj-homogeneous {fig=g13-prj-homogeneous width=0.95}
Primi omogenei di $S_\bullet = k[x, y, z]/(xz - y^2)$. A sinistra: il cono $\operatorname{Spec} S_\bullet$. Una retta per il vertice è un primo omogeneo, e il vertice è il primo $S_+$. A destra: in $\operatorname{Proj} S_\bullet$ ogni retta è un punto di una conica, e il vertice è stato eliminato. Il punto generico è l'ideale $0$.
:::

## Lo schema

::: theorem thm:prj-proj (Proj è uno schema)
Sia $S_\bullet$ un anello graduato, e siano $f$ e $g$ omogenei di gradi $d \ge 1$ ed $e \ge 1$.

1. L'applicazione $\varphi_f : D_+(f) \to \operatorname{Spec} S_{(f)}$, $\mathfrak{p} \mapsto \mathfrak{p}S_f \cap S_{(f)}$, è un omeomorfismo.
2. Questa applicazione manda $D_+(fg)$ su $D(g^d/f^e)$, e l'applicazione di localizzazione $S_{(f)} \to S_{(fg)}$ induce un isomorfismo $S_{(f)}[(g^d/f^e)^{-1}] \cong S_{(fg)}$.
3. Esiste un fascio di anelli $\mathcal{O}$ su $\operatorname{Proj} S_\bullet$ con $\mathcal{O}(D_+(f)) = S_{(f)}$ per ogni $f$ di questo tipo, con le applicazioni di localizzazione come restrizioni. Con questo fascio $\operatorname{Proj} S_\bullet$ è uno schema. L'insieme $D_+(f)$ è un aperto affine con anello $S_{(f)}$. Gli omomorfismi $S_0 \to S_{(f)}$ danno un morfismo $\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$.
:::

::: proof
*Parte 1.* Costruiamo l'applicazione inversa. Sia $\mathfrak{q}$ un primo di $S_{(f)}$. Per $n \ge 0$ sia
$$ \mathfrak{p}_n = \{ a \in S_n : a^d/f^n \in \mathfrak{q} \} , \qquad \mathfrak{p} = \bigoplus_n \mathfrak{p}_n . $$ {#eq:prj-inverse}
La frazione $a^d/f^n$ ha grado $0$, quindi la condizione ha senso. Siano $a, b \in \mathfrak{p}_n$. Ciascun termine di $(a + b)^{2d}/f^{2n}$ contiene $a^d$ oppure $b^d$, quindi è un multiplo di $a^d/f^n$ oppure $b^d/f^n$ in $S_{(f)}$. Il quadrato di $(a + b)^d/f^n$ sta in $\mathfrak{q}$, e quindi $a + b \in \mathfrak{p}_n$. Per $c \in S_m$ si ha $(ca)^d/f^{m + n} = (c^d/f^m)(a^d/f^n) \in \mathfrak{q}$. Quindi $\mathfrak{p}$ è un ideale omogeneo. Non contiene $f$, perché $f^d/f^d = 1$. Se $a \in S_n$ e $c \in S_m$ hanno $ca \in \mathfrak{p}$, lo stesso prodotto mostra che $c$ oppure $a$ sta in $\mathfrak{p}$. Quindi $\mathfrak{p}$ è un punto di $D_+(f)$.

Parti da $\mathfrak{p} \in D_+(f)$. Per $a \in S_n$ la frazione $a^d/f^n$ sta in $\mathfrak{p}S_f$ esattamente quando $a^d \in \mathfrak{p}$, cioè quando $a \in \mathfrak{p}$. Quindi l'@eq:prj-inverse restituisce $\mathfrak{p}$. Parti da $\mathfrak{q}$. Un elemento $h = a/f^m$ con $a \in S_{md}$ sta in $\mathfrak{p}S_f$ esattamente quando $a \in \mathfrak{p}$, cioè quando $h^d = a^d/f^{md} \in \mathfrak{q}$, quindi quando $h \in \mathfrak{q}$. Quindi $\varphi_f$ è biiettiva.

Per $\mathfrak{p} \in D_+(f)$ si ha $g \notin \mathfrak{p}$ esattamente quando $g^d/f^e \notin \varphi_f(\mathfrak{p})$. Quindi $\varphi_f$ manda $D_+(fg)$ su $D(g^d/f^e)$. Ciascun aperto principale di $\operatorname{Spec} S_{(f)}$ è di questa forma. Infatti, scrivi un elemento dato come $h = g/f^m$ con $m \ge 1$ e $g \in S_{md}$. Allora $g^d/f^{md} = h^d$, e $D(h^d) = D(h)$. Quindi le basi delle due topologie corrispondono.

*Parte 2.* Sia $h = g^d/f^e$. In $S_{(fg)}$ ha inverso $f^{d + e}/(fg)^d$, quindi esiste l'applicazione $S_{(f)}[h^{-1}] \to S_{(fg)}$. È suriettiva, perché per $a$ di grado $m(d + e)$
$$ \frac{a}{(fg)^m} = \frac{a\,g^{m(d - 1)}}{f^{m + me}} \cdot \Big( \frac{g^d}{f^e} \Big)^{-m} . $$ {#eq:prj-fraction}
Sia $a/f^m \in S_{(f)}$ che diventa $0$ in $S_{fg}$. Allora $f^Ng^Na = 0$ per un certo $N$, e quindi $h^N \cdot a/f^m = g^{Nd}a/f^{Ne + m} = 0$. Quindi l'applicazione è iniettiva.

*Parte 3.* Su $D_+(f)$ sia $\mathcal{O}_f$ il fascio strutturale di $\operatorname{Spec} S_{(f)}$, trasportato con $\varphi_f$. Per la parte 2 le restrizioni di $\mathcal{O}_f$ e $\mathcal{O}_g$ a $D_+(fg)$ sono tutte e due isomorfe a $\mathcal{O}_{fg}$. Su un insieme $D_+(fgh)$ tutti questi isomorfismi sono le applicazioni di localizzazione in $S_{(fgh)}$. Quindi soddisfano la condizione per l'incollamento, e il @thm:lrs-glue-sheaves dà $\mathcal{O}$. Gli insiemi $D_+(f)$ ricoprono $\operatorname{Proj} S_\bullet$, quindi è uno schema. Le applicazioni $S_0 \to S_{(f)}$ sono compatibili con le localizzazioni, e si incollano in un morfismo verso $\operatorname{Spec} S_0$ (@thm:schm-glue).
:::

::: lean thm:prj-proj
:::

Lo schema $\operatorname{Proj} S_\bullet$ si chiama **Proj di un anello graduato**. L'anello locale in $\mathfrak{p}$ è formato dalle frazioni $a/s$ con $a$ e $s$ omogenei dello stesso grado e $s \notin \mathfrak{p}$.

::: pitfall pit:prj-degree-zero (Elementi di grado 0)
Sia $f \in S_0$. Allora $D_+(f)$ è un aperto, ma in generale non è $\operatorname{Spec} (S_f)_0 = \operatorname{Spec} (S_0)_f$. È la controimmagine di $D(f) \subseteq \operatorname{Spec} S_0$, quindi è il $\operatorname{Proj}$ dell'anello graduato $S_f$. In $\mathbb{P}^1_{\mathbb{Z}}$ l'insieme $D_+(2)$ è la retta proiettiva su $\mathbb{Z}[1/2]$. Le sue funzioni globali sono $\mathbb{Z}[1/2]$, ma non è affine. Le funzioni possono anche differire. Per $S_\bullet = \mathbb{Z}[x]/(2x)$ e $f = 1$ si ha $(S_f)_0 = \mathbb{Z}$, ma $\operatorname{Proj} S_\bullet = D_+(x)$ è $\operatorname{Spec} \mathbb{F}_2$.
:::

## Di nuovo lo spazio proiettivo

::: proposition prop:prj-projective-space (Lo spazio proiettivo è un Proj) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $A$ un anello e $n \ge 0$, e sia $S_\bullet = A[x_0, \dots, x_n]$ con tutti gli $x_i$ di grado $1$. Allora $\operatorname{Proj} S_\bullet$ è lo schema $\mathbb{P}^n_A$ della @def:schm-projective-space, e $D_+(x_i)$ è il pezzo $U_i$.
:::

::: proof
Un primo che contiene tutti gli $x_i$ contiene $S_+$. Quindi gli insiemi $D_+(x_i)$ ricoprono $\operatorname{Proj} S_\bullet$. L'anello $S_{(x_i)}$ è $A[x_0/x_i, \dots, x_n/x_i]$, l'anello $A_i$ dell'@eq:schm-pieces. Gli anelli di $D_+(x_ix_j)$ come parte di $D_+(x_i)$ e di $D_+(x_j)$ sono lo stesso sottoanello $S_{(x_ix_j)}$ di $A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$. Quindi le applicazioni di transizione sono identità, come nella @def:schm-projective-space, e il @thm:schm-glue dà l'isomorfismo.
:::

## Separato, e quando quasicompatto

::: lemma lem:prj-radical (Un chiuso vuoto) {lean="none: the proof is long and is left to a later pass"}
Sia $I$ un ideale omogeneo di $S_\bullet$ e $g$ omogeneo di grado positivo. Allora $V_+(I) \subseteq V_+(g)$ esattamente quando $g^N \in I$ per qualche $N \ge 1$.
:::

::: proof
Se $g^N \in I$, allora ogni primo che contiene $I$ contiene $g$. Viceversa sia $V_+(I) \cap D_+(g)$ vuoto, e sia $e = \deg g$. Per gli $a \in I$ omogenei di grado $n$ le frazioni $a^e/g^n$ non stanno in nessun primo comune di $S_{(g)}$, per la parte 1 del @thm:prj-proj. Quindi generano l'ideale $S_{(g)}$. Quindi $1 = a/g^m$ con $a \in I \cap S_{me}$, e $g^N = g^{N - m}a \in I$ per un $N$ sufficientemente grande.
:::

::: proposition prop:prj-separated (Proj è separato)
1. Il morfismo $\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$ è separato per ogni anello graduato $S_\bullet$.
2. $\operatorname{Proj} S_\bullet$ è quasicompatto esattamente quando esiste un numero finito di elementi omogenei $f_1, \dots, f_r$ di grado positivo tali che ogni $g \in S_+$ omogeneo abbia una potenza in $(f_1, \dots, f_r)$.
:::

::: proof
1. Usa il ricoprimento con gli insiemi $D_+(f)$ e la @prop:vlc-cover. L'intersezione $D_+(f) \cap D_+(g) = D_+(fg)$ è affine. Per l'@eq:prj-fraction ogni elemento di $S_{(fg)}$ è un prodotto di un elemento di $S_{(f)}$ e dell'elemento $(g^d/f^e)^{-m} = f^{me}/g^{md}$ di $S_{(g)}$. Quindi $S_{(f)} \otimes_{S_0} S_{(g)} \to S_{(fg)}$ è suriettivo.
2. Se $\operatorname{Proj} S_\bullet$ è quasicompatto, un numero finito di $D_+(f_i)$ lo ricopre. Viceversa, se un numero finito di $D_+(f_i)$ lo ricopre, allora $\operatorname{Proj} S_\bullet$ è un'unione finita di schemi affini, quindi è quasicompatto. Lo ricoprono esattamente quando $V_+(f_1, \dots, f_r)$ è vuoto. Per il @lem:prj-radical questa è la condizione sulle potenze.
:::

::: lean prop:prj-separated
:::

Per $k[x_1, x_2, \dots]$ con infinite variabili di grado $1$ lo schema $\operatorname{Proj}$ non è quasicompatto. Un numero finito di $f_i$ di grado positivo contiene solo un numero finito di variabili, diciamo $x_1, \dots, x_m$, e nessuna potenza di $x_{m + 1}$ sta in $(x_1, \dots, x_m)$.

::: check chk:prj-proj
1. Sia $S_\bullet = k[x, y]$ con $\deg x = 1$ e $\deg y = 2$. Trova $S_{(x)}$ e $S_{(y)}$.
2. Sia $S_\bullet = \mathbb{Z}[x, y]/(xy)$ con $x$ e $y$ di grado $1$. Trova i pezzi $D_+(x)$ e $D_+(y)$ e la loro intersezione.
3. Dove si usa, nella dimostrazione della parte 1 del @thm:prj-proj, che $d \ge 1$?
4. Sia $S_\bullet = A[x]$, e sia $T_\bullet$ il sottoanello dei polinomi il cui coefficiente di $x$ è $0$. Confronta $\operatorname{Proj} S_\bullet$ e $\operatorname{Proj} T_\bullet$.
:::
