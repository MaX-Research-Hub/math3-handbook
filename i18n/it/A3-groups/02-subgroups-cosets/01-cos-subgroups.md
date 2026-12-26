---
title: Sottogruppi
source: content/A3-groups/02-subgroups-cosets/01-cos-subgroups.md
source_hash: "5c3cf8cb"
translator: agent
reviewed_by: ""
---

Le quattro rotazioni $e$, $r$, $r^2$, $r^3$ di un quadrato formano un gruppo tutto loro dentro $D_4$. Il prodotto di due rotazioni è una rotazione, l'inversa di una rotazione è una rotazione e l'identità è una rotazione. Le quattro riflessioni non formano un gruppo: il prodotto di due riflessioni è una rotazione. La @fig:cos-opening disegna tutti i gruppi che vivono in questo modo dentro $D_4$. Questa sezione li definisce e dà un breve criterio per verificarli.

## La definizione

::: definition def:cos-subgroup (Sottogruppo)
Un sottoinsieme $H$ di un gruppo $G$ è un **sottogruppo** di $G$ quando contiene $e$, il prodotto $ab$ di qualsiasi $a$, $b$ in $H$ e l'inverso $a^{-1}$ di qualsiasi $a$ in $H$. Scriviamo $H \le G$.
:::

Un sottogruppo è un gruppo rispetto all'operazione di $G$, ristretta a $H$. Il prodotto cade in $H$, l'associatività vale in $H$ perché vale in $G$, e $H$ contiene l'identità e gli inversi di $G$. Ogni gruppo $G$ ha i due sottogruppi $\{e\}$, il [sottogruppo banale]{.idx}, e $G$ stesso. Un sottogruppo diverso da $G$ è un [sottogruppo proprio]{.idx}. La relazione $\le$ è transitiva: se $K \le H$ e $H \le G$, allora $K \le G$.

::: example ex:cos-first-subgroups (Sottogruppi nei gruppi del Capitolo 1)
1. Le rotazioni $\{e, r, \dots, r^{n-1}\}$ formano un sottogruppo di $D_n$ di ordine $n$. Lo stesso vale per $\{e, s\}$ per ogni riflessione $s$, poiché $s^2 = e$.
2. Per ogni intero $n$, i multipli di $n$ formano il sottogruppo $n\mathbb{Z} = \{\dots, -2n, -n, 0, n, 2n, \dots\}$ di $\mathbb{Z}$. Una somma di due multipli di $n$ è un multiplo di $n$, così come il negativo di un multiplo. In particolare $0\mathbb{Z} = \{0\}$ e $1\mathbb{Z} = \mathbb{Z}$.
3. Le matrici di determinante 1 formano il sottogruppo $\mathrm{SL}_n(F)$ di $\mathrm{GL}_n(F)$. Per la regola del prodotto (@thm:det-product), $\det(AB) = \det A \det B = 1$ e $\det(A^{-1}) = 1/\det A = 1$ quando $\det A = \det B = 1$.
4. La catena $\mathbb{Z} \le \mathbb{Q} \le \mathbb{R}$ vale rispetto all'addizione, e $\{1, -1\} \le \mathbb{Q}^\times \le \mathbb{R}^\times$ rispetto alla moltiplicazione.
5. In $\mathbb{Z}/12$ l'insieme $\{0, 4, 8\}$ è un sottogruppo: $4 + 4 = 8$, $4 + 8 = 0$, $8 + 8 = 4$, e $4$ e $8$ sono inversi l'uno dell'altro.
:::

Ecco degli insiemi che non funzionano. Gli interi dispari non sono un sottogruppo di $\mathbb{Z}$: $1 + 1 = 2$ è pari, e $0$ manca. I numeri naturali $\{0, 1, 2, \dots\}$ contengono $0$ e tutte le somme, ma non il negativo $-1$ di $1$. L'insieme delle riflessioni di $D_n$ non contiene l'identità. L'insieme $\{1, -1\}$ è un sottogruppo di $\mathbb{R}^\times$, ma non è un sottogruppo di $\mathbb{R}$ rispetto all'addizione, poiché le operazioni sono diverse. Un sottogruppo usa sempre l'operazione del gruppo più grande.

## Il criterio per i sottogruppi

Le tre condizioni della @def:cos-subgroup si fondono in una sola.

::: proposition prop:cos-subgroup-test (Criterio per i sottogruppi)
Un sottoinsieme $H$ di un gruppo $G$ è un sottogruppo esattamente quando $H$ non è vuoto e $ab^{-1} \in H$ per ogni $a$ e $b$ in $H$.
:::

::: proof
Un sottogruppo contiene $e$, quindi non è vuoto, e con $a$ e $b$ contiene $b^{-1}$ e poi $ab^{-1}$. Viceversa, sia $H$ non vuoto con $ab^{-1} \in H$ per ogni $a$, $b$ in $H$. Scegliamo $a$ in $H$. Allora $e = aa^{-1} \in H$. Per $b$ in $H$, $b^{-1} = eb^{-1} \in H$. Per $a$, $b$ in $H$, sappiamo ora che $b^{-1} \in H$, quindi $ab = a(b^{-1})^{-1} \in H$.
:::

In un gruppo scritto con $+$, il criterio dice: $H$ non è vuoto e $a - b \in H$ per ogni $a$, $b$ in $H$. Con esso, $n\mathbb{Z}$ è un sottogruppo in una riga: $na - nb = n(a - b)$.

Per un insieme finito gli inversi non vanno controllati, come è avvenuto per la chiusura delle permutazioni nel Capitolo 1.

::: proposition prop:cos-finite-subgroup (Criterio per i sottogruppi finiti)
Un sottoinsieme finito non vuoto $H$ di un gruppo è un sottogruppo esattamente quando $ab \in H$ per ogni $a$ e $b$ in $H$.
:::

::: proof
Un sottogruppo è chiuso rispetto ai prodotti. Viceversa, sia $H$ finito, non vuoto e chiuso rispetto ai prodotti, e sia $a \in H$. Le potenze $a, a^2, a^3, \dots$ stanno tutte in $H$, che è finito, quindi due di esse sono uguali, $a^i = a^j$ con $i < j$. Allora $a^{j-i} = e$, quindi $e \in H$, e $a$ ha ordine finito $m$. Il suo inverso $a^{-1} = a^{m-1}$ è $e$ quando $m = 1$ e una potenza di $a$ quando $m \ge 2$. Quindi $a^{-1} \in H$.
:::

Il criterio non vale per insiemi infiniti: l'insieme $\{1, 2, 3, \dots\}$ è chiuso rispetto all'addizione, ma non è un sottogruppo di $\mathbb{Z}$. L'@exr:cos-finite-order-test trova la condizione esatta.

## Intersezioni

::: proposition prop:cos-intersection (Intersezioni di sottogruppi)
L'intersezione di qualsiasi famiglia non vuota di sottogruppi di un gruppo $G$ è un sottogruppo di $G$.
:::

::: proof
Sia $H$ l'intersezione. Ogni sottogruppo della famiglia contiene $e$, quindi $e \in H$. Se $a$, $b$ stanno in $H$, allora stanno in ogni sottogruppo della famiglia, e così anche $ab^{-1}$. Quindi $ab^{-1} \in H$, e $H$ è un sottogruppo per la @prop:cos-subgroup-test.
:::

Ad esempio, $4\mathbb{Z} \cap 6\mathbb{Z}$ è l'insieme degli interi divisibili sia per 4 sia per 6, che è $12\mathbb{Z}$, poiché $12$ è il minimo comune multiplo. In $D_4$, i sottogruppi $\{e, r^2, s, r^2 s\}$ e $\{e, r^2, rs, r^3 s\}$ si intersecano in $\{e, r^2\}$. Un'unione di sottogruppi è raramente un sottogruppo: $2\mathbb{Z} \cup 3\mathbb{Z}$ contiene $2$ e $3$ ma non $2 + 3 = 5$. L'@exr:cos-union mostra che l'unione di due sottogruppi è un sottogruppo solo quando uno di essi contiene l'altro.

::: check chk:cos-subgroups
1. $\{e, r^2, s, rs\}$ è un sottogruppo di $D_4$?
2. $\{0, 3, 6, 9\}$ è un sottogruppo di $\mathbb{Z}/12$? E $\{0, 3, 6\}$?
3. L'insieme delle matrici triangolari superiori con tutti $1$ sulla diagonale è un sottogruppo di $\mathrm{GL}_2(\mathbb{R})$?
:::
