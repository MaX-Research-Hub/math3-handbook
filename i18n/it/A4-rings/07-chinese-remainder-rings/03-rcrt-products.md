---
title: Prodotti di anelli
source: content/A4-rings/07-chinese-remainder-rings/03-rcrt-products.md
source_hash: "6cce171b"
translator: agent
reviewed_by: ""
---

Il teorema trasforma un anello quoziente in un prodotto di anelli. Questa sezione studia i prodotti in sé. Un prodotto è costruito dai suoi fattori in modo semplice, e i suoi elementi invertibili, ideali ed elementi idempotenti derivano da quelli dei fattori. Viceversa, un elemento idempotente diverso da $0$ e $1$ spezza un anello in un prodotto.

## L'anello prodotto

::: definition def:rcrt-product-ring (Prodotto di anelli)
Siano $R_1, \dots, R_k$ anelli. Il **prodotto di anelli** $R_1 \times \dots \times R_k$ è l'insieme delle tuple $(r_1, \dots, r_k)$ con $r_i \in R_i$, con le operazioni in ogni componente:
$$ (r_i) + (s_i) = (r_i + s_i), \qquad (r_i)(s_i) = (r_i s_i) . $$
Il suo elemento zero è $(0, \dots, 0)$ e la sua identità è $(1, \dots, 1)$.
:::

::: lean def:rcrt-product-ring
:::

Gli assiomi degli anelli valgono in ogni componente, quindi valgono per le tuple. Il prodotto è commutativo quando lo è ogni fattore. La proiezione $\pi_i \colon (r_1, \dots, r_k) \mapsto r_i$ è un omomorfismo suriettivo, con nucleo le tuple che hanno $0$ nella componente $i$.

Un prodotto ha una proprietà universale, come in A3 per i gruppi. Gli omomorfismi $f_i \colon S \to R_i$ danno un omomorfismo
$$ f \colon S \to R_1 \times \dots \times R_k, \qquad f(s) = (f_1(s), \dots, f_k(s)) , $$
e ogni omomorfismo nel prodotto ha questa forma, con $f_i = \pi_i \circ f$. L'applicazione $\varphi$ dell'@eq:rcrt-map è il caso in cui gli $f_i$ sono le applicazioni quoziente.

Un prodotto di due anelli non nulli non è mai un dominio. In $R \times S$,
$$ (1, 0) \cdot (0, 1) = (0, 0) , $$
e nessuno dei due fattori è nullo. Quindi $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ ha divisori dello zero, e $\mathbb{Q} \times \mathbb{Q}$ non è un campo, benché i suoi due fattori siano campi.

## Elementi invertibili, ideali ed elementi idempotenti

::: proposition prop:rcrt-units-product (Elementi invertibili, ideali ed elementi idempotenti di un prodotto)
Siano $R_1, \dots, R_k$ anelli commutativi, e sia $P = R_1 \times \dots \times R_k$.

1. Un elemento $(r_1, \dots, r_k)$ è un elemento invertibile di $P$ esattamente quando ogni $r_i$ è un elemento invertibile di $R_i$. Quindi $P^\times = R_1^\times \times \dots \times R_k^\times$ come gruppi.
2. Ogni ideale di $P$ ha la forma $I_1 \times \dots \times I_k$, con $I_i$ ideale di $R_i$.
3. Un elemento $(e_1, \dots, e_k)$ è idempotente esattamente quando ogni $e_i$ è idempotente in $R_i$.
:::

::: proof
1. Se $(r_i)(s_i) = (1, \dots, 1)$, allora $r_i s_i = 1$ in ogni componente, e viceversa. L'operazione di gruppo su $P^\times$ è il prodotto in ogni componente, che è il prodotto dei gruppi.
2. Un prodotto $I_1 \times \dots \times I_k$ di ideali è un ideale di $P$. Viceversa, sia $K$ un ideale di $P$, e sia $I_i = \pi_i(K)$. Ciascun $I_i$ è un ideale di $R_i$, poiché $\pi_i$ è suriettiva. Allora $K \subseteq I_1 \times \dots \times I_k$, poiché ogni componente di un elemento di $K$ appartiene a $I_i$. Sia $\epsilon_i$ la tupla con $1$ nella componente $i$ e $0$ nelle altre. Per $(r_1, \dots, r_k)$ in $K$, il prodotto $\epsilon_i (r_1, \dots, r_k)$ ha $r_i$ nella componente $i$ e $0$ nelle altre, e appartiene a $K$. Ora sia $(s_1, \dots, s_k)$ in $I_1 \times \dots \times I_k$. Per ogni $i$, un elemento di $K$ ha $s_i$ nella componente $i$, quindi la tupla con $s_i$ nella componente $i$ e $0$ nelle altre appartiene a $K$. La somma di queste $k$ tuple è $(s_1, \dots, s_k)$, quindi anche questa appartiene a $K$.
3. $(e_i)^2 = (e_i^2)$, che è uguale a $(e_i)$ esattamente quando $e_i^2 = e_i$ in ogni componente.
:::

::: lean prop:rcrt-units-product
:::

Il punto 2 dà i quozienti e gli ideali massimali. Il quoziente di $P$ per $I_1 \times \dots \times I_k$ è $R_1/I_1 \times \dots \times R_k/I_k$, per il primo teorema di isomorfismo usato con l'applicazione che riduce ogni componente. Questo quoziente è un campo esattamente quando un fattore $R_i/I_i$ è un campo e tutti gli altri fattori sono nulli. Quindi gli ideali massimali di $R \times S$ sono $M \times S$ e $R \times N$, con $M$ massimale in $R$ e $N$ massimale in $S$.

Il punto 3 conta gli elementi idempotenti. Un dominio $D$ ha solo gli elementi idempotenti $0$ e $1$: se $e^2 = e$, allora $e(1 - e) = 0$, quindi $e = 0$ oppure $e = 1$. Quindi un prodotto di $k$ domini ha esattamente $2^k$ elementi idempotenti, le tuple di zeri e uni. La @fig:rcrt-idempotents li mostra per $\mathbb{Z}/30 \cong \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/5$.

::: figure fig:rcrt-idempotents {fig=a4-rcrt-idempotents width=0.8}
Gli otto elementi idempotenti di $\mathbb{Z}/30$ ai vertici di un cubo. L'etichetta $abc$ di un vertice dà i resti dell'elemento idempotente modulo $2$, $3$ e $5$, ciascuno $0$ o $1$. Il vertice $000$ è $0$ e il vertice $111$ è $1$. I vertici $100$, $010$ e $001$ sono $15$, $10$ e $6$, gli elementi $e_i$ del teorema.
:::

Ogni elemento idempotente di $\mathbb{Z}/30$ è una somma di alcuni tra $15$, $10$ e $6$. Per esempio $25 = 15 + 10$ si trova in $110$, e $25^2 = 625 = 20 \cdot 30 + 25$.

## Spezzare un anello

Gli elementi idempotenti $(1, 0)$ e $(0, 1)$ di $R \times S$ portano i due fattori. Vale anche il viceversa: un elemento idempotente spezza un anello in due fattori.

::: proposition prop:rcrt-idempotent-split (Un elemento idempotente spezza un anello)
Sia $R$ un anello commutativo, e sia $e$ un elemento idempotente di $R$. Allora $1 - e$ è idempotente, $e(1 - e) = 0$, e
$$ R \cong R/(1 - e) \times R/(e) . $$
L'insieme $Re$ è un anello con identità $e$, isomorfo a $R/(1 - e)$. Se $e \neq 0, 1$, entrambi i fattori sono non nulli. Quindi $R$ è un prodotto di due anelli non nulli esattamente quando ha un elemento idempotente diverso da $0$ e $1$.
:::

::: proof
Abbiamo $(1 - e)^2 = 1 - 2e + e^2 = 1 - e$ e $e(1 - e) = e - e^2 = 0$. Gli ideali $(e)$ e $(1 - e)$ sono coprimi, poiché $e + (1 - e) = 1$. Il loro prodotto è $(e(1 - e)) = (0)$. Quindi il @thm:rcrt-crt dà $R \cong R/(1 - e) \times R/(e)$.

L'applicazione $R \to Re$, $r \mapsto re$, è additiva e rispetta i prodotti, poiché $(rs)e = (re)(se)$ quando $e^2 = e$. Manda $1$ in $e$, ed $e$ è l'identità di $Re$. È suriettiva, e il suo nucleo è l'insieme degli $r$ con $re = 0$. Ogni elemento di $(1 - e)$ soddisfa $r(1 - e)e = 0$, e se $re = 0$ allora $r = r(1 - e)$. Quindi il nucleo è $(1 - e)$, e $Re \cong R/(1 - e)$.

Sia $e \neq 0, 1$. Se $1 = r(1 - e)$, moltiplicando per $e$ si ottiene $e = r(1 - e)e = 0$, il che è falso. Quindi $(1 - e) \neq R$, e $R/(1 - e)$ non è nullo. Allo stesso modo $R/(e) \neq 0$, con i ruoli di $e$ e $1 - e$ scambiati. Per l'ultima frase, usiamo $(1, 0)$ in un verso e l'isomorfismo nell'altro.
:::

::: lean prop:rcrt-idempotent-split
:::

Quindi $R$ si spezza come $Re \times R(1 - e)$. L'insieme $Re$ non è un sottoanello di $R$ nel senso del Capitolo 1, poiché la sua identità $e$ non è l'identità $1$ di $R$. Ma è un anello di per sé.

::: example ex:rcrt-split-z6 (Spezzare gli interi modulo 6)
Gli elementi idempotenti di $\mathbb{Z}/6$ sono $0$, $1$, $3$ e $4$. Prendiamo $e = 3$. Allora $Re = \{0, 3\}$, con identità $3$, poiché $3 \cdot 3 = 9 = 3$. Questo anello è $\mathbb{Z}/2$. E $R(1 - e) = 4R = \{0, 2, 4\}$, con identità $4$, poiché $4 \cdot 2 = 2$ e $4 \cdot 4 = 4$. Questo anello è $\mathbb{Z}/3$. Ogni $r$ è $3r + 4r$, per esempio $5 = 3 + 2$, e in questo modo scriviamo $\mathbb{Z}/6$ come $\mathbb{Z}/2 \times \mathbb{Z}/3$.
:::

::: check chk:rcrt-products
1. Elenca gli elementi invertibili e gli elementi idempotenti di $\mathbb{Z} \times \mathbb{Z}/4$.
2. Trova tutti gli ideali di $\mathbb{Q} \times \mathbb{Q}$. Quali sono massimali?
3. Trova un elemento idempotente di $\mathbb{Z}/10$ diverso da $0$ e $1$, e spezza $\mathbb{Z}/10$ con esso.
:::
