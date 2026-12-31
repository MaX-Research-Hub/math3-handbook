---
title: Funzioni che si annullano su un insieme
source: content/G9-differential-topology/01-sard-theorem/03-msrd-flat.md
source_hash: "74ef49f5"
translator: agent
reviewed_by: ""
---

Sia $f$ una funzione di classe $C^k$ sul piano che si annulla su un insieme $A$. Quanto è piccola $f$ vicino a un punto di $A$? Prendi $f(x, y) = y$ e sia $A$ la retta $y = 0$. Allora $f$ è grande quanto la distanza da $A$, ma se ci si muove su $A$, allora $f$ vale $0$. D'altra parte, prendi $A = C \times C$ con l'insieme di Cantor $C$ della @fig:msrd-opening. Una funzione che si annulla su questo insieme ha tutte e due le derivate parziali uguali a $0$ su di esso, perché ogni punto di $A$ è limite di punti di $A$ in tutte e due le direzioni. Per ripetizione, $f$ e tutte le sue derivate fino all'ordine $k$ si annullano su $A$.

In generale un insieme è una mescolanza. Il lemma di questa sezione, dovuto ad A. P. Morse, separa i due tipi di punti [@morse1939]. Seguiamo la forma della dimostrazione che dà Norton [@norton1986].

## Il lemma

Sia $B \subseteq \mathbb{R}^d$ una palla compatta di raggio positivo e $U \subseteq \mathbb{R}^m$ un aperto. Un embedding $C^1$ di $B$ in $U$ è un'applicazione $\psi \colon B \to U$ che si prolunga a un'applicazione iniettiva di classe $C^1$ su un intorno di $B$, con derivate iniettive.

::: lemma lem:msrd-flat (Lemma di decomposizione di Morse) {lean="none: Mathlib has no decomposition lemma of this kind"}
Siano $m, k \geq 0$ interi, sia $U \subseteq \mathbb{R}^m$ un aperto e $A \subseteq U$ un sottoinsieme qualsiasi. Esistono un insieme numerabile $A_0$ e al più una quantità numerabile di insiemi $A_1, A_2, \dots$ con $A = A_0 \cup A_1 \cup A_2 \cup \cdots$. Per ogni $i \geq 1$ esiste un embedding $C^1$ $\psi_i \colon B_i \to U$ di una palla compatta $B_i$ di dimensione $m_i$ con $1 \leq m_i \leq m$ e $A_i \subseteq \psi_i(B_i)$, con questa proprietà. Sia $f \colon U \to \mathbb{R}$ di classe $C^k$ e $f = 0$ su $A$. Allora per ogni $i$ e ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ |f(\psi_i(x))| \leq \varepsilon |x - y|^k \qquad \text{per ogni } x, y \in B_i \text{ con } \psi_i(y) \in A_i \text{ e } |x - y| < \delta . $$ {#eq:msrd-flat}
:::

Questo è il **lemma di decomposizione di Morse**. I pezzi dipendono da $A$ e $k$, ma non da $f$. Nella @fig:msrd-flat un pezzo sta su una curva.

::: figure fig:msrd-flat {fig=g9-msrd-flat width=0.95}
(a) Un insieme $A$ con una parte su una curva $\psi(B)$. (b) Una funzione $f$ con $f = 0$ su $A$, lungo la curva. Vicino a ogni punto $y$ del pezzo il grafico resta tra $-\varepsilon|x - y|^k$ e $\varepsilon|x - y|^k$.
:::

::: proof
La dimostrazione elimina una dimensione o una derivata alla volta. In alcuni punti di $A$ una funzione che si annulla su $A$ ha una derivata diversa da $0$. Lì $A$ sta in un grafico e si perde una dimensione. Negli altri punti tutte le derivate prime si annullano e si perde una derivata.

Sia $P(m, k)$ l'enunciato per i numeri $m$ e $k$ e per tutti $U$ e $A$. Per $k = 0$ si legge $|x - y|^0$ come $1$.

*Il caso $m = 0$.* Allora $U$ ha al più un punto, e $A_0 = A$.

*Il caso $k = 0$, $m \geq 1$.* L'insieme aperto $U$ è un'unione di una quantità numerabile di palle compatte $B_i \subseteq U$. Sia $\psi_i$ l'inclusione e $A_i = A \cap B_i$. Una funzione continua $f$ è uniformemente continua su $B_i$, e $f(y) = 0$ per $y \in A_i$. Questa è l'@eq:msrd-flat.

*Il passo induttivo.* Siano $m, k \geq 1$, e supponi che valgano $P(m-1, k)$ e $P(m, k-1)$. Sia $\mathcal{F}$ l'insieme delle funzioni di classe $C^k$ su $U$ che si annullano su $A$. Sia $A'$ l'insieme dei punti $p \in A$ con $dg_p \neq 0$ per un certo $g \in \mathcal{F}$, e sia $A'' = A \setminus A'$. Li decomponiamo tutti e due.

*Punti di $A'$.* Sia $p \in A'$ e prendi $g \in \mathcal{F}$ con $dg_p \neq 0$. Tutti i punti di $A$ sono zeri di $g$. Se $m = 1$, allora $g$ è iniettiva vicino a $p$, quindi $p$ è un punto isolato di $A$. L'insieme dei punti isolati di $A$ è numerabile, perché $\mathbb{R}$ è a base numerabile, e inseriamo questi punti in $A_0$. Sia $m \geq 2$. Per il teorema della funzione implicita (@thm:implicit-function) esistono un intorno $V$ di $p$ in $U$, un aperto $W \subseteq \mathbb{R}^{m-1}$ e una funzione $h \colon W \to \mathbb{R}$ di classe $C^k$ con questa proprietà. Dopo una permutazione delle coordinate, gli zeri di $g$ in $V$ sono i punti $(w, h(w))$ con $w \in W$. Quindi $\varphi(w) = (w, h(w))$ è un'applicazione iniettiva $W \to U$ di classe $C^k$ con derivata iniettiva, e $A \cap V \subseteq \varphi(W)$. Ogni sottoinsieme di $\mathbb{R}^m$ è uno [[lindelof-space|spazio di Lindelöf]]. Quindi una quantità numerabile di questi insiemi $V$ copre $A'$, e basta decomporre un insieme $A \cap V$.

Applica ora $P(m-1, k)$ a $W$ e all'insieme $E = \varphi^{-1}(A)$. Dà un insieme numerabile $E_0$, i pezzi $E_i$ ed embedding $C^1$ $\chi_i \colon B_i \to W$. Prendi $\varphi(E_0)$ come insieme numerabile, i pezzi $\varphi(E_i) \subseteq A$ e le applicazioni $\psi_i = \varphi \circ \chi_i$. L'applicazione $\chi_i$ si prolunga a un intorno di $B_i$, e un intorno più piccolo viene mandato in $W$. Quindi $\psi_i$ è un embedding $C^1$.

Sia $f \in \mathcal{F}$. Allora $f \circ \varphi$ è di classe $C^k$ su $W$ e si annulla su $E$. Quindi l'@eq:msrd-flat vale per $f \circ \varphi$, $\chi_i$ e $E_i$. Vale $(f \circ \varphi)(\chi_i(x)) = f(\psi_i(x))$. Poiché $\varphi$ è iniettiva, $\chi_i(y) \in E_i$ equivale a $\psi_i(y) \in \varphi(E_i)$. Questa è quindi la stima @eq:msrd-flat per $f$, $\psi_i$ e il pezzo $\varphi(E_i)$.

*Punti di $A''$.* Applica $P(m, k-1)$ a $U$ e all'insieme $A''$. Si ottiene un insieme numerabile e pezzi $D_i \subseteq A''$ con embedding $C^1$ $\psi_i \colon B_i \to U$. Mostriamo che questi pezzi soddisfano anche l'@eq:msrd-flat per l'esponente $k$. Sia $f \in \mathcal{F}$. Per la definizione di $A''$ le derivate parziali $\partial_1 f, \dots, \partial_m f$ si annullano su $A''$. Sono di classe $C^{k-1}$. Sia $\varepsilon > 0$. Per ogni $i$ esiste un $\delta > 0$ tale che
$$ |\partial_j f(\psi_i(z))| \leq \varepsilon |z - y|^{k-1} \qquad \text{per } z, y \in B_i, \ \psi_i(y) \in D_i, \ |z - y| < \delta \text{ e ogni } j . $$ {#eq:msrd-flat-gradient}
Siano $x, y \in B_i$ con $\psi_i(y) \in D_i$ e $|x - y| < \delta$. La palla $B_i$ è convessa, quindi i punti $z_t = y + t(x - y)$ con $0 \leq t \leq 1$ stanno in $B_i$, e $|z_t - y| = t|x - y|$. La funzione $F(t) = f(\psi_i(z_t))$ è di classe $C^1$. Sia $\Lambda$ il massimo della norma della derivata di $\psi_i$ su $B_i$. Per la regola della catena e per l'@eq:msrd-flat-gradient,
$$ |F'(t)| \leq \sqrt{m} \, \varepsilon |z_t - y|^{k-1} \cdot \Lambda |x - y| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k . $$ {#eq:msrd-flat-integral}
Poiché $F(0) = f(\psi_i(y)) = 0$, integrando da $0$ a $1$ ottieni $|f(\psi_i(x))| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k$. Il fattore $\sqrt{m} \, \Lambda$ dipende solo da $m$ e da $i$, ed $\varepsilon$ è arbitrario. Questa è @eq:msrd-flat.

Per induzione su $m$, e per ogni $m$ su $k$, il lemma vale.
:::

::: pitfall pit:msrd-c1-parameter (Gli embedding sono solo di classe C¹)
La formula di Taylor per $f \circ \psi_i$ non dimostra l'@eq:msrd-flat. L'applicazione $\psi_i$ è una composizione di grafici le cui classi vanno da $C^k$ fino a $C^1$. Quindi $f \circ \psi_i$ è in generale solo di classe $C^1$. La dimostrazione prende una derivata alla volta e usa la regola della catena una sola volta per ognuna.
:::

::: example ex:msrd-flat-mixture (Un pettine)
Sia $A = C \times \mathbb{R}$ con un insieme di Cantor $C$. Una funzione $f$ di classe $C^1$ che si annulla su $A$ ha $\partial_y f = 0$ su $A$, poiché $A$ è fatto di rette verticali. Ha anche $\partial_x f = 0$ su $A$, poiché nessun punto di $C$ è isolato. Quindi $A' = \varnothing$, e i pezzi sono dischi nel piano. Ogni retta sarebbe un pezzo naturale, ma le rette sono non un'infinità numerabile di.
:::

::: check chk:msrd-flat
1. Sia $A$ l'unione dei due assi coordinati in $\mathbb{R}^2$ e $k = 1$. Trova $A'$ e $A''$.
2. Sia $m = 1$ e $k = 2$. Descrivi i pezzi per $A = K$ e per $A = \mathbb{Z}$.
3. Dove la dimostrazione usa che le palle $B_i$ sono convesse?
:::
