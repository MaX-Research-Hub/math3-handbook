---
title: Misura nulla e teorema di Sard
source: content/G4-manifolds/04-partitions-whitney/04-pou-sard.md
source_hash: "64f7cfa9"
translator: agent
reviewed_by: ""
---

Un'applicazione liscia $F \colon M \to N$ ha punti critici, dove il suo differenziale non è suriettivo, e valori critici, le immagini dei punti critici (@def:sie-critical-point, @def:sie-regular-value). Il Capitolo 3 ha mostrato che la controimmagine di un valore regolare è una sottovarietà. Questa sezione mostra che i valori regolari sono abbondanti: i valori critici formano un insieme di misura nulla. Quindi quasi ogni valore di un'applicazione liscia è regolare, e possiamo sceglierne uno ogni volta che una dimostrazione ne ha bisogno.

## Misura nulla nello spazio euclideo e in una varietà

N2 e N3 hanno definito gli insiemi di misura nulla con ricoprimenti numerabili con scatole o intervalli (@rem:mult-measure-zero, @def:leb-measure-zero). Riprendiamo la definizione in $\mathbb{R}^n$ e la estendiamo alle varietà.

::: definition def:pou-measure-zero (Misura nulla)
Un insieme $A \subseteq \mathbb{R}^n$ ha misura nulla quando per ogni $\varepsilon > 0$ esiste una quantità numerabile di cubi chiusi $Q_1, Q_2, \dots$ che ricoprono $A$ con $\sum_j \operatorname{vol}(Q_j) < \varepsilon$. Un sottoinsieme $A$ di una varietà liscia $n$-dimensionale $M$ ha misura nulla in $M$ quando $\varphi(A \cap U)$ ha misura nulla in $\mathbb{R}^n$ per ogni carta liscia $(U, \varphi)$ di $M$. Questa è la nozione di **misura nulla in una varietà**.
:::

::: lean def:pou-measure-zero
:::

Scatole e cubi danno gli stessi insiemi di misura nulla, poiché una scatola può essere ricoperta da una quantità numerabile di cubi piccoli di volume totale arbitrariamente vicino al suo volume. Cubi aperti e cubi chiusi danno anch'essi gli stessi insiemi: basta ingrandire leggermente ogni cubo. Tre fatti in $\mathbb{R}^n$ vengono usati ripetutamente.

1. Un sottoinsieme di un insieme di misura nulla ha misura nulla.
2. Un'unione numerabile di insiemi $A_1, A_2, \dots$ di misura nulla ha misura nulla: ricopri $A_j$ con cubi di volume totale $\varepsilon/2^j$.
3. Un aperto non vuoto non ha misura nulla. Contiene un cubo chiuso $Q$ di volume $v > 0$. Un ricoprimento di $Q$ con cubi aperti di volume totale minore di $v$ ammette un sottoricoprimento finito, poiché $Q$ è compatto, e questo è impossibile per il contenuto di N2 (@def:content-zero).

Quindi il complementare di un insieme di misura nulla è denso. Un iperpiano $\{ x^n = c \}$ ha misura nulla, come unione numerabile di pezzi $[-k, k]^{n-1} \times \{ c \}$, ognuno contenuto in una scatola di volume $(2k)^{n-1} \delta$ per ogni $\delta > 0$.

La definizione su una varietà richiede una condizione in ogni carta. La proposizione seguente mostra che un solo atlante è sufficiente, poiché le applicazioni di transizione conservano gli insiemi di misura nulla.

::: proposition prop:pou-measure-zero-invariant (Le applicazioni di classe C¹ conservano la misura nulla)
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $F \colon U \to \mathbb{R}^n$ di classe $C^1$, e sia $A \subseteq U$ di misura nulla. Allora $F(A)$ ha misura nulla.
:::

::: proof
L'aperto $U$ è un'unione numerabile di cubi chiusi $K$ tali che un cubo chiuso leggermente più grande $K'$ con lo stesso centro stia anch'esso in $U$. Per il fatto 2 è sufficiente mostrare che $F(A \cap K)$ ha misura nulla per uno di questi $K$. Il cubo $K'$ è compatto e convesso, e la derivata $DF$ è continua su di esso, quindi $\lVert DF \rVert \le L$ su $K'$ per qualche $L$. Per la disuguaglianza del valore medio (@thm:mean-value-inequality), $\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per $\mathbf{x}, \mathbf{y} \in K'$.

Sia $\varepsilon > 0$ e ricopri $A \cap K$ con cubi chiusi $Q_j$ di volume totale minore di $\varepsilon$. Possiamo prendere ogni lato minore della distanza tra $K$ e il bordo di $K'$, ed eliminare i cubi che non incontrano $K$. Allora ogni $Q_j$ è contenuto in $K'$. Un cubo di lato $s$ ha diametro $\sqrt{n} \, s$, quindi la sua immagine è contenuta in una palla di raggio $L \sqrt{n} \, s$, e quindi in un cubo di lato $2L\sqrt{n} \, s$. Quindi $F(A \cap K)$ è ricoperto da cubi di volume totale minore di $(2L\sqrt{n})^n \varepsilon$. Poiché $\varepsilon$ è arbitrario, $F(A \cap K)$ ha misura nulla.
:::

::: lean prop:pou-measure-zero-invariant
:::

Sia $\mathcal{A}$ un atlante liscio di $M$, e supponi che $\varphi(A \cap U)$ abbia misura nulla per ogni carta di $\mathcal{A}$. Sia $(V, \psi)$ una qualsiasi carta liscia. Una quantità numerabile di carte $(U_i, \varphi_i)$ di $\mathcal{A}$ ricoprono $M$, perché $M$ è a base numerabile, e
$$ \psi(A \cap V) = \bigcup_i (\psi \circ \varphi_i^{-1}) \big( \varphi_i(A \cap U_i \cap V) \big) . $$
Ogni pezzo è l'immagine di un insieme di misura nulla con un'applicazione di transizione liscia, quindi ha misura nulla, e lo ha anche l'unione. Quindi la misura nulla in $M$ può essere verificata in un solo atlante, e un diffeomorfismo conserva gli insiemi di misura nulla. I tre fatti sopra valgono anche in $M$: in particolare, un insieme di misura nulla in $M$ ha complementare denso.

## L'immagine di una varietà di dimensione minore

::: proposition prop:pou-mini-sard (Immagini di varietà di dimensione inferiore) {lean="none: this library has sets of measure zero, but not this result"}
Sia $M$ una varietà liscia $m$-dimensionale e $N$ una varietà liscia $n$-dimensionale con $m < n$, e sia $F \colon M \to N$ liscia. Allora $F(M)$ ha misura nulla in $N$.
:::

::: proof
Supponi dapprima che $M = U$ sia aperto in $\mathbb{R}^m$ e $N = \mathbb{R}^n$. Definisci $G \colon U \times \mathbb{R}^{n - m} \to \mathbb{R}^n$ ponendo $G(\mathbf{x}, \mathbf{y}) = F(\mathbf{x})$. È liscia su un aperto di $\mathbb{R}^n$, e $F(U) = G(U \times \{ \mathbf{0} \})$. L'insieme $U \times \{ \mathbf{0} \}$ è contenuto in un iperpiano, quindi ha misura nulla, e la @prop:pou-measure-zero-invariant mostra che $F(U)$ ha misura nulla.

In generale, ricopri $M$ con una quantità numerabile di carte $(U_i, \varphi_i)$ tali che $F(U_i)$ sia contenuto nel dominio di una carta $(V_i, \psi_i)$ di $N$. Allora $\psi_i(F(U_i))$ è l'immagine di $\varphi_i(U_i)$ con il rappresentante locale $\psi_i \circ F \circ \varphi_i^{-1}$, che ha misura nulla per il primo caso. Poiché un solo atlante è sufficiente, $F(M)$ è un'unione numerabile di insiemi di misura nulla in $N$.
:::

Una curva liscia nel piano ha misura nulla, e così una superficie liscia in $\mathbb{R}^3$. La @fig:pou-mini-sard mostra i ricoprimenti della dimostrazione per una curva. La dimostrazione richiede un'applicazione liscia. Una curva continua può riempire un quadrato, come la curva di Peano, e la sua immagine non ha misura nulla.

::: figure fig:pou-mini-sard {fig=g4-pou-mini-sard width=1.0}
Una curva chiusa liscia nel piano, immagine di $S^1$, ricoperta da quadrati. (a) I quadrati di lato $1/4$ di una griglia che incontrano la curva. (b) I quadrati di lato $1/16$. L'area totale dei quadrati è indicata sotto ogni riquadro. È approssimativamente proporzionale al lato, quindi tende a $0$ al diminuire del lato.
:::

## Teorema di Sard

La dimostrazione del teorema di Sard usa una forma del teorema di Fubini per insiemi di misura nulla. Ce ne servono solo per insiemi compatti, dove ammette una dimostrazione breve.

::: lemma lem:pou-fubini (Fette di misura nulla)
Sia $K \subseteq \mathbb{R} \times \mathbb{R}^{n-1}$ compatto, e supponi che ogni fetta $K_t = \{ \mathbf{y} : (t, \mathbf{y}) \in K \}$ abbia misura nulla in $\mathbb{R}^{n-1}$. Allora $K$ ha misura nulla in $\mathbb{R}^n$.
:::

::: proof
Sia $K \subseteq [a, b] \times \mathbb{R}^{n-1}$ e $\varepsilon > 0$. Ogni fetta $K_t$ è compatta, quindi è ricoperta da una quantità numerabile di cubi aperti di volume totale minore di $\varepsilon$; sia $O_t$ la loro unione. Il compatto $K$ non incontra il chiuso $\{ t \} \times (\mathbb{R}^{n-1} \setminus O_t)$, quindi ha distanza positiva da esso. Quindi esiste un intervallo aperto $I_t \ni t$ con $K \cap (I_t \times \mathbb{R}^{n-1}) \subseteq I_t \times O_t$. Una quantità numerabile di $I_t$ ricopre $[a, b]$, e possiamo eliminare intervalli finché ogni punto di $[a, b]$ appartiene ad al più due di essi. Allora la loro lunghezza totale è al più $2(b - a + 2)$ se ognuno ha lunghezza al più $1$. Le scatole $I_t \times O_t$ ricoprono $K$ con volume totale minore di $2(b - a + 2)\varepsilon$.
:::

::: lean lem:pou-fubini
:::

::: theorem thm:pou-sard (Teorema di Sard) {lean="none: Mathlib has Sard's theorem only for maps of a vector space to itself"}
Siano $M$ e $N$ varietà lisce, e sia $F \colon M \to N$ liscia. Allora l'insieme dei valori critici di $F$ ha misura nulla in $N$.
:::

Questo è il **teorema di Sard**. Per il fatto 3, i valori regolari di $F$ sono densi in $N$. Un punto di $N$ fuori da $F(M)$ è un valore regolare, con controimmagine vuota. Se $\dim M < \dim N$, ogni punto di $M$ è critico, e il teorema afferma che $F(M)$ ha misura nulla, che è di nuovo la @prop:pou-mini-sard.

La dimostrazione che segue è quella di Milnor [@milnor1965]. Le carte la riducono a $\mathbb{R}^m$ e $\mathbb{R}^n$, come nella dimostrazione della @prop:pou-mini-sard. Sia quindi $U \subseteq \mathbb{R}^m$ aperto, $F \colon U \to \mathbb{R}^n$ liscia, e sia $C$ l'insieme dei punti critici di $F$. Dimostriamo che $F(C)$ ha misura nulla per induzione su $m$. Per $m = 0$ l'insieme $U$ ha al più un punto, e la sua immagine ha misura nulla quando $n \ge 1$. Quando $n = 0$ non ci sono punti critici. Sia quindi $m \ge 1$.

Per $k \ge 1$ sia $C_k$ l'insieme dei punti di $U$ dove tutte le derivate parziali di $F$ di ordine da $1$ a $k$ si annullano. Questi insiemi sono chiusi, e $C \supseteq C_1 \supseteq C_2 \supseteq \cdots$. La dimostrazione ha tre passi.

1. **$F(C \setminus C_1)$ ha misura nulla.** Se $n = 1$, allora $C = C_1$ e non c'è nulla da dimostrare. Sia $n \ge 2$ e $\mathbf{p} \in C \setminus C_1$. Qualche derivata parziale prima non è $0$ in $\mathbf{p}$; rinumeriamo in modo che $\partial F^1/\partial x^1(\mathbf{p}) \ne 0$. L'applicazione $\mathbf{x} \mapsto \big( F^1(\mathbf{x}), x^2, \dots, x^m \big)$ ha derivata invertibile in $\mathbf{p}$, quindi per il teorema della funzione inversa è un diffeomorfismo $\eta$ di un intorno $V$ di $\mathbf{p}$ su un aperto $V'$. L'applicazione $G = F \circ \eta^{-1}$ ha la forma $G(t, \mathbf{y}) = \big( t, G_t(\mathbf{y}) \big)$, quindi manda ogni iperpiano $\{ t \} \times \mathbb{R}^{m-1}$ in $\{ t \} \times \mathbb{R}^{n-1}$. La sua derivata ha la forma a blocchi
$$ DG(t, \mathbf{y}) = \begin{pmatrix} 1 & 0 \\ * & DG_t(\mathbf{y}) \end{pmatrix} , $$
quindi $(t, \mathbf{y})$ è critico per $G$ esattamente quando $\mathbf{y}$ è critico per $G_t$. Per induzione su $m$, i valori critici di ogni $G_t$ hanno misura nulla in $\mathbb{R}^{n-1}$. I punti critici di $G$ in $V'$ sono $\eta(C \cap V)$, e $F(C \cap V)$ è l'insieme delle loro immagini. Un chiuso in $V'$ è un'unione numerabile di compatti, quindi $F(C \cap V)$ è un'unione numerabile di compatti le cui fette hanno misura nulla. Per il @lem:pou-fubini ognuno di essi ha misura nulla. Una quantità numerabile di questi $V$ ricopre $C \setminus C_1$.
2. **$F(C_k \setminus C_{k+1})$ ha misura nulla per $k \ge 1$.** Sia $\mathbf{p} \in C_k \setminus C_{k+1}$. Qualche derivata parziale $w$ di ordine $k$ di qualche $F^i$ si annulla su $C_k$ e ha una derivata prima diversa da $0$ in $\mathbf{p}$, diciamo $\partial w/\partial x^1(\mathbf{p}) \ne 0$. Come nel passo 1, $\eta(\mathbf{x}) = \big( w(\mathbf{x}), x^2, \dots, x^m \big)$ è un diffeomorfismo di un intorno $V$ di $\mathbf{p}$, e manda $C_k \cap V$ nell'iperpiano $\{ 0 \} \times \mathbb{R}^{m-1}$. Sia $g$ la restrizione di $F \circ \eta^{-1}$ a questo iperpiano, un'applicazione liscia su un aperto di $\mathbb{R}^{m-1}$. Tutte le derivate parziali prime di $F \circ \eta^{-1}$ si annullano su $\eta(C_k \cap V)$, quindi questi punti sono critici per $g$. Per induzione, $g$ li manda in un insieme di misura nulla, e questo insieme è $F(C_k \cap V)$. Una quantità numerabile di questi $V$ ricopre $C_k \setminus C_{k+1}$.
3. **$F(C_k)$ ha misura nulla quando $kn \ge m$.** Sia $Q \subseteq U$ un cubo chiuso di lato $\delta$. Per la formula di Taylor (@thm:taylor-higher-order-rn) esiste una costante $c$ tale che $\lVert F(\mathbf{x} + \mathbf{h}) - F(\mathbf{x}) \rVert \le c \lVert \mathbf{h} \rVert^{k+1}$ per $\mathbf{x} \in C_k \cap Q$ e $\mathbf{x} + \mathbf{h} \in Q$. Dividi $Q$ in $r^m$ cubi di lato $\delta/r$. Un cubo piccolo che contiene un punto $\mathbf{x}$ di $C_k$ ha punti $\mathbf{x} + \mathbf{h}$ con $\lVert \mathbf{h} \rVert \le \sqrt{m} \, \delta/r$, quindi la sua immagine è contenuta in un cubo di lato $a/r^{k+1}$, con $a = 2c(\sqrt{m} \, \delta)^{k+1}$. Questi cubi sono al più $r^m$, quindi $F(C_k \cap Q)$ è ricoperto da cubi di volume totale al più $r^m a^n r^{-(k+1)n}$. Questo tende a $0$ per $r \to \infty$, poiché $(k + 1)n > m$.

Ora $C$ è l'unione di $C \setminus C_1$, degli insiemi $C_j \setminus C_{j+1}$ per $1 \le j < k$, e di $C_k$, con $k \ge m/n$. Ogni parte ha immagine di misura nulla, quindi $F(C)$ ha misura nulla. Questo dimostra il @thm:pou-sard.

Il passo 3 è l'unico punto in cui servono molte derivate. Sard dimostrò il teorema per applicazioni di classe $C^r$ con $r \ge \max(1, m - n + 1)$, con una dimostrazione più fine, e questa condizione è ottimale [@sard1942]. Whitney trovò una funzione $f \colon \mathbb{R}^2 \to \mathbb{R}$ di classe $C^1$ e un arco di punti critici di $f$ su cui $f$ non è costante [@whitney1935b]. I suoi valori critici riempiono un intervallo, che non ha misura nulla.

## L'altezza di un toro

Sia $T$ il toro di rotazione
$$ \mathbf{x}(u, v) = \big( (a + b \cos v) \cos u, \ (a + b \cos v) \sin u, \ b \sin v \big) , \qquad a > b > 0 , $$
messo in piedi di taglio, e sia $f(\mathbf{x}) = x^1$ la sua altezza. Le coppie di angoli $(u, v)$ vicino a ogni punto sono le coordinate di una carta liscia di $T$ (@ex:smf-torus), e in esse $f = (a + b \cos v) \cos u$. Le sue derivate parziali sono
$$ \frac{\partial f}{\partial u} = -(a + b \cos v) \sin u , \qquad \frac{\partial f}{\partial v} = -b \sin v \cos u . $$
Tutte e due si annullano solo quando $\sin u = 0$ e $\sin v = 0$. Quindi $f$ ha quattro punti critici, con $u, v \in \{ 0, \pi \}$, e quattro valori critici
$$ a + b , \qquad a - b , \qquad -(a - b) , \qquad -(a + b) . $$
Ogni altro valore $c$ è regolare, e $f^{-1}(c)$ è una $1$-varietà compatta: vuota per $\lvert c \rvert > a + b$, una circonferenza per $a - b < \lvert c \rvert < a + b$, e due circonferenze per $\lvert c \rvert < a - b$. La @fig:pou-sard disegna questi insiemi di livello. I valori critici sono le altezze in cui cambia la forma dell'insieme di livello.

::: figure fig:pou-sard {fig=g4-pou-sard width=1.0}
(a) Il toro con $a = 2$ e $b = 0.75$ in piedi di taglio, con gli insiemi di livello dell'altezza $f(\mathbf{x}) = x^1$. I quattro punti critici sono contrassegnati. (b) L'asse delle altezze con i quattro valori critici $\pm 2.75$ e $\pm 1.25$, e il numero di circonferenze nell'insieme di livello tra loro. I valori critici formano un insieme finito, di misura nulla, come afferma il @thm:pou-sard.
:::

::: check chk:pou-sard
1. Dimostra che un insieme numerabile in $\mathbb{R}^n$ ha misura nulla.
2. Trova i punti critici e i valori critici di $f(x) = x^3 - 3x$ su $\mathbb{R}$.
3. Sia $f \colon \mathbb{R} \to \mathbb{R}$ costante. Quali punti sono critici, e quali valori sono critici? Questo è coerente con il @thm:pou-sard?
:::
