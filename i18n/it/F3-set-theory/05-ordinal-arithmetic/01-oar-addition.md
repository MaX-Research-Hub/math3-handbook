---
title: Addizione
source: content/F3-set-theory/05-ordinal-arithmetic/01-oar-addition.md
source_hash: "5448b9dc"
translator: agent
reviewed_by: ""
---

Per i numeri naturali, $m + n$ è il risultato di contare $n$ passi in più dopo $m$. La stessa idea funziona per gli ordinali, se un passo limite prende l'estremo superiore dei passi che lo precedono. Questa sezione dà la definizione per ricorsione, mostra che una somma è il tipo d'ordine di un buon ordinamento posto dopo un altro, e dimostra le leggi dell'addizione.

## La definizione

Fissa un ordinale $\alpha$. Il successore $\beta + 1 = \beta \cup \{\beta\}$ del Capitolo 3 è il primo passo del conteggio. Per aggiungere $\beta$ a $\alpha$, prendi $\beta$ passi dopo $\alpha$.

::: definition def:oar-addition (Addizione tra ordinali)
Per ordinali $\alpha$ e $\beta$, la somma $\alpha + \beta$ è definita per ricorsione su $\beta$:

1. $\alpha + 0 = \alpha$;
2. $\alpha + (\beta + 1) = (\alpha + \beta) + 1$;
3. $\alpha + \lambda = \sup \{\alpha + \beta : \beta < \lambda\}$ per un ordinale limite $\lambda$.

Questa operazione è l'**addizione tra ordinali**.
:::

::: lean def:oar-addition
:::

I tre casi sono i casi della @prop:wo-three-kinds, e il teorema di ricorsione del Capitolo 4, il @thm:tfr-recursion, dà un'unica funzione di classe $\beta \mapsto \alpha + \beta$ per ogni $\alpha$. Nel caso 3 l'insieme $\{\alpha + \beta : \beta < \lambda\}$ esiste per rimpiazzamento, e il suo estremo superiore è la sua unione, per la @prop:wo-sup. Il caso 2 con $\beta = 0$ dà $\alpha + 1 = \alpha \cup \{\alpha\}$, quindi la nuova notazione coincide con quella vecchia.

Per i numeri naturali, i casi 1 e 2 sono la ricorsione di F1, nel Capitolo 11, quindi $m + n$ è la somma usuale. Il caso 3 è nuovo. Dà

$$
1 + \omega = \sup \{1 + n : n < \omega\} = \sup \{1, 2, 3, \dots\} = \omega.
$$

Ma $\omega + 1$ è il successore di $\omega$, ed è più grande di $\omega$. Quindi $1 + \omega \ne \omega + 1$, e l'addizione non è commutativa.

## Somme come tipi d'ordine

La ricorsione è utile per le dimostrazioni per induzione, ma nasconde l'aspetto di una somma. Il tipo d'ordine dà un'immagine.

::: definition def:oar-ordered-sum (Somma ordinata)
Siano $(A, <_A)$ e $(B, <_B)$ ordini lineari. La loro *somma ordinata* $A \oplus B$ è l'insieme $(\{0\} \times A) \cup (\{1\} \times B)$, ordinato in modo che ogni elemento della prima parte venga prima di ogni elemento della seconda parte, e ogni parte conservi il proprio ordine.
:::

::: lean def:oar-ordered-sum
:::

Puoi pensare a $A \oplus B$ come a una copia di $A$ seguita da una copia di $B$. Le etichette 0 e 1 rendono le due copie disgiunte, anche quando $A$ e $B$ hanno elementi in comune. Se $A$ e $B$ sono buoni ordinamenti, allora lo è anche $A \oplus B$. Un sottoinsieme non vuoto incontra la prima parte oppure no, e il suo elemento minimo è l'elemento minimo della sua parte in $A$, oppure in $B$.

Servono prima due lemmi sui tipi. Entrambi usano i fatti della @sec:wo-segments.

::: lemma lem:oar-embed (Le immersioni non abbassano il tipo)
Siano $A$ e $B$ buoni ordinamenti, e sia $f : A \to B$ crescente. Allora $\operatorname{type}(A) \le \operatorname{type}(B)$.
:::

::: proof
Se non fosse così, si avrebbe $\operatorname{type}(B) < \operatorname{type}(A)$, e per il @thm:wo-comparison esiste un isomorfismo $g$ di $B$ su un segmento $A_a$. L'applicazione $g \circ f : A \to A$ è crescente, quindi $g(f(a)) \ge a$ per il @lem:wo-increasing. Ma $g(f(a)) \in A_a$, quindi $g(f(a)) < a$. Questa è una contraddizione.
:::

::: lean lem:oar-embed
:::

::: lemma lem:oar-union (Unioni di segmenti)
Sia $W$ un buon ordinamento, e sia $S$ un insieme non vuoto di segmenti iniziali di $W$ la cui unione è $W$. Allora $\operatorname{type}(W) = \sup \{\operatorname{type}(I) : I \in S\}$.
:::

::: proof
Sia $\gamma$ l'estremo superiore. Ogni $I \in S$ è un sottoinsieme di $W$, quindi $\operatorname{type}(I) \le \operatorname{type}(W)$ per il @lem:oar-embed, e $\gamma \le \operatorname{type}(W)$. Per l'altro verso, sia $f_I$ l'isomorfismo di $I$ sul suo tipo. Se $I \subseteq J$, allora $f_J$ ristretta a $I$ è un isomorfismo di $I$ su un segmento iniziale di $\operatorname{type}(J)$, che è un ordinale per la @prop:wo-ordinal-elements. Quindi coincide con $f_I$, per la @prop:wo-iso-unique. Le applicazioni $f_I$ coincidono dunque dove due di esse sono definite, e la loro unione è un'applicazione crescente $f$ di $W$ in $\gamma$. Per il @lem:oar-embed, $\operatorname{type}(W) \le \gamma$.
:::

::: lean lem:oar-union
:::

::: proposition prop:oar-add-type (Somma come tipo d'ordine)
Per buoni ordinamenti $A$ e $B$,

$$
\operatorname{type}(A \oplus B) = \operatorname{type}(A) + \operatorname{type}(B).
$$ {#eq:oar-add-type}
:::

::: proof
Il tipo di un buon ordinamento non cambia per isomorfismo, e $A \oplus B$ cambia solo per un isomorfismo quando $A$ e $B$ cambiano per un isomorfismo. Quindi basta dimostrare che $\operatorname{type}(\alpha \oplus \beta) = \alpha + \beta$ per ordinali $\alpha$ e $\beta$. Usiamo l'induzione su $\beta$, il @thm:tfr-induction.

1. Per $\beta = 0$, l'ordine $\alpha \oplus 0$ è una copia di $\alpha$, di tipo $\alpha = \alpha + 0$.
2. L'ordine $\alpha \oplus (\beta + 1)$ è $\alpha \oplus \beta$ con un punto in più, $(1, \beta)$, dopo tutti gli altri. Se $\alpha \oplus \beta$ ha tipo $\alpha + \beta$, allora il nuovo ordine ha tipo $(\alpha + \beta) + 1$, che è $\alpha + (\beta + 1)$.
3. Sia $\lambda$ un limite. Per ogni $\beta < \lambda$, l'insieme $\alpha \oplus \beta$ è un segmento iniziale di $\alpha \oplus \lambda$, e l'unione di questi segmenti è $\alpha \oplus \lambda$, poiché ogni elemento di $\lambda$ appartiene a qualche $\beta < \lambda$. Per il @lem:oar-union e l'ipotesi induttiva, $\operatorname{type}(\alpha \oplus \lambda) = \sup \{\alpha + \beta : \beta < \lambda\} = \alpha + \lambda$.
:::

::: lean prop:oar-add-type
:::

Ora $1 + \omega = \omega$ ha un'immagine. L'ordine $1 \oplus \omega$ è un punto seguito da una copia di $\omega$. Questa è di nuovo una fila di punti con un primo punto e senza ultimo, in cui ogni punto ha un successivo, ed è una copia di $\omega$. L'ordine $\omega \oplus 1$ è una copia di $\omega$ con un punto dopo tutti gli altri. Quel punto ha infiniti punti sotto di sé, quindi l'ordine non è una copia di $\omega$. La @fig:oar-one-plus-omega mostra entrambi.

::: figure fig:oar-one-plus-omega {fig=f3-oar-one-plus-omega width=0.9}
Le somme $1 + \omega$ e $\omega + 1$. Nella prima fila, il nuovo punto (pieno) sta davanti a una copia di $\omega$, e l'intera fila è di nuovo una copia di $\omega$. Nella seconda fila, il nuovo punto sta dopo tutto $\omega$, in un posto che nessun numero naturale raggiunge.
:::

::: example ex:oar-sums (Somme piccole)
1. Per i numeri naturali $n$, la somma $n + \omega$ è $\omega$, per la stessa immagine: $n$ punti davanti a una copia di $\omega$ danno una copia di $\omega$.
2. L'ordinale $\omega + \omega$ è il tipo di due copie di $\omega$, una dopo l'altra. Questo è l'ordine $\{0, 1\} \times \mathbb{N}$ del punto 3 dell'@ex:wo-order-types, il cui tipo nel Capitolo 3 è stato chiamato $\omega \cdot 2$. La @sec:oar-multiplication mostra che $\omega \cdot 2 = \omega + \omega$ è una vera uguaglianza.
3. La somma $(\omega + 1) + \omega$ è una copia di $\omega$, un punto, e una seconda copia di $\omega$. Il punto singolo e la seconda copia insieme formano $1 + \omega = \omega$, quindi la somma è $\omega + \omega$. Questo segue anche dall'associatività, dimostrata subito dopo: $(\omega + 1) + \omega = \omega + (1 + \omega) = \omega + \omega$.
:::

## Le leggi dell'addizione

::: proposition prop:oar-add-laws (Leggi dell'addizione)
Per tutti gli ordinali $\alpha$, $\beta$ e $\gamma$:

1. $0 + \alpha = \alpha$;
2. $(\alpha + \beta) + \gamma = \alpha + (\beta + \gamma)$;
3. se $\beta < \gamma$, allora $\alpha + \beta < \alpha + \gamma$;
4. se $\alpha + \beta = \alpha + \gamma$, allora $\beta = \gamma$ (cancellazione a sinistra);
5. se $\beta \le \gamma$, allora $\beta + \alpha \le \gamma + \alpha$;
6. $\alpha \le \alpha + \beta$ e $\beta \le \alpha + \beta$;
7. per un insieme non vuoto $S$ di ordinali, $\alpha + \sup S = \sup \{\alpha + \beta : \beta \in S\}$.
:::

::: proof
Usiamo ovunque la @prop:oar-add-type.

1. L'ordine $0 \oplus \alpha$ è una copia di $\alpha$.
2. Entrambi i membri sono il tipo di una copia di $\alpha$, poi una copia di $\beta$, poi una copia di $\gamma$. L'applicazione che fa corrispondere le tre copie, ciascuna con sé stessa, è un isomorfismo di $(\alpha \oplus \beta) \oplus \gamma$ su $\alpha \oplus (\beta \oplus \gamma)$.
3. Se $\beta < \gamma$, allora $\beta = \gamma_\beta$ è un segmento proprio di $\gamma$, quindi $\alpha \oplus \beta$ è il segmento proprio di $\alpha \oplus \gamma$ sotto $(1, \beta)$. Per la @prop:wo-no-segment-iso, un buon ordinamento non è isomorfo a uno dei suoi segmenti propri, quindi i due tipi differiscono, e l'ordine minore ha il tipo minore per il @lem:oar-embed.
4. Se $\beta \ne \gamma$, allora uno è più piccolo, e il punto 3 dà $\alpha + \beta \ne \alpha + \gamma$.
5. L'applicazione che è l'inclusione $\beta \subseteq \gamma$ sulla prima copia e l'identità sulla seconda copia è un'applicazione crescente di $\beta \oplus \alpha$ in $\gamma \oplus \alpha$. Applichiamo il @lem:oar-embed.
6. La prima copia è un segmento di $\alpha \oplus \beta$, e la seconda copia è un sottoinsieme. Applichiamo il @lem:oar-embed a ciascuna.
7. Se $S$ ha un elemento massimo $\delta$, entrambi i membri sono $\alpha + \delta$, per il punto 3. Se non è così, allora $\lambda = \sup S$ è un ordinale limite e non appartiene a $S$, e ogni $\beta < \lambda$ è minore di qualche elemento di $S$. Per il punto 3, gli insiemi $\{\alpha + \beta : \beta < \lambda\}$ e $\{\alpha + \beta : \beta \in S\}$ hanno gli stessi maggioranti, quindi hanno lo stesso estremo superiore, che è $\alpha + \lambda$ per la definizione.
:::

::: lean prop:oar-add-laws
:::

Il punto 3 dice che $\beta \mapsto \alpha + \beta$ è strettamente crescente, e il punto 7 dice che è continua. Nelle parole del Capitolo 4, è una funzione normale (@def:tfr-normal). Il punto 5 è più debole del punto 3. La disuguaglianza non può essere stretta: $0 < 1$, ma $0 + \omega = 1 + \omega$. Quindi non esiste nemmeno la cancellazione a destra.

::: check chk:oar-addition
1. Calcola $2 + \omega$, $\omega + 2$ e $(\omega + 2) + \omega$.
2. Trova ordinali $\alpha \ne \beta$ con $\alpha + \omega = \beta + \omega$, entrambi diversi dai numeri naturali.
3. Disegna l'ordine $\omega \oplus \omega$ come punti in $[0, 1]$, come nella @fig:oar-one-plus-omega. Quale punto non ha un punto immediatamente sotto di sé, a parte il primo?
:::
