---
title: Moduli iniettivi
source: content/A6-modules/07-injective-flat/01-injf-injective.md
source_hash: "85ed227e"
translator: agent
reviewed_by: ""
---

## Estensione di applicazioni

Il Capitolo 6 ha applicato $\operatorname{Hom}_{\mathbb{Z}}(-, N)$ alla successione esatta $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dell'@ex:exsq-two. Per $N = \mathbb{Z}$, l'ultima applicazione $2^*: \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z})$ è la moltiplicazione per $2$ su $\mathbb{Z}$, e non è suriettiva. Per $N = \mathbb{Q}$, l'applicazione $2^*$ è la moltiplicazione per $2$ su $\mathbb{Q}$, ed è suriettiva. Quindi $\operatorname{Hom}(-, \mathbb{Q})$ conserva l'esattezza che $\operatorname{Hom}(-, \mathbb{Z})$ perde.

Vediamo che cosa significa qui «suriettiva». Un'applicazione $f$ sul primo $\mathbb{Z}$ è un'applicazione sul sottogruppo $2\mathbb{Z}$ del secondo $\mathbb{Z}$. L'applicazione $2^*$ è suriettiva quando ogni $f$ di questo tipo è la restrizione di un'applicazione $g$ su tutto $\mathbb{Z}$. In $\mathbb{Q}$, l'applicazione $f$ con $f(2) = q$ deriva da $g$ con $g(1) = q/2$. In $\mathbb{Z}$, l'applicazione $f$ con $f(2) = 1$ non deriva da nessun $g$, come nella @fig:injf-opening.

::: definition def:injf-injective (Modulo iniettivo)
Sia $R$ un anello. Un $R$-modulo sinistro $E$ è un **modulo iniettivo** se ogni applicazione $R$-lineare $f: A \to E$ si estende lungo ogni applicazione $R$-lineare iniettiva $i: A \to B$ di $R$-moduli sinistri. Ciò significa che esiste un'applicazione $R$-lineare $g: B \to E$ tale che $gi = f$.
:::

::: lean def:injf-injective
:::

L'applicazione $g$ è un'estensione di $f$ da $A$ al modulo più grande $B$. Può non essere unica. Questa è la definizione di modulo proiettivo (@def:proj-projective) con le frecce invertite: un modulo proiettivo solleva applicazioni lungo applicazioni suriettive, e un modulo iniettivo estende applicazioni lungo applicazioni iniettive. La @fig:injf-dual-triangles nella @sec:injf-table le mostra una accanto all'altra.

::: proposition prop:injf-injective-forms (Tre forme di iniettività) {lean="none: this library has only one of the implications"}
Per un $R$-modulo sinistro $E$ le condizioni seguenti sono equivalenti.

1. $E$ è iniettivo.
2. Per ogni successione esatta breve $0 \to A \xrightarrow{i} B \xrightarrow{p} C \to 0$, la successione $0 \to \operatorname{Hom}_R(C, E) \xrightarrow{p^*} \operatorname{Hom}_R(B, E) \xrightarrow{i^*} \operatorname{Hom}_R(A, E) \to 0$ è esatta.
3. Ogni applicazione $R$-lineare iniettiva $j: E \to B$ si spezza: esiste $r: B \to E$ con $rj = 1_E$. Allora $B = j(E) \oplus \ker r$.
:::

::: proof
1 equivale a 2. Per il punto 2 del @thm:hadj-left-exact, la successione del punto 2 è esatta tranne forse in $\operatorname{Hom}_R(A, E)$. L'esattezza in quel punto dice che $i^*$ è suriettiva, cioè che ogni $f: A \to E$ è della forma $gi$ per un certo $g$. Ogni applicazione iniettiva $i: A \to B$ è la prima applicazione della successione esatta breve $0 \to A \to B \to B/i(A) \to 0$. Quindi il punto 2 dice la stessa cosa della definizione.

1 implica 3. Applichiamo la definizione a $j$ e $f = 1_E$. Otteniamo $r: B \to E$ con $rj = 1_E$. L'applicazione $jr: B \to j(E)$ è l'identità su $j(E)$, quindi $B = j(E) \oplus \ker jr$ per la @prop:modh-summand, e $\ker jr = \ker r$ poiché $j$ è iniettiva.

3 implica 1. Sia $i: A \to B$ iniettiva e $f: A \to E$. Sia $P$ il quoziente di $E \oplus B$ per il sottomodulo $K = \{(f(a), -i(a)) : a \in A\}$, e scriviamo $[e, b]$ per la classe di $(e, b)$. Poniamo $j(e) = [e, 0]$ e $k(b) = [0, b]$. Allora $ki(a) = [0, i(a)] = [f(a), 0] = jf(a)$, quindi $ki = jf$. L'applicazione $j$ è iniettiva: se $(e, 0) \in K$, allora $(e, 0) = (f(a), -i(a))$ per un certo $a$, quindi $i(a) = 0$, $a = 0$ e $e = 0$. Per il punto 3 esiste $r: P \to E$ con $rj = 1_E$. Poniamo $g = rk$. Allora $gi = rki = rjf = f$.
:::

Il modulo $P$ nell'ultimo passaggio è il *pushout* di $i$ e $f$: incolla $B$ a $E$ lungo $A$.

::: example ex:injf-first (Primi esempi)
1. $\mathbb{Z}$ non è un modulo iniettivo su $\mathbb{Z}$, come si vede dalla @fig:injf-opening. Lo mostra anche la forma 3. Sia $h: \mathbb{Q} \to \mathbb{Z}$ additiva. Per ogni $n \geq 1$, $h(1) = n\,h(1/n)$ è divisibile per $n$, quindi $h(1) = 0$. Allora $b\,h(a/b) = a\,h(1) = 0$, quindi $h = 0$. Così $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$, e l'inclusione $\mathbb{Z} \subset \mathbb{Q}$ non si spezza.
2. $\mathbb{Z}/2$ non è un modulo iniettivo su $\mathbb{Z}$. L'applicazione $\mathbb{Z}/2 \to \mathbb{Z}/4$, $1 \mapsto 2$, è iniettiva e non si spezza, poiché $\mathbb{Z}/4$ ha un elemento di ordine $4$ e $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ no.
3. Su un campo $k$, ogni spazio vettoriale $E$ è iniettivo. Se $j: E \to B$ è iniettiva, scegliamo una base di $j(E)$, la estendiamo a una base di $B$ (è possibile per il @thm:fld-basis-exists), e definiamo $r$ in modo che mandi i nuovi vettori della base in $0$ e $j(e)$ in $e$.
4. $\mathbb{Q}$ e $\mathbb{Q}/\mathbb{Z}$ sono moduli iniettivi su $\mathbb{Z}$. La @sec:injf-baer dimostra questo fatto.
:::

Un prodotto diretto di moduli iniettivi è iniettivo, e anche un addendo diretto di un modulo iniettivo lo è (@exr:injf-products).

::: check chk:injf-injective
1. Dimostra con la forma 3 che $\mathbb{Z}/3$ non è un modulo iniettivo su $\mathbb{Z}$.
2. Sia $f: 3\mathbb{Z} \to \mathbb{Q}$ l'applicazione con $f(3) = 1$. Trova tutte le estensioni di $f$ a $\mathbb{Z}$.
3. Sia $E$ iniettivo e sia $E \subseteq B$. Dimostra che ogni omomorfismo $E \to M$ si estende a un omomorfismo $B \to M$.
:::
