---
title: Localizzazione di moduli
source: content/A7-commutative-algebra/02-localization/04-lclz-modules.md
source_hash: "79a6f62f"
translator: agent
reviewed_by: ""
---

A6 ha localizzato i moduli su un anello commutativo qualsiasi. Per un $A$-modulo $M$, il modulo $S^{-1}M$ ha le classi $m/s$, con $m/s = m'/s'$ quando $u(s'm - sm') = 0$ per un certo $u \in S$ (@def:injf-localized-module). È un modulo sull'anello $S^{-1}A$. A6 ha dimostrato tre fatti che questo capitolo usa ovunque.

1. $S^{-1}A \otimes_A M \cong S^{-1}M$, tramite $(a/s) \otimes m \mapsto am/s$ (@thm:injf-localization-tensor). Quindi $S^{-1}M$ è il cambiamento di base di $M$ lungo $\iota$ (@def:tnsm-extension-of-scalars).
2. La localizzazione conserva le successioni esatte (@prop:injf-localization-exact).
3. Quindi $S^{-1}A$ è un $A$-modulo piatto.

Il fatto 1 ha una versione per gli anelli. Sia $\varphi : A \to B$ un omomorfismo di anelli e sia $T = \varphi(S)$. Allora $S^{-1}B$, la localizzazione di $B$ come $A$-modulo, è l'anello $T^{-1}B$. L'isomorfismo $S^{-1}A \otimes_A B \to T^{-1}B$, $(a/s) \otimes b \mapsto \varphi(a)b/\varphi(s)$, rispetta i prodotti, quindi è un isomorfismo di anelli. Per $B = A/I$ si ottiene
$$ S^{-1}(A/I) \cong S^{-1}A / S^{-1}I , \qquad (A/I)_{\mathfrak{p}} \cong A_{\mathfrak{p}} / IA_{\mathfrak{p}} . $$ {#eq:lclz-quotient}
Quindi localizzare e passare al quoziente si possono fare in qualsiasi ordine.

Per $\mathbb{Z} \to \mathbb{Z}[i]$ e $S = \mathbb{Z} \setminus (5)$, l'anello $\mathbb{Z}_{(5)} \otimes_{\mathbb{Z}} \mathbb{Z}[i]$ è $\mathbb{Z}[i]$ con ogni intero primo rispetto a $5$ invertito. Per il @thm:lclz-prime-correspondence, i suoi primi sono i primi di $\mathbb{Z}[i]$ la cui intersezione con $\mathbb{Z}$ è $(0)$ o $(5)$. Un primo non nullo contiene la norma $\alpha\bar\alpha \neq 0$ di ogni suo elemento non nullo $\alpha$, quindi solo $(0)$ sta sopra $(0)$. Sopra $(5)$ stanno $(2 + i)$ e $(2 - i)$, per la @sec:prsp-opening. Quindi questo anello ha due ideali massimali e non è locale. La @sec:lclz-fibres torna su questi anelli.

L'esattezza trasforma molte costruzioni in costruzioni che commutano con la localizzazione.

::: proposition prop:lclz-operations (Localizzazione e operazioni sui sottomoduli)
Siano $N$ e $P$ sottomoduli di $M$ e $I$ un ideale di $A$. Allora, all'interno di $S^{-1}M$ e $S^{-1}A$,

1. $S^{-1}(N + P) = S^{-1}N + S^{-1}P$;
2. $S^{-1}(N \cap P) = S^{-1}N \cap S^{-1}P$;
3. $S^{-1}(M/N) \cong S^{-1}M / S^{-1}N$;
4. $S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$.
:::

::: proof
Per esattezza, $S^{-1}N \to S^{-1}M$ è iniettiva, quindi $S^{-1}N$ è un sottomodulo di $S^{-1}M$. Il punto 1 vale perché $(n + p)/s = n/s + p/s$, e una somma $n/s + p/t$ è uguale a $(tn + sp)/st$. Per il punto 3, localizza la successione esatta $0 \to N \to M \to M/N \to 0$. Per il punto 2, la successione $0 \to N \cap P \to M \to M/N \oplus M/P$ è esatta. La localizzazione la mantiene esatta e commuta con le somme dirette finite, per il fatto 1. Con il punto 3 questo dice che $S^{-1}(N \cap P)$ è il nucleo di $S^{-1}M \to S^{-1}M/S^{-1}N \oplus S^{-1}M/S^{-1}P$, che è $S^{-1}N \cap S^{-1}P$. Il punto 4 è l'@exr:lclz-radical.
:::

::: lean prop:lclz-operations
:::

Ad esempio, $\operatorname{nil}(S^{-1}A) = S^{-1}\operatorname{nil}(A)$, per il punto 4 con $I = 0$. La localizzazione non commuta con intersezioni infinite. In $\mathbb{Z}$ gli ideali $(p)$ per tutti i primi $p$ si intersecano in $0$, ma in $\mathbb{Q} = S^{-1}\mathbb{Z}$, con $S = \mathbb{Z} \setminus \{0\}$, ogni $S^{-1}(p)$ è $\mathbb{Q}$.

::: example ex:lclz-axes (Gli anelli locali dei due assi)
Sia $A = k[x, y]/(xy)$, l'anello dei due assi. In $\mathfrak{p} = (x, y - 1)$, un punto dell'asse $y$ diverso dall'origine, $y \notin \mathfrak{p}$ è un elemento invertibile di $A_{\mathfrak{p}}$. Quindi lì $x = xy/y = 0$, e per l'@eq:lclz-quotient
$$ A_{\mathfrak{p}} \cong k[x, y]_{(x, y - 1)}/(x) \cong k[y]_{(y - 1)} , $$
l'anello locale della retta nel punto $1$. È un dominio. Nell'origine $\mathfrak{m} = (x, y)$ sia $x$ sia $y$ restano non nulli, poiché ogni elemento non nullo di $A$ che annulla $x$ sta in $(y) \subseteq \mathfrak{m}$. Poiché $xy = 0$, l'anello $A_{\mathfrak{m}}$ non è un dominio. La localizzazione rivela che i due rami si incontrano solo nell'origine.
:::

Anche le condizioni di finitezza passano a una localizzazione. Se $m_1, \dots, m_n$ generano $M$, allora $m_1/1, \dots, m_n/1$ generano $S^{-1}M$, poiché $m/s = (1/s)(m/1)$.

::: proposition prop:lclz-noetherian (Localizzazioni di anelli noetheriani)
Se $A$ è noetheriano, allora anche $S^{-1}A$ lo è.
:::

::: proof
Sia $J$ un ideale di $S^{-1}A$. L'ideale $\iota^{-1}(J)$ di $A$ ha generatori $a_1, \dots, a_n$. Per il @lem:lclz-ideals, $J = S^{-1}(\iota^{-1}(J))$, quindi $a_1/1, \dots, a_n/1$ generano $J$.
:::

::: lean prop:lclz-noetherian
:::

Quindi $k[x, y]_{(x, y)}$, $\mathbb{Z}_{(p)}$ e ogni $A_f$ per $A$ noetheriano sono noetheriani. Il viceversa non vale: l'@exr:lclz-product-fields fornisce un anello che non è noetheriano, benché ciascuna delle sue localizzazioni in un primo sia un campo.

::: check chk:lclz-modules
1. Trova $(\mathbb{Z}/12)_{(2)}$ come $\mathbb{Z}$-modulo, e $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$.
2. Trova $(k[x]/(x^2 - x))_{(x)}$ per l'@eq:lclz-quotient.
3. Sia $N = (4)$ e $P = (6)$ in $M = \mathbb{Z}$. Verifica il punto 2 della @prop:lclz-operations nel primo $(2)$.
:::
