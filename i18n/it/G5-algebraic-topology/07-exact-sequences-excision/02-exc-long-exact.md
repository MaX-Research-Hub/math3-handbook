---
title: La successione esatta lunga
source: content/G5-algebraic-topology/07-exact-sequences-excision/02-exc-long-exact.md
source_hash: "a2ce3d9f"
translator: agent
reviewed_by: ""
---

Una successione esatta breve di complessi di catene lega l'omologia dei tre complessi in un'unica successione esatta lunga. Applicata a uno spazio e a un suo sottospazio, dà l'omologia della coppia. Questa sezione costruisce la successione e dimostra il lemma dei cinque, che confronta due successioni di questo tipo.

## L'omomorfismo di connessione

Siano $A_\bullet$, $B_\bullet$ e $C_\bullet$ complessi di catene di gruppi abeliani (@def:shom-chain-complex), e siano $i \colon A_\bullet \to B_\bullet$ e $j \colon B_\bullet \to C_\bullet$ applicazioni di catene (@def:shom-chain-map). La successione $0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$ è *esatta breve* se $0 \to A_n \to B_n \to C_n \to 0$ è esatta per ogni $n$. Per un sottospazio $A$ di uno spazio $X$, le catene singolari di $A$ formano un sottocomplesso di quelle di $X$, e l'inclusione insieme all'applicazione quoziente danno una successione di questo tipo.

Sia $c \in C_n$ un ciclo. Con $c$ costruiamo un ciclo di $A_{n-1}$, muovendoci nel diagramma (@fig:exc-zigzag). Poiché $j$ è suriettiva, $c = j(b)$ per un qualche $b \in B_n$. Allora $j(\partial b) = \partial j(b) = \partial c = 0$, quindi $\partial b = i(a)$ per un qualche $a \in A_{n-1}$. Ora $i(\partial a) = \partial i(a) = \partial \partial b = 0$, e $i$ è iniettiva, quindi $\partial a = 0$. Definiamo
$$ \partial [c] = [a] \in H_{n-1}(A_\bullet) , \quad \text{dove } j(b) = c \text{ e } i(a) = \partial b . $$ {#eq:exc-connecting}

::: figure fig:exc-zigzag {fig=g5-exc-zigzag width=0.75}
L'omomorfismo di connessione. Tre colonne contengono i complessi $A_\bullet$, $B_\bullet$ e $C_\bullet$, con le applicazioni di bordo che scendono. Il cammino parte dal ciclo $c$ in $C_n$, torna indietro lungo $j$ fino a $b$, scende lungo $\partial$ fino a $\partial b$ in $B_{n-1}$, e torna indietro lungo $i$ fino ad $a$ in $A_{n-1}$.
:::

La classe $[a]$ non dipende dalle scelte. Una seconda controimmagine $b'$ di $c$ soddisfa $j(b' - b) = 0$, quindi $b' = b + i(a')$ per un qualche $a' \in A_n$. Allora $\partial b' = i(a + \partial a')$, e questo cambia $a$ solo per un bordo. Se sostituisci $c$ con $c + \partial c''$, scrivi $c'' = j(b'')$. Allora $b + \partial b''$ è una controimmagine di $c + \partial c''$ con lo stesso bordo $\partial b$. Quindi l'@eq:exc-connecting definisce un'applicazione $\partial \colon H_n(C_\bullet) \to H_{n-1}(A_\bullet)$. È un omomorfismo, poiché la somma di due insiemi di scelte è un insieme di scelte per la somma. È l'*omomorfismo di connessione* della successione.

::: theorem thm:exc-long-exact (Successione esatta lunga in omologia)
Sia $0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$ una successione esatta breve di complessi di catene.

1. La successione
$$ \cdots \to H_n(A_\bullet) \xrightarrow{i_*} H_n(B_\bullet) \xrightarrow{j_*} H_n(C_\bullet) \xrightarrow{\partial} H_{n-1}(A_\bullet) \xrightarrow{i_*} H_{n-1}(B_\bullet) \to \cdots $$
è esatta.
2. La successione è naturale. Sia $0 \to A'_\bullet \to B'_\bullet \to C'_\bullet \to 0$ una seconda successione esatta breve, e siano $\alpha$, $\beta$ e $\gamma$ applicazioni di catene dalla prima alla seconda successione con $\beta i = i' \alpha$ e $\gamma j = j' \beta$. Allora $\beta_* i_* = i'_* \alpha_*$, $\gamma_* j_* = j'_* \beta_*$ e $\alpha_* \partial = \partial' \gamma_*$.
:::

::: proof
Dimostriamo la parte 1. La parte 2 è @exr:exc-natural. In ognuno dei tre posti mostriamo che l'immagine è contenuta nel nucleo, e poi il viceversa.

In $H_n(B_\bullet)$: $j_* i_* = (j i)_* = 0$. Sia $b$ un ciclo con $j_* [b] = 0$, quindi $j(b) = \partial c'$ per un qualche $c' \in C_{n+1}$. Scrivi $c' = j(b')$. Allora $j(b - \partial b') = 0$, quindi $b - \partial b' = i(a)$ per un qualche $a$. Inoltre $i(\partial a) = \partial b = 0$, quindi $a$ è un ciclo, e $i_* [a] = [b]$.

In $H_n(C_\bullet)$: se $c = j(b)$ con $b$ ciclo, allora $\partial b = 0 = i(0)$, quindi $\partial [c] = 0$. Viceversa, sia $\partial [c] = 0$, con $b$ e $a$ come nell'@eq:exc-connecting e $a = \partial a'$. Allora $b - i(a')$ è un ciclo, poiché $\partial (b - i(a')) = i(a) - i(\partial a') = 0$. Va in $c$, quindi $[c] = j_* [b - i(a')]$.

In $H_{n-1}(A_\bullet)$: $i_* \partial [c] = [i(a)] = [\partial b] = 0$. Viceversa, sia $a$ un ciclo con $i(a) = \partial b$. Allora $c = j(b)$ è un ciclo, poiché $\partial c = j(i(a)) = 0$, e $\partial [c] = [a]$ per l'@eq:exc-connecting.
:::

La successione della parte 1 è la **successione esatta lunga in omologia** della successione esatta breve. La parte 2 afferma che un'applicazione tra successioni esatte brevi induce un'applicazione tra le successioni esatte lunghe in cui ogni quadrato commuta.

## Il lemma dei cinque

Per confrontare due successioni esatte lunghe collegate da applicazioni usiamo il lemma dei cinque. Siano
$$ A_1 \xrightarrow{\alpha_1} A_2 \xrightarrow{\alpha_2} A_3 \xrightarrow{\alpha_3} A_4 \xrightarrow{\alpha_4} A_5 , \qquad B_1 \xrightarrow{\beta_1} B_2 \xrightarrow{\beta_2} B_3 \xrightarrow{\beta_3} B_4 \xrightarrow{\beta_4} B_5 $$ {#eq:exc-five-rows}
successioni esatte di gruppi abeliani, e siano $f_k \colon A_k \to B_k$ omomorfismi con $f_{k+1} \alpha_k = \beta_k f_k$ per $k = 1, \dots, 4$.

::: proposition prop:exc-five-lemma (Il lemma dei cinque)
In questa situazione, se $f_1$ è suriettiva, $f_2$ e $f_4$ sono isomorfismi e $f_5$ è iniettiva, allora $f_3$ è un isomorfismo.
:::

::: proof
Iniettività: sia $x \in A_3$ con $f_3(x) = 0$. Allora $f_4(\alpha_3 x) = \beta_3 f_3(x) = 0$, quindi $\alpha_3 x = 0$, e $x = \alpha_2 y$ per un qualche $y \in A_2$. Ora $\beta_2 f_2(y) = f_3(x) = 0$, quindi $f_2(y) = \beta_1 z$ con $z \in B_1$, e $z = f_1(w)$ poiché $f_1$ è suriettiva. Allora $f_2(\alpha_1 w) = \beta_1 f_1(w) = f_2(y)$, quindi $y = \alpha_1 w$, poiché $f_2$ è iniettiva. Quindi $x = \alpha_2 \alpha_1 w = 0$.

Suriettività: sia $z \in B_3$. Poiché $f_4$ è suriettiva, $\beta_3 z = f_4(y)$ per un qualche $y \in A_4$. Allora $f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$, quindi $\alpha_4 y = 0$, e $y = \alpha_3 x$ per un qualche $x \in A_3$. Ora $\beta_3 (z - f_3(x)) = f_4(y) - f_4(\alpha_3 x) = 0$. Quindi $z - f_3(x) = \beta_2 u$ con $u \in B_2$, e $u = f_2(v)$ poiché $f_2$ è suriettiva. Allora $f_3(x + \alpha_2 v) = f_3(x) + \beta_2 f_2(v) = z$.
:::

La prima metà della dimostrazione usa solo che $f_1$ è suriettiva e che $f_2$ e $f_4$ sono iniettive. La seconda metà usa solo che $f_2$ e $f_4$ sono suriettive e che $f_5$ è iniettiva. Nella maggior parte delle applicazioni, tutte e quattro le applicazioni esterne sono isomorfismi.

## Omologia relativa

Sia $A$ un sottospazio di $X$. Il bordo di una catena singolare di $A$ è una catena di $A$, quindi $C_\bullet(A)$ è un sottocomplesso di $C_\bullet(X)$ (@def:shom-singular).

::: definition def:exc-relative (Omologia relativa) {lean="none: Mathlib has singular homology, but not relative homology"}
Per un sottospazio $A \subseteq X$, i gruppi quoziente $C_n(X, A) = C_n(X) / C_n(A)$, con le applicazioni di bordo indotte da $\partial$, formano un complesso di catene. I suoi gruppi di omologia $H_n(X, A)$ sono i **gruppi di omologia relativa** della coppia $(X, A)$.
:::

Il gruppo $C_n(X, A)$ è abeliano libero sui simplessi singolari la cui immagine non è contenuta in $A$. Una classe di $H_n(X, A)$ è data da una catena $z$ di $X$ con $\partial z$ in $A$, un *ciclo relativo*. La sua classe è $0$ quando $z = \partial w + a$ con $a$ una catena di $A$. Un'*applicazione di coppie* $f \colon (X, A) \to (Y, B)$ è un'applicazione $f \colon X \to Y$ con $f(A) \subseteq B$. La sua applicazione di catene $f_\#$ manda $C_\bullet(A)$ in $C_\bullet(B)$, quindi induce $f_* \colon H_n(X, A) \to H_n(Y, B)$. Se $F \colon X \times I \to Y$ è un'omotopia con $F(A \times I) \subseteq B$, allora l'operatore prisma della @prop:shom-prism manda le catene di $A$ in catene di $B$. Quindi $F_0$ e $F_1$ inducono applicazioni di catene omotope tra i complessi quoziente, e la stessa applicazione su $H_n(X, A)$ per la @prop:shom-chain-homotopy.

::: proposition prop:exc-pair-sequence (Le successioni di una coppia e di una terna) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $A \subseteq X$, con inclusione $i \colon A \to X$ e applicazione di catene quoziente $j$.

1. La successione $\cdots \to H_n(A) \xrightarrow{i_*} H_n(X) \xrightarrow{j_*} H_n(X, A) \xrightarrow{\partial} H_{n-1}(A) \to \cdots \to H_0(X, A) \to 0$ è esatta, e $\partial [z] = [\partial z]$ per un ciclo relativo $z$.
2. Se $A$ non è vuoto, lo stesso vale con $\tilde{H}_n(A)$ e $\tilde{H}_n(X)$ al posto di $H_n(A)$ e $H_n(X)$.
3. Per sottospazi $B \subseteq A \subseteq X$ la successione $\cdots \to H_n(A, B) \to H_n(X, B) \to H_n(X, A) \to H_{n-1}(A, B) \to \cdots$ della terna, con applicazioni indotte dalle inclusioni, è esatta.
4. Le applicazioni di coppie e di terne inducono applicazioni tra queste successioni in cui ogni quadrato commuta.
:::

::: proof
1. Applica il @thm:exc-long-exact a $0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$. Un ciclo relativo $z$ è una controimmagine della sua classe, e $\partial z$ sta in $C_{n-1}(A)$, quindi l'@eq:exc-connecting dà $\partial [z] = [\partial z]$. La successione termina con $H_0(X, A) \to 0$, poiché $C_{-1}(A) = 0$.
2. Usa i complessi aumentati della @def:shom-reduced, con $\mathbb{Z}$ in grado $-1$ sia per $A$ sia per $X$. L'aumentazione di $X$ si restringe a quella di $A$, quindi il complesso quoziente è di nuovo $C_\bullet(X, A)$, con $0$ in grado $-1$.
3. Le successioni $0 \to C_n(A) / C_n(B) \to C_n(X) / C_n(B) \to C_n(X) / C_n(A) \to 0$ sono esatte, per il terzo teorema di isomorfismo.
4. Questa è la parte 2 del @thm:exc-long-exact.
:::

L'applicazione di connessione della parte 1 manda un ciclo relativo nel suo bordo, un ciclo di $A$. Le successioni della parte 1 e della parte 2 sono le *successioni esatte lunghe della coppia*. Tre casi mostrano come funzionano.

1. Per un punto $x_0 \in X$, la parte 2 e $\tilde{H}_n(x_0) = 0$ (@thm:shom-point) danno $H_n(X, x_0) \cong \tilde{H}_n(X)$ per ogni $n$.
2. Se l'inclusione $A \to X$ è un'equivalenza omotopica, ogni $i_*$ è un isomorfismo, per il @thm:shom-homotopy-invariance. Poiché $i_*$ è suriettiva, $j_* = 0$, quindi $\partial$ è iniettiva. Poiché $i_*$ è iniettiva, $\partial = 0$. Quindi $H_n(X, A) = 0$ per ogni $n$.
3. Sia $I = [0, 1]$ e $\partial I = \{ 0, 1 \}$. La parte 2 dà la successione esatta $0 = \tilde{H}_1(I) \to H_1(I, \partial I) \to \tilde{H}_0(\partial I) \to \tilde{H}_0(I) = 0$. Il gruppo $\tilde{H}_0(\partial I) \cong \mathbb{Z}$ è generato da $[1] - [0]$. L'identità di $I = \Delta^1$ è un ciclo relativo con questo bordo, quindi la sua classe genera $H_1(I, \partial I) \cong \mathbb{Z}$. Gli altri gruppi $H_n(I, \partial I)$ sono $0$.

La successione distingue anche una corona circolare da un nastro di Möbius. Sia $M$ il nastro di Möbius e $\partial M$ il suo bordo. Nel quadrato dell'@ex:htpy-mobius, $\partial M$ è l'immagine dei lati $y = \pm 1$. La retrazione sulla linea centrale manda questi lati sulla circonferenza centrale, e la percorre due volte. Quindi $i_* \colon H_1(\partial M) \to H_1(M)$ è la moltiplicazione per $2$ su $\mathbb{Z}$ (@ex:htpy-mobius, @thm:shom-hurewicz). Tutti e due gli spazi sono connessi per archi, quindi la successione ridotta diventa
$$ 0 \to H_2(M, \partial M) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(M, \partial M) \to 0 , $$
e $H_2(M, \partial M) = 0$, $H_1(M, \partial M) \cong \mathbb{Z}/2$. Per la corona circolare $N = S^1 \times I$ con le sue due circonferenze di bordo, ogni circonferenza va nel generatore di $H_1(N)$. Qui $H_1(\partial N) \cong \mathbb{Z}^2$ va in $\mathbb{Z}$ con $(s, t) \mapsto s + t$, e la stessa successione dà $H_2(N, \partial N) \cong \mathbb{Z}$, generato da una classe il cui bordo è la differenza delle due circonferenze. Il Capitolo 11 interpreta questa differenza come orientabilità.

::: check chk:exc-long-exact
1. Sia $0 \to A_\bullet \to B_\bullet \to C_\bullet \to 0$ esatta breve, con $H_n(A_\bullet) = 0$ per ogni $n$. Dimostra che $j_* \colon H_n(B_\bullet) \to H_n(C_\bullet)$ è un isomorfismo per ogni $n$.
2. Calcola $H_n(X, \varnothing)$.
3. Sia $X$ connesso per archi e $A \subseteq X$ non vuoto. Dimostra che $H_0(X, A) = 0$.
:::
