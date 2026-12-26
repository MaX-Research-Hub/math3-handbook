---
title: Elementi invertibili e idempotenti degli interi modulo n
source: content/A4-rings/07-chinese-remainder-rings/06-rcrt-zn.md
source_hash: "34e8980a"
translator: agent
reviewed_by: ""
---

Sia $n \geq 2$ con scomposizione in primi $n = p_1^{k_1} p_2^{k_2} \cdots p_r^{k_r}$, con $r$ primi distinti. Le potenze prime $p_i^{k_i}$ sono a due a due coprime, quindi il @cor:rcrt-f1 dà
$$ \mathbb{Z}/n \;\cong\; \mathbb{Z}/p_1^{k_1} \times \mathbb{Z}/p_2^{k_2} \times \dots \times \mathbb{Z}/p_r^{k_r} . $$ {#eq:rcrt-zn}
Con i risultati sui prodotti della @sec:rcrt-products, ogni questione su $\mathbb{Z}/n$ diventa una questione su $\mathbb{Z}/p^k$ per una potenza prima. Questa sezione trova gli elementi invertibili, gli idempotenti e le radici quadrate di $1$ in questo modo.

## Gli elementi invertibili

Per il punto 1 della @prop:rcrt-units-product, l'@eq:rcrt-zn dà un isomorfismo di gruppi
$$ (\mathbb{Z}/n)^\times \;\cong\; (\mathbb{Z}/p_1^{k_1})^\times \times \dots \times (\mathbb{Z}/p_r^{k_r})^\times . $$ {#eq:rcrt-units-zn}
A3 ha dimostrato questo fatto per due fattori coprimi, usando solo i gruppi (@cor:sdp-units-crt). Qui segue dalla struttura ad anello. Un intero è coprimo con $p^k$ esattamente quando $p$ non lo divide, quindi $\mathbb{Z}/p^k$ ha $p^k - p^{k-1}$ elementi invertibili. Contiamo gli elementi di entrambi i membri dell'@eq:rcrt-units-zn:
$$ \varphi(n) = \prod_{i=1}^{r} p_i^{k_i - 1}(p_i - 1) . $$
Questa è la formula di F1 per la funzione di Eulero, ora con una dimostrazione tramite anelli.

La @fig:rcrt-units-grid mostra il caso $n = 21$. Una classe è un elemento invertibile esattamente quando il suo resto modulo $3$ è un elemento invertibile e il suo resto modulo $7$ è un elemento invertibile.

::: figure fig:rcrt-units-grid {fig=a4-rcrt-units-grid width=0.9}
Le classi di $\mathbb{Z}/21$ in una griglia, con le righe per i resti modulo $3$ e le colonne per i resti modulo $7$. Le caselle evidenziate sono i $12$ elementi invertibili. Riempiono il blocco delle righe $1$, $2$ e delle colonne da $1$ a $6$, che è $(\mathbb{Z}/3)^\times \times (\mathbb{Z}/7)^\times$.
:::

A3, Capitolo 8, ha trovato il gruppo $(\mathbb{Z}/p^k)^\times$ per ogni potenza prima (@prop:fab-units-structure). Per un primo dispari è ciclico di ordine $p^{k-1}(p - 1)$. Per $p = 2$ è banale per $k = 1$, ciclico di ordine $2$ per $k = 2$, e $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$ per $k \geq 3$. Con l'@eq:rcrt-units-zn questo dà la struttura di ogni $(\mathbb{Z}/n)^\times$. Per esempio,
$$ (\mathbb{Z}/21)^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad (\mathbb{Z}/40)^\times \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/4 . $$
La @cor:fab-units-cyclic dice quali di questi gruppi sono ciclici.

## Gli idempotenti

::: proposition prop:rcrt-idempotents-zn (Gli idempotenti degli interi modulo n)
Sia $n \geq 2$ con $r$ fattori primi distinti. Allora $\mathbb{Z}/n$ ha esattamente $2^r$ idempotenti. Sia $p^k$ la potenza esatta di un primo $p$ in $n$. Per ogni insieme $S$ di fattori primi di $n$ c'è esattamente un idempotente $e$, con $e \equiv 1$ modulo $p^k$ per $p$ in $S$ e $e \equiv 0$ modulo $p^k$ per gli altri $p$.
:::

::: proof
Supponiamo prima che $n = p^k$. Se $e^2 \equiv e \pmod{p^k}$, allora $p^k$ divide $e(e - 1)$. Gli interi $e$ ed $e - 1$ sono coprimi, quindi $p$ divide al più uno di essi, e $p^k$ divide quello. Quindi $e \equiv 0$ oppure $e \equiv 1$, e $\mathbb{Z}/p^k$ ha solo gli idempotenti $0$ e $1$.

Per un $n$ generale, un idempotente del prodotto @eq:rcrt-zn è una tupla di idempotenti (@prop:rcrt-units-product). Ogni posizione è $0$ o $1$, e le posizioni con $1$ formano l'insieme $S$. Queste tuple sono $2^r$.
:::

Quindi il numero di idempotenti dipende solo dal numero di fattori primi, non dalle loro potenze. Per $n = 30$ ce ne sono $2^3 = 8$, i vertici della @fig:rcrt-idempotents. Per $n = 12 = 4 \cdot 3$ ce ne sono $4$: i numeri $0$, $1$, $4$ e $9$. Qui $9 \equiv 1 \pmod 4$ e $9 \equiv 0 \pmod 3$. Con la @prop:rcrt-idempotent-split, ogni idempotente spezza $\mathbb{Z}/n$ in due fattori, e gli idempotenti $e_i$ con un solo $1$ lo spezzano negli $r$ fattori dell'@eq:rcrt-zn.

## Radici quadrate di uno

Un campo ha solo le due radici quadrate $1$ e $-1$ di $1$, poiché $x^2 - 1 = (x - 1)(x + 1)$ e un campo non ha divisori dello zero. In $\mathbb{Z}/n$ possono ce ne essere più. La @fig:rcrt-square-roots mostra le quattro radici quadrate di $1$ in $\mathbb{Z}/15$.

::: figure fig:rcrt-square-roots {fig=a4-rcrt-square-roots width=0.8}
La griglia di $\mathbb{Z}/15$ come nella @fig:rcrt-opening. Le caselle evidenziate contengono $1$, $4$, $11$ e $14$, i cui quadrati sono $1$. Si trovano dove le righe $1$ e $2$ incontrano le colonne $1$ e $4$, poiché $\pm 1$ sono le radici quadrate di $1$ modulo $3$ e modulo $5$.
:::

::: proposition prop:rcrt-square-roots (Il numero di radici quadrate di uno)
Sia $n = 2^{k_0} p_1^{k_1} \cdots p_r^{k_r}$ con primi dispari $p_1, \dots, p_r$, $r \geq 0$ e $k_0 \geq 0$. Il numero di $x$ in $\mathbb{Z}/n$ con $x^2 = 1$ è $2^r c$, dove $c = 1$ per $k_0 \leq 1$, $c = 2$ per $k_0 = 2$, e $c = 4$ per $k_0 \geq 3$.
:::

::: proof
Per l'@eq:rcrt-zn, $x^2 = 1$ in $\mathbb{Z}/n$ esattamente quando $x^2 = 1$ in ogni fattore. Quindi il numero di radici quadrate di $1$ è il prodotto dei numeri per i fattori.

Sia $p$ un primo dispari. Se $x^2 \equiv 1 \pmod{p^k}$, allora $p^k$ divide $(x - 1)(x + 1)$. I due fattori differiscono di $2$, quindi il primo dispari $p$ divide al più uno di essi, e $p^k$ divide quello. Quindi $x \equiv \pm 1$, e queste sono due classi diverse. Per $p = 2$, le radici quadrate di $1$ sono gli elementi di ordine al più $2$ in $(\mathbb{Z}/2^k)^\times$. Per la @prop:fab-units-structure ce n'è $1$ per $k = 1$, ce ne sono $2$ per $k = 2$, e ce ne sono $4$ per $k \geq 3$, gli elementi di ordine al più $2$ in $\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$.
:::

Per $n = 15$ il conteggio è $2^2 = 4$, e per $n = 8$ è $4$: i numeri $1$, $3$, $5$ e $7$. Per $n$ dispari le radici quadrate di $1$ e gli idempotenti corrispondono. Se $e$ è idempotente, allora $u = 2e - 1$ ha $u^2 = 4e^2 - 4e + 1 = 1$. Viceversa, $e = (1 + u)/2$, poiché $2$ è un elemento invertibile modulo un $n$ dispari.

Una radice quadrata di $1$ diversa da $\pm 1$ spezza $n$. Se $u^2 \equiv 1$ e $u \not\equiv \pm 1 \pmod n$, allora $n$ divide $(u - 1)(u + 1)$ ma nessuno dei due fattori. Quindi $\gcd(u - 1, n)$ è un fattore di $n$ diverso da $1$ e $n$. Per $n = 15$ e $u = 4$ questo dà $\gcd(3, 15) = 3$. Diversi metodi per scomporre grandi interi cercano un tale $u$.

::: check chk:rcrt-zn
1. Scrivi $(\mathbb{Z}/45)^\times$ come prodotto di gruppi ciclici, e trova $\varphi(45)$.
2. Elenca gli idempotenti di $\mathbb{Z}/36$.
3. Quante radici quadrate di $1$ ci sono in $\mathbb{Z}/24$? Elencale.
:::
