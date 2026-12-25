---
title: Il teorema di Löwenheim-Skolem discendente
source: content/F2-logic/08-compactness-lowenheim-skolem/05-lsk-downward.md
source_hash: "e6cd7337"
translator: agent
reviewed_by: ""
---

Una struttura può essere grande, mentre un linguaggio numerabile può dire solo un numero numerabile di cose su di essa. Questa sezione trasforma questa osservazione in un teorema: ogni struttura per un linguaggio numerabile ha una sottostruttura elementare numerabile, e possiamo pretendere che contenga un dato insieme numerabile. La dimostrazione costruisce la struttura piccola aggiungendo testimoni, come la costruzione di Henkin del Capitolo 7 aggiungeva costanti.

## Funzioni di Skolem

::: definition def:lsk-skolem-function (Funzione di Skolem)
Sia $\mathfrak{B}$ una $\mathcal{L}$-struttura e $\varphi(x_1, \dots, x_n, y)$ una formula. Una **funzione di Skolem** per $\varphi$ in $\mathfrak{B}$ è una funzione $f_{\varphi} \colon B^n \to B$ tale che per ogni $b_1, \dots, b_n \in B$: se $\mathfrak{B} \models \exists y \, \varphi[b_1, \dots, b_n]$, allora $\mathfrak{B} \models \varphi[b_1, \dots, b_n, f_{\varphi}(b_1, \dots, b_n)]$.
:::

::: lean def:lsk-skolem-function
:::

Per $n = 0$ una funzione di Skolem è un elemento di $B$, un testimone per l'enunciato $\exists y \, \varphi$ se ce n'è uno. Le funzioni di Skolem esistono: per ogni ennupla $\vec{b}$ con $\mathfrak{B} \models \exists y \, \varphi[\vec{b}]$, l'insieme dei testimoni non è vuoto, e ne scegliamo un elemento. Per le altre ennuple scegliamo un qualsiasi elemento di $B$. In generale non esiste una regola che selezioni i testimoni, quindi questo passo usa l'assioma della scelta (@rem:card-axiom-of-choice). In alcune strutture esiste una regola. In $\mathfrak{N}$ possiamo prendere il testimone più piccolo, e nell'@ex:lsk-q-in-r la dimostrazione forniva un testimone razionale con una regola.

## Il teorema

::: theorem thm:lsk-downward (Teorema di Löwenheim-Skolem discendente)
Sia $\mathcal{L}$ un linguaggio numerabile, $\mathfrak{B}$ una $\mathcal{L}$-struttura e $X \subseteq B$ un insieme numerabile. Allora $\mathfrak{B}$ ha una sottostruttura elementare numerabile $\mathfrak{A}$ con $X \subseteq A$.
:::

Questo è il **teorema di Löwenheim-Skolem** nella sua forma discendente, o teorema di Löwenheim-Skolem discendente.

::: proof
Le formule di $\mathcal{L}$ sono stringhe finite su un insieme numerabile di simboli, quindi ce n'è un'infinità numerabile, come nel @lem:henk-formulas-countable. Per ogni formula $\varphi(x_1, \dots, x_n, y)$ scegli una funzione di Skolem $f_{\varphi}$ in $\mathfrak{B}$. Scegliamo un elemento $b_0 \in B$, in modo che il primo stadio non sia vuoto. Definiamo gli insiemi $A_0 \subseteq A_1 \subseteq A_2 \subseteq \dots$ mediante
$$ A_0 = X \cup \{ b_0 \}, \qquad A_{k + 1} = A_k \cup \{ f_{\varphi}(a_1, \dots, a_n) : \varphi \text{ una formula}, \ a_1, \dots, a_n \in A_k \} , $$
e poniamo $A = \bigcup_{k} A_k$. La @fig:lsk-skolem-hull mostra gli stadi.

Ogni $A_k$ è numerabile, per induzione su $k$. L'insieme $A_0$ è numerabile. Se $A_k$ è numerabile, allora ogni insieme $A_k^n$ è numerabile (@prop:card-product-countable), e le coppie formate da una formula e da un'ennupla in $A_k^n$ formano un insieme numerabile. Quindi $A_{k + 1}$ è un'unione di un'infinità numerabile di immagini di insiemi numerabili. È numerabile per la @prop:card-countable-union e il @cor:card-image-countable. Allora $A$ è numerabile per la @prop:card-countable-union. Questi passi scelgono elenchi di insiemi numerabili, e questo usa la scelta numerabile, come spiega l'@rem:card-countable-choice.

Inoltre, $A$ è l'universo di una sottostruttura di $\mathfrak{B}$. Sia $f$ un simbolo di funzione $n$-ario e $a_1, \dots, a_n \in A$. Poiché gli stadi crescono, tutti gli $a_i$ appartengono a uno stadio $A_k$. La formula $f(x_1, \dots, x_n) = y$ ha esattamente un testimone, cioè $f^{\mathfrak{B}}(a_1, \dots, a_n)$, quindi la funzione di Skolem lo dà, e questo valore appartiene ad $A_{k + 1}$. Allo stesso modo la formula $c = y$ mette $c^{\mathfrak{B}}$ in $A_1$. Quindi $A$ contiene le costanti ed è chiusa rispetto alle funzioni di $\mathfrak{B}$, e $A$ non è vuoto. Sia $\mathfrak{A}$ la sottostruttura di $\mathfrak{B}$ con universo $A$.

Infine, applichiamo il criterio di Tarski-Vaught (@thm:lsk-tarski-vaught). Siano $a_1, \dots, a_n \in A$ e $\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$. Tutti gli $a_i$ appartengono a uno stadio $A_k$, quindi $b = f_{\varphi}(a_1, \dots, a_n)$ appartiene ad $A_{k + 1} \subseteq A$, e $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$. Quindi $\mathfrak{A} \preccurlyeq \mathfrak{B}$, e $X \subseteq A_0 \subseteq A$.
:::

::: lean thm:lsk-downward
:::

::: figure fig:lsk-skolem-hull {fig=f2-lsk-skolem-hull width=0.9}
Gli stadi della dimostrazione del @thm:lsk-downward all'interno dell'universo grande $B$. Lo stadio $A_0$ contiene l'insieme numerabile dato. Ogni freccia è un valore di una funzione di Skolem su elementi di uno stadio, e cade nello stadio successivo. L'unione $A$ degli stadi è numerabile e soddisfa il criterio di Tarski-Vaught.
:::

La stessa dimostrazione funziona per un linguaggio di qualsiasi cardinalità. Allora $A_0$ ha la cardinalità di $X$ o minore, e ogni stadio aggiunge al più un elemento per ogni coppia formata da una formula e da un'ennupla finita. L'aritmetica dei cardinali infiniti, che F3, *Teoria degli insiemi*, dimostra, dà questo limite.

::: remark rem:lsk-downward-general (Il limite generale)
Sia $\mathfrak{B}$ una $\mathcal{L}$-struttura e $X \subseteq B$. Allora $\mathfrak{B}$ ha una sottostruttura elementare $\mathfrak{A}$ con $X \subseteq A$ tale che $A$ non è più grande del più grande tra gli insiemi $X$, $\mathbb{N}$ e l'insieme delle formule di $\mathcal{L}$. Per un $X$ infinito e un linguaggio non più grande di $X$, si ottiene $|A| = |X|$.
:::

## Una parte numerabile del campo reale

::: example ex:lsk-countable-reals (Una sottostruttura elementare numerabile dei reali)
Sia $\mathfrak{R} = (\mathbb{R}, 0, 1, +, -, \cdot, <)$. Per il @thm:lsk-downward con $X = \emptyset$, esiste un $\mathfrak{A} \preccurlyeq \mathfrak{R}$ numerabile. Quindi $\mathfrak{A}$ è un campo ordinato in cui ogni elemento positivo ha una radice quadrata e ogni polinomio di grado dispari ha una radice. Il campo $\mathfrak{A}$ contiene $\mathbb{Q}$, poiché contiene $1$ ed è chiuso rispetto a $+$, $-$ e agli inversi, per l'enunciato $\forall x \, (\neg x = 0 \to \exists y \, x \cdot y = 1)$.

La proprietà dell'estremo superiore non vale in $\mathfrak{A}$. Poiché $A$ è numerabile e $\mathbb{R}$ non lo è (@ex:card-reals-uncountable), esiste un reale $r \notin A$. Sia $S = \{ a \in A : a < r \}$. Contiene i razionali minori di $r$, e ogni razionale maggiore di $r$ è un maggiorante per $S$ in $A$. Supponiamo che $s \in A$ sia l'estremo superiore di $S$ in $A$. Allora $s \neq r$. Se $s < r$, un razionale $q$ con $s < q < r$ appartiene a $S$ ed è maggiore di $s$. Se $s > r$, un razionale $q$ con $r < q < s$ è un estremo superiore. Nessuno dei due casi è possibile, quindi $S$ non ha un estremo superiore in $A$.
:::

L'esempio mostra che la proprietà dell'estremo superiore non è espressa da un insieme di enunciati del primo ordine in questo linguaggio. La proprietà parla di tutti i sottoinsiemi dell'universo, e una formula del primo ordine quantifica solo sugli elementi. La @sec:lsk-limits torna su questo punto.

## Il paradosso di Skolem

Sia $T$ l'insieme degli assiomi della teoria degli insiemi nel linguaggio $\{ \in \}$, come la espone F3, *Teoria degli insiemi*, e supponiamo che $T$ sia coerente. Per il @thm:henk-model-existence, $T$ ha un modello, e per il @thm:lsk-downward ha un modello numerabile $\mathfrak{M}$. Nella teoria degli insiemi si dimostra che l'insieme di tutti i sottoinsiemi di $\mathbb{N}$ è più che numerabile. Quindi $\mathfrak{M}$ ha un elemento $m$ che soddisfa la formula «$x$ è più che numerabile», e $m$ ha solo un'infinità numerabile di elementi $e$ di $M$ con $e \in^{\mathfrak{M}} m$. Questo è il *paradosso di Skolem*.

Non è una contraddizione. La formula «$x$ è più che numerabile» dice che nessun elemento di $M$ è una biiezione dai numeri naturali di $\mathfrak{M}$ agli elementi di $x$. Una biiezione esiste fuori da $\mathfrak{M}$, ma non è un elemento di $M$. Quindi le parole «numerabile» e «più che numerabile» in $\mathfrak{M}$ si riferiscono alle funzioni che $\mathfrak{M}$ contiene, e queste possono non essere tutte le funzioni.

::: check chk:lsk-downward
1. Nella dimostrazione del @thm:lsk-downward, perché tutti gli $a_1, \dots, a_n \in A$ appartengono a uno stadio $A_k$?
2. Sia $\mathfrak{B} = (\mathbb{R}, <)$ e $X = \{ \sqrt{2} \}$. Descrivi una sottostruttura elementare numerabile di $\mathfrak{B}$ che contiene $X$. Usa l'@ex:lsk-q-in-r.
3. Trova tutte le sottostrutture elementari di $(\mathbb{N}, <)$. Usa il criterio di Tarski-Vaught per le formule $\forall z \, \neg (z < y)$ e $x < y \wedge \forall z \, \neg (x < z \wedge z < y)$.
:::
