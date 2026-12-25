---
title: Teorema di Cantor
source: content/F1-proofs/10-cardinality/06-cantor-theorem.md
source_hash: "5626452c"
translator: agent
reviewed_by: ""
---

Il ragionamento diagonale non usava nulla di speciale su $\mathbb{N}$. Nella forma con gli insiemi, prendeva una lista $S_0, S_1, \dots$ di sottoinsiemi di $\mathbb{N}$ e costruiva l'insieme $D$ dei $k$ tali che $k \notin S_k$. Sostituisci la lista con una funzione da un insieme qualsiasi $A$ al suo insieme delle parti, e lo stesso insieme $D$ compare. Il risultato è che ogni insieme è più piccolo del suo insieme delle parti.

## Il teorema

::: theorem thm:cantor-power-set (Teorema di Cantor)
Sia $A$ un insieme. Nessuna funzione $f \colon A \to \mathcal{P}(A)$ è suriettiva.
:::

::: proof
Sia $f \colon A \to \mathcal{P}(A)$ una funzione qualsiasi e sia
$$ D = \{x \in A \mid x \notin f(x)\} . $$
Allora $D$ è un sottoinsieme di $A$, quindi $D \in \mathcal{P}(A)$. Supponiamo che $D = f(a)$ per un qualche $a \in A$. Se $a \in D$, allora per la definizione di $D$ si ha $a \notin f(a) = D$. Se $a \notin D$, allora $a \notin f(a)$, quindi $a \in D$ per la definizione di $D$. In entrambi i casi si arriva a una contraddizione. Quindi $D$ non è un valore di $f$ e $f$ non è suriettiva.
:::

::: lean thm:cantor-power-set
:::

La @fig:cantor-set-d mostra la dimostrazione per un insieme con quattro elementi. Ogni elemento $x$ viene inviato a un sottoinsieme $f(x)$, e $x$ appartiene a $D$ quando non appartiene al proprio sottoinsieme. L'insieme $D$ differisce da $f(x)$ nell'elemento $x$, per ogni $x$.

::: figure fig:cantor-set-d {fig=f1-cantor-set-d width=0.8}
Una funzione $f$ da $A = \{a, b, c, d\}$ a $\mathcal{P}(A)$. Gli elementi in colore sono quelli che non appartengono alla propria immagine: $b \notin \{c\}$ e $c \notin \varnothing$. Formano $D = \{b, c\}$ e nessuna freccia arriva a $D$.
:::

::: example ex:card-cantor-small (L'insieme D per una funzione piccola)
Sia $A = \{1, 2, 3\}$ e $f(1) = \{1, 2\}$, $f(2) = \{1, 3\}$, $f(3) = \{2\}$. Allora $1 \in f(1)$, $2 \notin f(2)$ e $3 \notin f(3)$, quindi $D = \{2, 3\}$. Infatti $D$ non è nessuno dei tre valori. Per un insieme finito il teorema non è una sorpresa, poiché $A$ ha $n$ elementi e $\mathcal{P}(A)$ ne ha $2^n > n$ (@prop:sets-power-set-size). Il punto è che la dimostrazione non conta, quindi funziona per ogni insieme.
:::

Confronta la dimostrazione con il paradosso di Russell (@thm:russell). L'insieme di Russell $R$ è l'insieme degli insiemi $x$ tali che $x \notin x$, e la domanda «è $R \in R$?» non ammette una risposta coerente. L'insieme di Cantor $D$ è l'insieme degli $x$ tali che $x \notin f(x)$, e la domanda «è $D = f(a)$?» non ammette una risposta coerente. Russell scoprì il suo paradosso nel 1901, quando lesse la dimostrazione di Cantor e la applicò all'insieme di tutti gli insiemi. Lo stesso ragionamento dimostra che non esiste un insieme di tutti gli insiemi (@exr:card-no-universal-set).

## Confronto tra grandezze

Gli insiemi equinumerosi hanno la stessa grandezza. Per dire che un insieme è grande al più quanto un altro, si usano le iniezioni.

::: definition def:card-at-most (Grande al più)
Scriviamo $A \preceq B$ se esiste una funzione iniettiva $A \to B$, e diciamo che $A$ è grande al più quanto $B$. Scriviamo $A \prec B$ se $A \preceq B$ e $A \not\approx B$, e diciamo che $A$ è più piccolo di $B$.
:::

La relazione $\preceq$ è riflessiva per l'identità e transitiva per la @prop:comp-injective. Se $A \subseteq B$, allora $A \preceq B$ per l'inclusione $a \mapsto a$. Se $A \approx B$, allora $A \preceq B$. Un insieme $A$ è numerabile esattamente quando $A \preceq \mathbb{N}$, per la @prop:countable-iff-injection. Per gli insiemi finiti, $A \preceq B$ significa $\lvert A \rvert \leq \lvert B \rvert$, per il @cor:card-pigeonhole.

::: corollary cor:card-power-larger (Ogni insieme è minore del suo insieme delle parti)
Per ogni insieme $A$, $A \prec \mathcal{P}(A)$.
:::

::: proof
La funzione $a \mapsto \{a\}$ da $A$ a $\mathcal{P}(A)$ è iniettiva, poiché $\{a\} = \{a'\}$ implica $a = a'$. Quindi $A \preceq \mathcal{P}(A)$. Una biiezione da $A$ a $\mathcal{P}(A)$ sarebbe suriettiva, il che il @thm:cantor-power-set esclude. Quindi $A \not\approx \mathcal{P}(A)$.
:::

Applica il corollario più volte:
$$ \mathbb{N} \prec \mathcal{P}(\mathbb{N}) \prec \mathcal{P}(\mathcal{P}(\mathbb{N})) \prec \mathcal{P}(\mathcal{P}(\mathcal{P}(\mathbb{N}))) \prec \cdots $$
Per la transitività di $\preceq$, ogni insieme di questa catena è grande al più quanto ogni successivo. È anche più piccolo? Da $A \prec B$ e $B \prec C$ si ottiene $A \preceq C$, ma $A \approx C$ darebbe $C \preceq B$, attraverso $C \approx A \preceq B$. Il teorema di Schröder-Bernstein della sezione successiva dà allora $B \approx C$, il che è falso. Quindi ogni insieme della catena è più piccolo di ogni successivo, e ci sono infiniti tipi diversi di grandezza per gli insiemi infiniti. La @fig:cardinal-ladder disegna i primi passi.

::: figure fig:cardinal-ladder {fig=f1-cardinal-ladder width=0.62}
La scala delle grandezze. In basso ci sono le grandezze finite $0, 1, 2, \dots$. Sopra di esse gli insiemi numerabili $\mathbb{N}$, $\mathbb{Z}$ e $\mathbb{Q}$ condividono una stessa grandezza, mentre $\mathcal{P}(\mathbb{N})$ e $\mathbb{R}$ ne condividono una maggiore (@ex:card-reals-power-set). Ogni insieme delle parti rappresenta un gradino in più, e la scala non ha fine.
:::

::: pitfall pit:card-power-set-map
Attenzione. Il teorema di Cantor afferma che nessuna funzione da $A$ a $\mathcal{P}(A)$ è suriettiva. Non afferma che nessuna funzione da $\mathcal{P}(A)$ ad $A$ sia suriettiva. Per un $A$ non vuoto, esistono molte suriezioni da $\mathcal{P}(A)$ ad $A$: fissa $a_0 \in A$, manda ogni $\{a\}$ in $a$ e ogni altro sottoinsieme in $a_0$.
:::

::: pitfall pit:card-prec-strict
$A \prec B$ significa più di «esiste un'iniezione da $A$ in $B$ che non è suriettiva». L'iniezione $n \mapsto n + 1$ di $\mathbb{N}$ in $\mathbb{N}$ non è suriettiva, ma $\mathbb{N} \not\prec \mathbb{N}$. Per dimostrare che $A \prec B$, devi mostrare che non esiste affatto alcuna biiezione.
:::

::: check chk:card-cantor
1. Per $A = \{1, 2\}$ e $f(1) = \varnothing$, $f(2) = \{1, 2\}$, trova $D$.
2. Sia $f \colon \mathbb{N} \to \mathcal{P}(\mathbb{N})$, $f(n) = \{0, 1, \dots, n\}$. Trova $D$ e verifica che non è alcun valore di $f$.
3. Perché vale $\mathbb{N} \preceq \mathbb{Q}$?
:::
