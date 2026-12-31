---
title: Libertà generica e applicazioni aperte
source: content/G13-schemes/11-flat-morphisms/04-flm-generic.md
source_hash: "3c8a7c94"
translator: agent
reviewed_by: ""
---

## Quasi tutta la base è buona

Una famiglia può essere cattiva in punti speciali. Il teorema seguente dice che i punti cattivi stanno in un sottoinsieme chiuso proprio, se la base è integra.

::: theorem thm:flm-generic-freeness (Libertà generica) {lean="none: Mathlib has no generic freeness"}
Sia $A$ un dominio noetheriano, $B$ un'@$A$-algebra di tipo finito e $M$ un $B$-modulo di tipo finito. Allora esiste un elemento non nullo $a \in A$ tale che $M_a$ sia un $A_a$-modulo libero.
:::

Questa proprietà si chiama **libertà generica**. Una base può essere infinita, e può essere vuota: per $M_a = 0$ il modulo è libero di rango $0$. Per $A = k[t]$ e $M = B = k[t, y]/(ty)$ prendi $a = t$. Allora $M_t = k[t, 1/t]$ è libero di rango $1$.

::: proof
Se $M_a$ è libero su $A_a$, allora $M_{ab}$ è libero su $A_{ab}$ per ogni $b$ non nullo. Possiamo usare questo fatto per passare a un aperto più piccolo, un numero finito di volte.

*Riduzione a un dominio.* L'anello $B$ è noetheriano. Per la @prop:pdec-ass-finite, $M$ ammette una catena finita di sottomoduli con quozienti $B/\mathfrak{q}_i$ per primi $\mathfrak{q}_i$. Sia $a$ il prodotto degli elementi che funzionano per i moduli $B/\mathfrak{q}_i$. Un'estensione di un modulo libero per un modulo libero si scinde, e la somma è libera. Quindi $M_a$ è libero. Quindi possiamo supporre che $M = B$ e che $B$ sia un dominio.

*Induzione.* Se $A \to B$ non è iniettiva, allora un elemento non nullo $a$ è $0$ in $B$, e $B_a = 0$. Sia $A \subseteq B$, sia $K$ il campo delle frazioni di $A$, e sia $e$ il grado di trascendenza del campo delle frazioni di $B$ su $K$. Procediamo per induzione su $e$, supponendo il teorema per tutti i domini noetheriani $A'$ e per i domini $B' \supseteq A'$ di tipo finito su $A'$ con grado minore.

Per il @lem:mph-generic-structure possiamo sostituire $A$ con un opportuno $A_a$ e $B$ con un opportuno $B_a$ tale che $B$ sia un'algebra finita su un anello dei polinomi $P = A[t_1, \dots, t_n] \subseteq B$. Allora $n = e$. Scegli elementi $b_1, \dots, b_r \in B$ che costituiscano una base del campo delle frazioni di $B$ su quello di $P$. Questo è possibile perché ogni elemento del primo campo è un quoziente di un elemento di $B$ per un elemento di $P \setminus 0$. L'applicazione
$$ P^r \to B, \qquad (p_i) \mapsto \sum p_ib_i $$
è iniettiva. Sia $Q$ il suo conucleo. Si tratta di un $P$-modulo di tipo finito e ogni suo elemento è annullato da un elemento non nullo di $P$. Quindi i quozienti $P/\mathfrak{p}_j$ di una catena di $Q$ soddisfano $\mathfrak{p}_j \neq 0$.

Consideriamo un $\mathfrak{p}_j$. Se $\mathfrak{p}_j \cap A \neq 0$, allora $(P/\mathfrak{p}_j)_a = 0$ per qualche $a \in A$ non nullo. Se $\mathfrak{p}_j \cap A = 0$, allora le immagini di $t_1, \dots, t_e$ in $P/\mathfrak{p}_j$ soddisfano un polinomio non nullo su $K$. Quindi il grado di trascendenza di $P/\mathfrak{p}_j$ su $K$ è minore di $e$, e l'ipotesi induttiva è applicabile. Per $e = 0$ si ha $P = A$, e si verifica solo il primo caso. Quindi esiste un $a$ non nullo tale che tutti gli $(P/\mathfrak{p}_j)_a$ sono liberi su $A_a$, e allora $Q_a$ è libero. La successione $0 \to P_a^r \to B_a \to Q_a \to 0$ si scinde, e $P_a^r$ è libero su $A_a$. Quindi $B_a$ è libero.
:::

::: corollary cor:flm-generic-flat (Piattezza generica) {lean="none: the proof needs generic freeness, which Mathlib does not have"}
Sia $S$ uno schema noetheriano integro e $X \to S$ un morfismo di tipo finito. Allora esiste un aperto non vuoto $V \subseteq S$ tale che $X_V \to V$ sia piatto.
:::

::: proof
Possiamo prendere $S = \operatorname{Spec} A$. Ricopri $X$ con un numero finito di aperti affini $\operatorname{Spec} B_i$, e sia $a$ il prodotto degli elementi $a_i \neq 0$ tali che $(B_i)_{a_i}$ sia libero su $A_{a_i}$. Allora $V = D(a)$ funziona.
:::

Una base ridotta è necessaria. Per $S = \operatorname{Spec} k[\varepsilon]$ con $\varepsilon^2 = 0$ e $X = \operatorname{Spec} k$, l'unico aperto non vuoto è $S$, e $k$ non è piatto su $k[\varepsilon]$: tensore dell'inclusione $(\varepsilon) \to k[\varepsilon]$ con $k$ dà l'applicazione nulla $k \to k$.

## I morfismi piatti sono aperti

::: theorem thm:flm-open (I morfismi piatti sono aperti)
Sia $S$ uno schema localmente noetheriano e $f : X \to S$ un morfismo piatto localmente di tipo finito. Allora $f(U)$ è aperto in $S$ per ogni aperto $U \subseteq X$.
:::

::: proof
L'insieme $U$ è unione di aperti affini che vengono mandati in aperti affini di $S$, e $f(U)$ è l'unione delle immagini. La restrizione di $f$ a un aperto è piatta. Quindi possiamo supporre che $X = U = \operatorname{Spec} B$ e $S = \operatorname{Spec} A$, dove $A$ è noetheriano e $B$ è di tipo finito su $A$.

Per il teorema di Chevalley (@thm:mph-chevalley), $f(X)$ è costruibile. Quindi il suo complementare $Z = S \setminus f(X)$ è costruibile. Affermiamo che $Z$ è stabile per specializzazione. Sia $\mathfrak{p}_0 \in Z$ e $\mathfrak{p}_1 \supseteq \mathfrak{p}_0$. Se $\mathfrak{p}_1$ fosse l'immagine di un primo $\mathfrak{q}_1$ di $B$, allora per il teorema di going down (@thm:flt-going-down) un qualche $\mathfrak{q}_0 \subseteq \mathfrak{q}_1$ starebbe sopra $\mathfrak{p}_0$. Questo contraddice $\mathfrak{p}_0 \in Z$. Quindi $\mathfrak{p}_1 \in Z$. Un insieme costruibile di uno schema noetheriano che è stabile per specializzazione è chiuso (@exr:mph-specialization). Quindi $f(X)$ è aperto.
:::

::: lean thm:flm-open
:::

L'ipotesi noetheriana entra due volte: nel teorema di Chevalley e nell'ultimo passaggio. Per una base qualsiasi basta che $f$ sia piatto e localmente di presentazione finita [@grothendieck1965, Théorème 2.4.6]. Non diamo la dimostrazione.

::: example ex:flm-open (Aperto e non aperto)
1. Sia $k = \mathbb{R}$ e sia $f$ l'applicazione $(x, y) \mapsto xy$. Qui puoi vedere il teorema anche nei punti reali. Il disco aperto di raggio $r$ attorno all'origine ha immagine aperta $\{ t : \lvert t \rvert < r^2/2 \}$ (@fig:flm-open).
2. La carta $(x, u) \mapsto (x, xu)$ dello scoppiamento non è piatta. L'immagine di $\mathbb{A}^2_k$ è composta dall'origine e dai punti esterni alla retta $x = 0$. Contiene l'origine, ma nessun intorno aperto di essa.
3. Il morfismo $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ è piatto, e la sua immagine $\{(0)\}$ non è aperta. Non è di tipo finito.
:::

Le immagini reali possono trarre in inganno. Il morfismo $x \mapsto x^2$ della retta su $\mathbb{R}$ è piatto e aperto, ma l'immagine dei punti reali è la semiretta $t \ge 0$. I punti con $t < 0$ sono immagini di punti con campo residuo $\mathbb{C}$.

::: figure fig:flm-open {fig=g13-flm-open width=0.95}
A sinistra: l'applicazione $(x, y) \mapsto xy$ manda un disco aperto su un intervallo aperto. A destra: l'applicazione $(x, u) \mapsto (x, xu)$ manda il quadrato aperto $\lvert x \rvert, \lvert u \rvert < 1$ su due triangoli aperti e il loro vertice comune. Questa immagine non è aperta.
:::

::: check chk:flm-generic
1. Trova un $a \neq 0$ per il $\mathbb{Z}$-modulo $\mathbb{Z}[x]/(6x^2 - 6x)$ come nel @thm:flm-generic-freeness. Qual è il rango?
2. Sia $M = \mathbb{Q}$ su $A = \mathbb{Z}$. È $M_a$ libero per qualche $a \neq 0$? Quale ipotesi del teorema manca?
3. Dimostra che un morfismo piatto, localmente di tipo finito e chiuso, con $S$ connesso e localmente noetheriano e $X \neq \varnothing$, è suriettivo.
4. È $\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) \to \operatorname{Spec}\mathbb{Z}$ un'applicazione aperta?
:::
