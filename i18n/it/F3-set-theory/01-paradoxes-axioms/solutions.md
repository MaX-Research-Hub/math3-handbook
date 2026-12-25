---
title: Soluzioni
source: content/F3-set-theory/01-paradoxes-axioms/solutions.md
source_hash: "c7ec2dfe"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:zfc-russell
1. Tutti e tre. Il numero $1$ non è elemento di sé stesso, $\{1\} \notin \{1\}$ poiché $\{1\} \ne 1$, e $\{\{1\}\} \notin \{\{1\}\}$ poiché $\{\{1\}\} \ne \{1\}$. Quindi l'insieme è $A$ stesso. Non è un elemento di $A$: ha tre elementi, mentre $\{1\}$ e $\{\{1\}\}$ ne hanno uno.
2. Il barbiere fa la parte di $r$, e «$y$ rade $x$» fa la parte di $x \in y$.
3. L'applicazione manda ogni $x$ in $x$, quindi l'insieme diagonale $\{x \in U : x \notin f(x)\}$ è $\{x \in U : x \notin x\}$. Ogni insieme è in $U$, quindi questo è $\{x : x \notin x\} = R$.
:::

::: answer chk:zfc-language
1. $\neg \exists z \, (z \in x \wedge z \in y)$.
2. $\exists y \, \bigl( y \in x \wedge \forall z \, (z \in x \to z = y) \bigr)$.
3. È una classe, poiché $x \in x$ è una formula con una variabile libera. Per la fondazione nessun insieme soddisfa $x \in x$ (@thm:zfc-no-self-member), quindi la classe non ha elementi ed è l'insieme $\emptyset$.
:::

::: answer chk:zfc-separation
1. Per ogni $z$: $z \in \{a, a\}$ se e solo se $z = a$ oppure $z = a$, se e solo se $z = a$, se e solo se $z \in \{a\}$. Per l'estensionalità i due insiemi sono uguali.
2. $A \setminus (A \setminus B) = \{x \in A : x \notin A \setminus B\}$. Per $x \in A$, la condizione $x \notin A \setminus B$ dice che $x \notin A$ oppure $x \in B$, il che qui significa $x \in B$. Quindi l'insieme è $\{x \in A : x \in B\} = A \cap B$.
3. $\bigcap \mathcal{F} = \{3\}$.
:::

::: answer chk:zfc-pairing-union
1. $\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\} = \{\emptyset, \{\emptyset\}\}$, e $\bigcup \bigcup \{\{\{\emptyset\}\}\} = \bigcup \{\{\emptyset\}\} = \{\emptyset\}$.
2. Se $x \in \bigcup \mathcal{P}(A)$, allora $x \in B$ per un certo $B \subseteq A$, quindi $x \in A$. Se $x \in A$, allora $x \in A$ e $A \in \mathcal{P}(A)$, quindi $x \in \bigcup \mathcal{P}(A)$.
3. La coppia dà $\{a, b\}$ e $\{c\} = \{c, c\}$, e di nuovo la coppia dà $\{\{a, b\}, \{c\}\}$, e l'unione dà $\{a, b\} \cup \{c\} = \{a, b, c\}$. L'estensionalità rende il risultato unico.
:::

::: answer chk:zfc-infinity-replacement
1. $S(S(S(\emptyset))) = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. Ha tre elementi.
2. No. Contiene $\{\emptyset\}$, ma non $S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$, che è l'insieme stesso.
3. $F[\{\emptyset, \{\emptyset\}\}] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$. La coppia dà $\{\emptyset\}$ e $\{\{\emptyset\}\}$, e usandola di nuovo si ottiene l'immagine. Il rimpiazzamento non è necessario qui, poiché l'immagine di un insieme finito che si può scrivere come elenco si ottiene per coppia e unione.
:::

::: answer chk:zfc-foundation-choice
1. Solo $\emptyset$. Ciascuno degli altri tre elementi contiene $\emptyset$ o $\{\emptyset\}$, ed entrambi sono elementi dell'insieme.
2. Se $\{a, \{a\}\} = a$, allora $a \in \{a, \{a\}\} = a$, cosa che il @thm:zfc-no-self-member vieta.
3. Sia $f(X)$ l'elemento minimo di $X$ nell'ordine dei numeri naturali. Ogni sottoinsieme non vuoto di $\omega$ ha un elemento minimo (Capitolo 2), quindi $f$ è definita da una formula, e la separazione in $\mathcal{P}(\omega) \times \omega$ la dà come insieme.
:::

::: answer chk:zfc-hereditarily-finite
1. $6 = 2^1 + 2^2$, quindi $d(6) = \{d(1), d(2)\} = \{\{\emptyset\}, \{\{\emptyset\}\}\}$. $9 = 2^0 + 2^3$, quindi $d(9) = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$. Il codice di $\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ è $2^1 + 2^3 = 10$.
2. $11 = 2^0 + 2^1 + 2^3$, quindi gli elementi hanno i codici $0$, $1$ e $3$. La loro unione è $\emptyset \cup \{\emptyset\} \cup \{\emptyset, \{\emptyset\}\} = \{\emptyset, \{\emptyset\}\}$, con codice $3$.
3. Ogni insieme ereditariamente finito è finito, e $\omega$ è infinito (@exr:zfc-successors-differ).
:::

::: answer chk:zfc-lean
1. `ZFSet.mem_sep`. Il suo argomento `p` varia su tutte le proprietà di tipo `ZFSet → Prop`, e Lean può quantificare su di esse, quindi un solo teorema copre ogni formula.
2. Il successore $S(n) = n \cup \{n\}$: l'insieme `n` con l'elemento `n` aggiunto.
3. Usa `hU : r ∈ U` e l'ipotesi del caso `h : r ∉ r`, che insieme dicono che `r` è in `U` e soddisfa $x \notin x$.
:::

## Esercizi

::: solution exr:zfc-union-power
1. $\bigcup A = \{\emptyset, \{\emptyset\}\}$, $\bigcup B = \{\emptyset, \{\emptyset\}\}$ e $\bigcup \bigcup B = \{\emptyset\}$. Unione, applicata una o due volte.
2. $A \cap B = \{\{\emptyset\}\}$ e $A \setminus B = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$, per separazione. $A \cup B = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\{\emptyset\}\}\}$, per coppia e unione.
3. $\mathcal{P}(B) = \{\emptyset, \{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}, B\}$ e $\mathcal{P}(\bigcup B) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$, per l'insieme delle parti.
:::

::: solution exr:zfc-which-sets
1. Un insieme: è $\mathcal{P}(\omega)$, per infinito e insieme delle parti.
2. Una classe propria: è $\mathbf{V}$ (@thm:zfc-no-universal-set).
3. Un insieme, per separazione da $\omega$. È uguale a $\omega$, per la fondazione.
4. Una classe propria. Se fosse un insieme $B$, allora per ogni insieme $y$ l'insieme $\{\emptyset, y\}$ sarebbe in $B$, quindi $y \in \bigcup B$, e $\bigcup B$ conterrebbe tutti gli insiemi.
5. Un insieme: è $\bigcup \{a, b\} = a \cup b$, per coppia e unione.
:::

::: solution exr:zfc-formulas
1. $\forall z \, (z \in x \to z \in y)$.
2. $\forall w \, (w \in z \leftrightarrow w = x \vee w = y)$.
3. $\forall w \, \bigl( w \in z \leftrightarrow \exists u \, (u \in x \wedge w \in u) \bigr)$.
4. $\forall w \, \bigl( w \in z \leftrightarrow \forall u \, (u \in w \to u \in x) \bigr)$.
:::

::: solution exr:zfc-codes-small
1. $2^1 + 2^2 = 6$, $2^0 + 2^1 + 2^2 = 7$ e $2^3 = 8$.
2. $20 = 2^2 + 2^4$ e $d(4) = \{d(2)\}$, quindi $d(20) = \{\{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}\}$. $100 = 2^2 + 2^5 + 2^6$, quindi $d(100) = \{\{\{\emptyset\}\}, \{\emptyset, \{\{\emptyset\}\}\}, \{\{\emptyset\}, \{\{\emptyset\}\}\}\}$.
3. I codici con esattamente due bit a 1: $3, 5, 6, 9, 10, 12$.
:::

::: solution exr:zfc-no-universal
1. Se $r_A \in A$, allora $r_A \in r_A$ esattamente quando $r_A \notin r_A$, per la definizione di $r_A$. Questa è una contraddizione, quindi $r_A \notin A$.
2. $r_A \subseteq A$, quindi $r_A \in \mathcal{P}(A)$, e $r_A \notin A$ per il punto 1.
3. Se $U$ contenesse ogni insieme, allora $\mathcal{P}(U) \subseteq U$, cosa che il punto 2 vieta.
:::

::: solution exr:zfc-separation-replacement
1. Prendi $a = \{\emptyset\}$ e $\psi(x, y) = (x \ne \emptyset \wedge y = x) \vee (x = \emptyset \wedge y = \{\emptyset\})$. Allora $F(\emptyset) = \{\emptyset\}$, $F(\{\emptyset\}) = \{\emptyset\}$ e $F(\{\{\emptyset\}\}) = \{\{\emptyset\}\}$, quindi $F[A] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$, che è $\{x \in A : x \ne \emptyset\}$.
2. Il valore per gli $x$ che non soddisfano $\varphi$ rientra nell'immagine. Se fosse $\emptyset$ e $\emptyset$ non soddisfacesse $\varphi$, oppure $\emptyset \notin A$, l'immagine conterrebbe un elemento che l'insieme separato non ha.
3. Fissa $a \in A \setminus B$, e sia $\psi(x, y) = (x \notin B \wedge y = x) \vee (x \in B \wedge y = a)$. La sua immagine su $A$ è $A \setminus B$.
:::

::: solution exr:zfc-pairing-replacement
1. L'unico sottoinsieme di $\emptyset$ è $\emptyset$. I sottoinsiemi di $\{\emptyset\}$ sono $\emptyset$ e $\{\emptyset\}$. L'estensionalità mostra che gli insiemi elencati hanno esattamente questi elementi.
2. Sia $\psi(x, y) = (y = a)$. Su $\{\emptyset\}$ ha l'unico valore $a$, quindi l'immagine $\{a\}$ è un insieme.
3. L'immagine è $\{a\}$: entrambi gli elementi di $\{\emptyset, \{\emptyset\}\}$ vanno in $a$.
4. La dimostrazione ha bisogno di un insieme per iniziare. La separazione da un qualsiasi insieme $A$ dà poi $\emptyset = \{x \in A : x \ne x\}$, e l'assioma dell'infinito dà un insieme di questo tipo $A$.
:::

::: solution exr:zfc-no-loops
1. L'insieme $\{a, b, c\}$ è non vuoto. Il suo elemento $a$ lo interseca in $c$, $b$ lo interseca in $a$, e $c$ lo interseca in $b$. Quindi non ha un elemento $\in$-minimale, cosa che la fondazione vieta.
2. Lo stesso ragionamento si applica a $\{a_1, \dots, a_n\}$: ogni $a_i$ contiene $a_{i-1}$, e $a_1$ contiene $a_n$.
3. Se $x = \{x\}$, allora $x \in x$. Se $x = \{\{x\}\}$, allora $x \in \{x\} \in x$, un ciclo di lunghezza 2.
:::

::: solution exr:zfc-intersection
1. $x \in \bigcap \{A, B\}$ se e solo se $x \in y$ per $y = A$ e per $y = B$, se e solo se $x \in A \cap B$.
2. Se $x \in \bigcap \mathcal{F}$, allora $x \in y$ per ogni $y \in \mathcal{F}$, in particolare per $y = X$. Se $\mathcal{F}$ è non vuoto, scegli $X \in \mathcal{F}$; allora $\bigcap \mathcal{F} \subseteq X \subseteq \bigcup \mathcal{F}$.
3. Per $\mathcal{F} = \emptyset$ la condizione $y \in \mathcal{F}$ non è mai soddisfatta, quindi ogni $x$ soddisfa la formula. La classe è $\mathbf{V}$, che non è un insieme.
:::

::: solution exr:zfc-hf-power-code
1. Per il @thm:zfc-ackermann i bit a 1 di $c(y)$ sono i codici degli elementi di $y$, e quelli di $n$ sono i codici degli elementi di $x$. Quindi $y \subseteq x$ esattamente quando ogni bit a 1 di $c(y)$ è un bit a 1 di $n$.
2. Gli elementi di $\mathcal{P}(x)$ sono i sottoinsiemi $y$ di $x$, e $c(y)$ varia sulle sottomaschere di $n$. La formula per $c$ dà la somma.
3. Le sottomaschere di $3$ sono $0, 1, 2, 3$, quindi $c(\mathcal{P}(d(3))) = 1 + 2 + 4 + 8 = 15$, il codice di $H_3 = \mathcal{P}(H_2)$. Le sottomaschere di $5$ sono $0, 1, 4, 5$, quindi $c(\mathcal{P}(d(5))) = 1 + 2 + 16 + 32 = 51$.
:::

::: solution exr:zfc-rank-codes
1. $d(n)$ è transitivo quando ogni elemento $d(i)$, per $i$ bit a 1 di $n$, è un sottoinsieme di $d(n)$. Per l'@exr:zfc-hf-power-code questo significa che $i$ è una sottomaschera di $n$.
2. Con il criterio del punto 1, `i &^ n == 0` per ogni bit a 1 `i` di `n`, i codici sono $0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$.
3. $H_4$ ha 6 insiemi transitivi, con codici $0, 1, 3, 7, 11, 15$. $H_5$ ha 4131 insiemi transitivi.
:::

::: solution exr:zfc-singletons-proper
1. Per ogni insieme $y$, l'insieme $\{y\}$ è in $\mathbf{S}$, quindi $y \in \bigcup \mathbf{S}$.
2. Un insieme che contiene ogni insieme non esiste (@thm:zfc-no-universal-set), quindi $\mathbf{S}$ non è un insieme.
3. Per $y \ne \emptyset$ l'insieme $\{\emptyset, y\}$ ha due elementi e contiene $y$, e $\emptyset \in \{\emptyset, \{\emptyset\}\}$. Quindi l'unione della classe conterrebbe ogni insieme.
:::

::: solution exr:zfc-successors-differ
1. Per $n = 0$ l'insieme $s_0 = \emptyset$ non ha elementi. Supponi la tesi per ogni $k \le n$. Allora $s_{n+1} = \{s_0, \dots, s_{n-1}\} \cup \{s_n\} = \{s_0, \dots, s_n\}$. Ha $n + 1$ elementi se $s_n \ne s_k$ per ogni $k < n$, e questo vale poiché $s_k$ ha $k$ elementi e $s_n$ ne ha $n$.
2. Se $m \ne n$, allora $s_m$ e $s_n$ hanno numeri diversi di elementi.
3. Un insieme induttivo contiene ogni $s_n$, e questi sono tutti diversi, quindi ha un sottoinsieme in biiezione con $\mathbb{N}$.
:::

::: solution exr:zfc-hf-finite
1. Sia $x \in H_n$. Lungo una catena $x = y_0 \ni y_1 \ni \dots$, l'insieme $y_k$ è in $H_{n-k}$ per il @lem:zfc-stages, quindi ogni $y_k$ è in qualche $H_m$ ed è finito.
2. Sia $x$ ereditariamente finito nel secondo senso, e supponi che $Y = \{y \in T(x) : y \notin \mathrm{HF}\}$ sia non vuoto. Per la fondazione ha un elemento $y$ con $y \cap Y = \emptyset$. Ogni elemento di $y$ è in $T(x)$ e non in $Y$, quindi è in $\mathrm{HF}$. L'insieme $y$ è finito, poiché si trova su una catena da $x$. Quindi $y$ è un sottoinsieme finito di $\mathrm{HF}$, e $y \in \mathrm{HF}$ come nella dimostrazione del @thm:zfc-hf-model. Questo contraddice $y \in Y$. Quindi $Y$ è vuoto, e $x \in T(x)$ è in $\mathrm{HF}$.
3. La fondazione dà l'elemento $y$. Senza di esso, un insieme $x$ con $x = \{x\}$ ha $T(x) = \{x\}$, e tutte le catene da $x$ passano per insiemi finiti, ma $x$ non è in nessun $H_n$.
:::

::: solution exr:zfc-hf-arith
1. I bit a 1 di $c(x \cup y)$ sono i codici degli elementi di $x$ o di $y$, i bit a 1 di $m$ o di $n$. Lo stesso ragionamento con «e» dà l'intersezione.
2. $\{x, y\}$ ha gli elementi con codici $m$ e $n$, quindi il suo codice ha questi due bit a 1, e uno solo quando $m = n$. L'unione $\bigcup x$ è l'unione degli elementi di $x$, quindi il punto 1 si applica a ciascuno di essi.
3. $S(x) = x \cup \{x\}$, quindi $c(S(x)) = m \mathbin{|} 2^m$. Il bit $m$ di $m$ è 0, poiché $m < 2^m$, quindi l'or è una somma. Questo è il fatto $x \notin x$.
4. $c(S(d(3))) = 3 + 8 = 11$, e $c(\bigcup d(11)) = 0 \mathbin{|} 1 \mathbin{|} 3 = 3$.
:::

::: solution exr:zfc-hf-foundation
1. $n \ge 1$, poiché $H_0$ è vuoto. L'insieme $y$ è in $H_n = \mathcal{P}(H_{n-1})$, quindi $y \subseteq H_{n-1}$. Se $z \in y \cap x$, allora $z \in x \cap H_{n-1}$, il che contraddice la scelta di $n$.
2. La dimostrazione usa solo gli stadi, il @lem:zfc-stages e il principio del minimo su $\mathbb{N}$. Non usa la fondazione per insiemi esterni a $\mathrm{HF}$.
3. Se $x_0 \in H_n$, allora $x_k \in H_{n-k}$ per il @lem:zfc-stages, quindi $x_n \in H_0 = \emptyset$, il che è falso. Quindi ogni tale successione si interrompe dopo al più $n$ passi.
:::

::: solution exr:zfc-fraenkel
1. Per induzione. $W_0 = \omega$ è transitivo, poiché ogni numero naturale è l'insieme dei minori (Capitolo 2). Se $W_n$ è transitivo e $y \in W_{n+1}$, allora $y \in W_n$ oppure $y \in \mathcal{P}(W_n)$. In entrambi i casi $y \subseteq W_n \subseteq W_{n+1}$.
2. $\omega \subseteq W_0$, quindi $\omega \in W_1$. Sia $a \in W_m$, $b \in W_n$ e $x \in W_n$, con $n \ge m$. Allora $\{a, b\} \subseteq W_n$, quindi $\{a, b\} \in W_{n+1}$. Ogni elemento di $\bigcup x$ è in $W_n$ usando il punto 1 due volte, quindi $\bigcup x \in W_{n+1}$. Ogni sottoinsieme di $x$ è un sottoinsieme di $W_n$, quindi è in $W_{n+1}$. Allora $\mathcal{P}(x) \subseteq W_{n+1}$, e $\mathcal{P}(x) \in W_{n+2}$.
3. $\omega \notin \omega$. Supponi $\mathcal{P}^n(\omega) \notin W_n$, e che $\mathcal{P}^{n+1}(\omega) \in W_{n+1}$. In entrambi i casi della definizione, $\mathcal{P}^{n+1}(\omega) \subseteq W_n$ per il punto 1. Allora $\mathcal{P}^n(\omega) \in W_n$, una contraddizione.
4. Se l'insieme fosse in $W_n$, sarebbe un sottoinsieme di $W_n$ per il punto 1, e $\mathcal{P}^n(\omega) \in W_n$ contraddirebbe il punto 3. Poiché ogni $\mathcal{P}^n(\omega)$ è in $\mathbf{M}$, l'immagine di $\omega$ sotto $n \mapsto \mathcal{P}^n(\omega)$ manca da $\mathbf{M}$.
:::

::: solution exr:zfc-mirimanoff
1. Una catena da un elemento $y$ di $x$ si estende alla catena $x \ni y \ni \dots$, quindi è finita. Una catena $x \ni x_1 \ni \dots$ da un insieme i cui elementi sono ordinari continua come una catena da $x_1$, che è finita.
2. Gli elementi di $\Omega$ sono ordinari, quindi $\Omega$ è ordinario per il punto 1, e $\Omega \in \Omega$. Allora $\Omega \ni \Omega \ni \Omega \ni \dots$ è una catena infinita, quindi $\Omega$ non è ordinario. Questa è una contraddizione.
3. Una catena infinita $x_0 \ni x_1 \ni \dots$ dà l'insieme $\{x_0, x_1, \dots\}$, per rimpiazzamento su $\omega$, e non ha un elemento $\in$-minimale. Quindi per la fondazione ogni insieme è ordinario, e il punto 2 dimostra di nuovo il @thm:zfc-no-universal-set.
:::
