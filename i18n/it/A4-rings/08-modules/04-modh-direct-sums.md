---
title: Somme dirette e prodotti
source: content/A4-rings/08-modules/04-modh-direct-sums.md
source_hash: "2537d068"
translator: agent
reviewed_by: ""
---

## Somme dirette esterne

::: definition def:modh-direct-sum (Somma diretta di moduli)
Siano $M_1, \dots, M_k$ degli $R$-moduli. La loro **somma diretta di moduli** $M_1 \oplus \dots \oplus M_k$ è l'insieme delle tuple $(m_1, \dots, m_k)$ con $m_i \in M_i$, con la somma e il prodotto per scalari coordinata per coordinata.
:::

::: lean def:modh-direct-sum
:::

Gli assiomi valgono coordinata per coordinata. Il modulo $R^n$ è la somma diretta di $n$ copie di $R$. Per due moduli le applicazioni
$$ \iota_1(m) = (m, 0), \quad \iota_2(n) = (0, n), \quad p_1(m, n) = m, \quad p_2(m, n) = n $$
sono omomorfismi, con $p_1 \iota_1 = \mathrm{id}$, $p_2 \iota_2 = \mathrm{id}$ e $\iota_1 p_1 + \iota_2 p_2 = \mathrm{id}$.

Per una famiglia infinita $(M_i)_{i \in I}$ ci sono due costruzioni. Il *prodotto diretto* $\prod_i M_i$ è l'insieme di tutte le famiglie $(m_i)_{i \in I}$. La somma diretta $\bigoplus_i M_i$ è il sottomodulo delle famiglie con solo un numero finito di $m_i \neq 0$. Per una famiglia finita le due coincidono. Il modulo dei polinomi $R[x]$ è la somma diretta di un numero numerabile di copie di $R$, una per ogni potenza di $x$. Il modulo delle serie formali di potenze $R[[x]]$ è il prodotto diretto.

## Somme dirette interne

Spesso un modulo è la somma diretta di due suoi sottomoduli. Il criterio è quello di A2 per i sottospazi.

::: proposition prop:modh-internal (Somme dirette interne)
Siano $N$ e $K$ sottomoduli di $M$ con $N + K = M$ e $N \cap K = 0$. Allora $\alpha: N \oplus K \to M$, $\alpha(n, k) = n + k$, è un isomorfismo. Ogni $m \in M$ è $n + k$ per un'unica coppia $n \in N$, $k \in K$.
:::

::: proof
L'applicazione $\alpha$ è un omomorfismo ed è suriettiva poiché $N + K = M$. Se $\alpha(n, k) = 0$, allora $n = -k$ appartiene a $N \cap K = 0$, quindi $n = k = 0$. Quindi $\alpha$ è iniettiva (@prop:modh-kernel-image). L'ultima frase riformula il fatto che $\alpha$ è una biiezione.
:::

::: lean prop:modh-internal
:::

Quando $N + K = M$ e $N \cap K = 0$ scriviamo $M = N \oplus K$ e parliamo di somma diretta interna. Allora $K$ è un *complemento* di $N$, e $N$ è un *addendo diretto* di $M$.

::: example ex:modh-z6 (Gli interi modulo 6)
In $\mathbb{Z}/6$ sia $N = \{0, 3\}$ e $K = \{0, 2, 4\}$. Sono sottomoduli, $N \cap K = 0$, e $N + K$ ha $2 \cdot 3 = 6$ elementi, quindi $N + K = \mathbb{Z}/6$. Quindi $\mathbb{Z}/6 = N \oplus K \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$. La @fig:modh-direct-sum dispone i sei elementi in una griglia. Questo è il teorema cinese dei resti del Capitolo 7 nel linguaggio dei moduli.
:::

::: figure fig:modh-direct-sum {fig=a4-modh-direct-sum width=0.55}
Gli elementi di $\mathbb{Z}/6$ in una griglia con due righe e tre colonne. Ogni elemento $x$ si trova nella riga corrispondente alla sua parte in $N = \{0, 3\}$ e nella colonna corrispondente alla sua parte in $K = \{0, 2, 4\}$, quindi $x$ è la somma dell'etichetta di riga e dell'etichetta di colonna.
:::

## Addendi diretti

Su un campo ogni sottospazio ha un complemento (A2, Capitolo 4). Su un anello questo non vale.

::: example ex:modh-not-summand (Sottomoduli senza complemento)
1. Il sottomodulo $2\mathbb{Z}$ di $\mathbb{Z}$ non ha complemento. Un complemento $K$ sarebbe un sottogruppo non nullo, poiché $2\mathbb{Z} \neq \mathbb{Z}$, quindi $K = k\mathbb{Z}$ con $k \neq 0$. Allora $2k \in 2\mathbb{Z} \cap K$, e $2k \neq 0$.
2. Il sottomodulo $\{0, 2\}$ di $\mathbb{Z}/4$ non ha complemento. Gli unici sottomoduli di $\mathbb{Z}/4$ sono $0$, $\{0, 2\}$ e $\mathbb{Z}/4$, e nessuno di loro interseca $\{0, 2\}$ in $0$ e insieme a esso ha per somma $\mathbb{Z}/4$.
:::

La proposizione seguente caratterizza un addendo diretto tramite un'applicazione che torna su di esso.

::: proposition prop:modh-summand (Addendi diretti e proiezioni)
Un sottomodulo $N$ di $M$ è un addendo diretto di $M$ esattamente quando esiste un omomorfismo $p: M \to N$ con $p(n) = n$ per ogni $n \in N$. Allora $M = N \oplus \ker p$.
:::

::: proof
Se $M = N \oplus K$, scriviamo $m = n + k$ e poniamo $p(m) = n$. Questa applicazione è ben definita per la @prop:modh-internal, è un omomorfismo, e $p(n) = n$ per $n \in N$. Viceversa, dato $p$, poniamo $K = \ker p$. Ogni $m$ è $p(m) + (m - p(m))$, con $p(m) \in N$ e $p(m - p(m)) = p(m) - p(m) = 0$. Quindi $N + K = M$. Se $n \in N \cap K$, allora $n = p(n) = 0$. Quindi $M = N \oplus K$.
:::

::: lean prop:modh-summand
:::

Una somma diretta è determinata anche dalle sue applicazioni in entrata e in uscita. Un omomorfismo $M \oplus N \to P$ è una coppia di omomorfismi $M \to P$ e $N \to P$, e un omomorfismo $P \to M \oplus N$ è una coppia $P \to M$ e $P \to N$. In simboli,
$$ \begin{gathered} \operatorname{Hom}_R(M \oplus N, P) \cong \operatorname{Hom}_R(M, P) \oplus \operatorname{Hom}_R(N, P), \\ \operatorname{Hom}_R(P, M \oplus N) \cong \operatorname{Hom}_R(P, M) \oplus \operatorname{Hom}_R(P, N) . \end{gathered} $$
La prima applicazione è $\varphi \mapsto (\varphi\iota_1, \varphi\iota_2)$ e la seconda è $\psi \mapsto (p_1\psi, p_2\psi)$.

::: check chk:modh-direct-sums
1. Scrivi $\mathbb{Z}/10$ come somma diretta interna di due sottomoduli non nulli.
2. L'insieme $\{(a, a) : a \in \mathbb{Z}\}$ è un addendo diretto di $\mathbb{Z}^2$? Dai un complemento o dimostra che non esiste.
3. È vero che $\mathbb{Z}/4 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$?
:::
