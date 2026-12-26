---
title: Il teorema della dimensione
source: content/A7-commutative-algebra/09-hilbert-samuel/06-hsam-dimension.md
source_hash: "90bdf5f6"
translator: agent
reviewed_by: ""
---

Resta un lato del triangolo: un anello di dimensione $d$ ha un ideale di definizione con $d$ generatori. Il Capitolo 7 lo ha dimostrato, come viceversa del teorema dell'altezza. Quella dimostrazione usa i primi minimali, le potenze simboliche e lo scansamento dei primi, ma nessuna funzione di Hilbert, quindi il ragionamento che segue non è circolare.

::: theorem thm:hsam-dimension (Teorema della dimensione per anelli locali)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano. Allora
$$ \dim A = d(A) = \delta(A) . $$
:::

::: proof
Per la @prop:hsam-dim-le-d e la @prop:hsam-d-le-delta, $\dim A \le d(A) \le \delta(A)$, e questi numeri sono finiti. Resta da mostrare che $\delta(A) \le \dim A$. Poniamo $d = \dim A$. Questa è l'altezza di $\mathfrak{m}$, poiché ogni primo di $A$ è contenuto in $\mathfrak{m}$. Per il @thm:kpit-converse esistono $x_1, \dots, x_d \in \mathfrak{m}$ tali che $\mathfrak{m}$ sia minimale tra i primi che contengono $\mathfrak{q} = (x_1, \dots, x_d)$. Tutti i primi sono contenuti in $\mathfrak{m}$, quindi $\mathfrak{m}$ è l'unico primo sopra $\mathfrak{q}$. Dunque $\mathfrak{q}$ è un ideale di definizione con $d$ generatori, e $\delta(A) \le d$. Per $d = 0$ questo dice che $\mathfrak{q} = 0$ è un ideale di definizione.
:::

::: lean thm:hsam-dimension
:::

Questo è il **teorema della dimensione per anelli locali**. Si usa in tre modi. Un ideale di definizione limita la dimensione dall'alto, una catena di primi la limita dal basso, e un conteggio la determina esattamente. Per $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ il conteggio della @prop:hsam-hypersurface-lengths ha grado $r$, quindi $\dim R = r$. Per un'ipersuperficie $R/(f)$ passante per l'origine il conteggio ha grado $r - 1$, poiché la differenza dei due coefficienti binomiali perde il termine direttore.

Il teorema spiega anche l'osservazione della @sec:hsam-opening. Sia $S$ un anello graduato con $S_0 = k$, generato da un numero finito di elementi di $S_1$, e sia $A$ la sua localizzazione in $S_+$. Per il @lem:hsam-vertex e l'@eq:hsam-sum, $\ell(A/\mathfrak{m}^n) = \sum_{i < n} H_S(i)$. Se $P_S = 0$, allora $S_n = 0$ per $n$ sufficientemente grande, quindi $A$ ha lunghezza finita e $\dim A = 0$. La serie è allora un polinomio, con un polo di ordine $0$. Se $P_S \ne 0$, allora il @lem:hsam-difference dà
$$ \dim A = d(A) = \deg P_S + 1 , $$ {#eq:hsam-vertex-dimension}
che è l'ordine $c$ del polo di $\operatorname{HS}_S(t)$ in $t = 1$ per il @thm:hsam-hilbert. Per la cubica gobba $P_S = 3n + 1$, quindi il cono su questa curva è una superficie: il suo anello locale nel vertice ha dimensione $2$.

Per il lemma di Nakayama, $\mathfrak{m}$ è generato da $\dim_k \mathfrak{m}/\mathfrak{m}^2$ elementi e non da meno (@prop:jrad-minimal-generators). Pertanto
$$ \dim A = \delta(A) \le \dim_k \mathfrak{m}/\mathfrak{m}^2 . $$ {#eq:hsam-embedding}
Gli anelli per cui vale l'uguaglianza sono l'oggetto del Capitolo 11.

## Moduli

::: corollary cor:hsam-module-dimension (La crescita di un modulo)
Sia $M \ne 0$ un $A$-modulo finitamente generato con annullatore $I = \{a \in A : aM = 0\}$. Allora $d(M) = \dim A/I$.
:::

::: proof
Poniamo $B = A/I$. Allora $M$ è un $B$-modulo, e le potenze di $\mathfrak{m}$ e quelle dell'ideale massimale di $B$ vi agiscono nello stesso modo. Siano $u_1, \dots, u_s$ generatori di $M$. La suriezione $B^s \to M$ dà $\ell(M/\mathfrak{m}^nM) \le s\,\ell(B/\mathfrak{m}^nB)$, quindi $d(M) \le d(B)$. L'applicazione $B \to M^s$, $b \mapsto (bu_1, \dots, bu_s)$, è iniettiva, poiché solo $0 \in B$ annulla tutto $M$. Per il @lem:hsam-additive $d(B) \le d(M^s) = d(M)$. Ora $d(B) = \dim B$ per il @thm:hsam-dimension.
:::

::: lean cor:hsam-module-dimension
:::

## Il completamento

::: corollary cor:hsam-completion (Il completamento conserva la dimensione)
Sia $\hat{A}$ il completamento $\mathfrak{m}$-adico di $A$. Allora $\dim \hat{A} = \dim A$, e $A$ e $\hat{A}$ hanno la stessa funzione di Hilbert-Samuel.
:::

::: proof
L'anello $\hat{A}$ è noetheriano per il @thm:acmp-noetherian. Per la @prop:acmp-local è locale con ideale massimale $\mathfrak{m}\hat{A}$, la cui $n$-esima potenza è $\mathfrak{m}^n\hat{A}$. Per la @prop:acmp-complete
$$ \hat{A}/\mathfrak{m}^n\hat{A} \cong A/\mathfrak{m}^n \qquad \text{per ogni } n \ge 1 . $$
Ogni $\hat{A}$-sottomodulo di $\hat{A}/\mathfrak{m}^n\hat{A}$ è un $A$-sottomodulo, e viceversa, poiché l'applicazione $A \to \hat{A}/\mathfrak{m}^n\hat{A}$ è suriettiva. Quindi le lunghezze coincidono per ogni $n$, e $d(\hat{A}) = d(A)$. Per il @thm:hsam-dimension le dimensioni coincidono.
:::

::: lean cor:hsam-completion
:::

Dunque $\dim k[[x_1, \dots, x_r]] = r$ e $\dim \mathbb{Z}_p = 1$. Nel completamento il nodo $y^2 = x^2(1 + x)$ si spezza in due rami se $2 \ne 0$ in $k$, ma la sua dimensione resta $1$.

## Una sola equazione

::: proposition prop:hsam-hypersurface (Dividere per un elemento)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano e $f \in \mathfrak{m}$.

1. $\dim A - 1 \le \dim A/(f) \le \dim A$.
2. $\dim A/(f) = \dim A - 1$ se e solo se $f$ non appartiene a nessun primo $\mathfrak{p}$ con $\dim A/\mathfrak{p} = \dim A$.
3. Se $f$ non è un divisore dello zero, allora $\dim A/(f) = \dim A - 1$.
:::

::: proof
1. I primi di $A/(f)$ sono i primi di $A$ che contengono $f$, e questo dà la seconda disuguaglianza. Per la prima, poniamo $B = A/(f)$ e $j = \delta(B)$. Siano $y_1, \dots, y_j \in \mathfrak{m}$ la cui immagine genera un ideale di definizione di $B$. Allora $A/(y_1, \dots, y_j, f)$ è artiniano. Quindi $\delta(A) \le j + 1$, e il @thm:hsam-dimension per $A$ e $B$ dà l'enunciato.
2. Se un $\mathfrak{p}$ di questo tipo contiene $f$, allora $\dim A/(f) \ge \dim A/\mathfrak{p} = \dim A$. Viceversa, sia $\dim A/(f) = \dim A$. Una catena di questa lunghezza in $A/(f)$ parte da un primo $\mathfrak{p}$ di $A$ che contiene $f$, e $\dim A/\mathfrak{p} = \dim A$. Insieme al punto 1, questo è l'enunciato.
3. Un primo $\mathfrak{p}$ con $\dim A/\mathfrak{p} = \dim A$ è minimale, poiché un primo più piccolo permetterebbe una catena più lunga. Un primo minimale è un primo associato di $A$ (@thm:pdec-ass-supp), quindi tutti i suoi elementi sono divisori dello zero (@thm:pdec-zero-divisors). Dunque $f \notin \mathfrak{p}$, e il punto 2 si applica.
:::

::: lean prop:hsam-hypersurface
:::

Il viceversa del punto 3 è falso. Sia $A$ l'anello locale di $k[x, y]/(x^2, xy)$ nell'origine. Il suo unico primo minimale è $(x)$, e $\dim A = 1$. L'elemento $y$ è un divisore dello zero, poiché $xy = 0$, ma non appartiene a $(x)$, e $\dim A/(y) = 0$. Anche l'ipotesi $f \in \mathfrak{m}$ è importante. Per un elemento invertibile $f$ il quoziente è l'anello nullo, di dimensione $-\infty$.

::: check chk:hsam-dimension
1. Trova la dimensione dell'anello locale di $k[x, y, z]/(xy, xz)$ nell'origine, e dei suoi quozienti rispetto a $x$, a $y$ e a $x - y$.
2. Siano $f, g \in k[x, y, z]$ nulli nell'origine. Dimostra che l'anello locale di $k[x, y, z]/(f, g)$ nell'origine ha dimensione almeno $1$.
3. Quale limitazione per $\dim A$ dà l'@eq:hsam-embedding nel caso del nodo? Vale l'uguaglianza?
:::
