---
title: Domini a fattorizzazione unica
source: content/A4-rings/04-factorization-domains/05-ufd-ufd.md
source_hash: "c2794991"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale dell'aritmetica (@thm:fundamental-theorem-arithmetic) ha due parti: ogni intero $n \geq 2$ è un prodotto di primi, e il prodotto è unico a meno dell'ordine. In un dominio, «a meno dell'ordine» diventa «a meno dell'ordine e degli associati», poiché $6 = 2 \cdot 3 = (-2)(-3)$.

## La definizione

::: definition def:ufd-ufd (Dominio a fattorizzazione unica)
Un **dominio a fattorizzazione unica**, o UFD, è un dominio $R$ con due proprietà.

1. Ogni elemento non nullo $a$ di $R$ che non è un elemento invertibile è un prodotto $a = p_1 p_2 \cdots p_n$ di elementi irriducibili.
2. Se anche $a = q_1 q_2 \cdots q_m$ con $q_j$ irriducibili, allora $m = n$ e, dopo un riordinamento dei $q_j$, si ha $q_i \sim p_i$ per ogni $i$.
:::

::: lean def:ufd-ufd
:::

$\mathbb{Z}$ è un UFD per F1, e $F[x]$ è un UFD per la @prop:minp-unique-factorization. L'anello $\mathbb{Z}[\sqrt{-5}]$ soddisfa il punto 1, poiché la norma di un fattore è minore della norma del prodotto (@exr:ufd-factor-length). Non soddisfa il punto 2, per la @prop:ufd-sqrt-minus-five.

In un UFD, si raggruppano i fattori associati. Si sceglie un elemento irriducibile da ciascuna classe di associati, come nell'@ex:ufd-associates. Allora ogni elemento non nullo $a$ è
$$ a = u \, p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k} $$
con un elemento invertibile $u$, irriducibili scelti $p_j$, tutti distinti, ed esponenti $e_j \geq 1$, e questa forma è unica a meno dell'ordine dei fattori.

## Gli elementi irriducibili sono primi

Una volta che le scomposizioni esistono, la fattorizzazione unica equivale al lemma di Euclide.

::: proposition prop:ufd-ufd-irreducible-prime (Gli elementi irriducibili di un UFD sono primi)
In un UFD ogni elemento irriducibile è primo.
:::

::: proof
Sia $p$ irriducibile e $p \mid ab$, quindi $ab = pc$. Se $a = 0$ oppure $b = 0$, allora $p$ divide quell'elemento. Se $a$ è un elemento invertibile, allora $p \mid b = a^{-1}pc$, e il caso di un elemento invertibile $b$ è analogo. Altrimenti si scompongono $a$, $b$ e $c$ in irriducibili (senza fattori se $c$ è un elemento invertibile). Allora
$$ (a_1 \cdots a_r)(b_1 \cdots b_s) = p \, (c_1 \cdots c_t) , $$
a meno di un fattore invertibile, che si assorbe in uno degli irriducibili. Entrambi i membri sono scomposizioni di $ab$, quindi $p$ è associato a uno degli $a_i$ o a uno dei $b_j$. Allora $p$ divide $a$ oppure $b$.
:::

::: lean prop:ufd-ufd-irreducible-prime
:::

::: proposition prop:ufd-prime-criterion (Un criterio per la fattorizzazione unica)
Sia $R$ un dominio in cui ogni elemento non nullo e non invertibile è un prodotto di elementi irriducibili, e ogni elemento irriducibile è primo. Allora $R$ è un UFD.
:::

::: proof
Dimostriamo il punto 2 della @def:ufd-ufd per induzione su $n$. Sia $p_1 \cdots p_n = q_1 \cdots q_m$ con tutti i fattori irriducibili. Allora $p_n$ è primo e divide il prodotto dei $q_j$. Quindi divide uno di essi e, dopo un riordinamento, $p_n \mid q_m$. Poiché $q_m$ è irriducibile e $p_n$ non è un elemento invertibile, $q_m = u p_n$ con $u$ elemento invertibile. Si cancella $p_n$:
$$ p_1 \cdots p_{n-1} = (u q_1) q_2 \cdots q_{m-1} . $$
Se $n = 1$, il membro di sinistra è $1$, quindi $m = 1$, poiché un prodotto di irriducibili non è un elemento invertibile. Altrimenti si applica l'ipotesi induttiva, poiché $uq_1$ è irriducibile.
:::

::: lean prop:ufd-prime-criterion
:::

In un UFD esistono i MCD (@exr:ufd-lcm). Se $a = u \prod p_j^{e_j}$ e $b = v \prod p_j^{f_j}$, con esponenti $0$ ammessi, allora $\gcd(a, b) = \prod p_j^{\min(e_j, f_j)}$, come per gli interi in F1.

## Catene di ideali principali

Per mostrare che un dominio a ideali principali è un UFD, serve che le scomposizioni esistano. Se si continua a scomporre un elemento, prima o poi ci si deve fermare. In termini di ideali, ogni fattore proprio dà un ideale principale più grande, quindi la questione è se una catena di ideali sempre più grandi possa continuare all'infinito.

::: lemma lem:ufd-ascending-principal (Catene ascendenti in un dominio a ideali principali)
Sia $R$ un dominio a ideali principali e siano $I_1 \subseteq I_2 \subseteq I_3 \subseteq \cdots$ ideali di $R$. Allora esiste un $n$ tale che $I_m = I_n$ per ogni $m \geq n$.
:::

::: proof
Sia $I$ l'unione di tutti gli $I_k$. È un ideale: se $a \in I_k$ e $b \in I_l$, allora entrambi appartengono a $I_{\max(k, l)}$, quindi $a - b$ e $ra$ appartengono a $I$. Poiché $R$ è un dominio a ideali principali, $I = (d)$. Il generatore $d$ appartiene a uno degli $I_n$. Allora per $m \geq n$,
$$ I = (d) \subseteq I_n \subseteq I_m \subseteq I , $$
quindi $I_m = I_n$.
:::

::: lean lem:ufd-ascending-principal
:::

In $\mathbb{Z}$ una catena di ideali principali termina perché ogni passo proprio divide il generatore per un numero maggiore di 1. La @fig:ufd-chain mostra una catena di questo tipo.

::: figure fig:ufd-chain {fig=a4-ufd-chain width=0.9}
La catena di ideali principali $(360) \subset (120) \subset (40) \subset (20) \subset (10) \subset (5) \subset (1)$ di $\mathbb{Z}$. Ogni passo divide il generatore per un primo, indicato a destra. Ogni riga contrassegna gli elementi positivi dell'ideale fino a 360, quindi ogni riga ha più contrassegni della precedente. La catena termina in $(1) = \mathbb{Z}$ dopo sei passi, uno per ogni fattore primo di $360 = 2^3 \cdot 3^2 \cdot 5$.
:::

## Un dominio a ideali principali è un UFD

::: theorem thm:ufd-pid-ufd (Un dominio a ideali principali è un UFD)
Ogni dominio a ideali principali è un dominio a fattorizzazione unica.
:::

::: proof
Per prima cosa, ogni elemento non nullo e non invertibile $a$ è un prodotto di irriducibili. Supponiamo che $a_0$ sia un elemento non nullo e non invertibile che non è un prodotto di questo tipo. Allora $a_0$ non è irriducibile, quindi $a_0 = bc$ con $b$ e $c$ non invertibili. Se $b$ e $c$ fossero entrambi prodotti di irriducibili, lo sarebbe anche $a_0$. Quindi uno di essi, diciamo $a_1$, non lo è. Allora $(a_0) \subseteq (a_1)$, e l'inclusione è propria: se $(a_0) = (a_1)$, allora $a_0 \sim a_1$ per la @prop:ufd-associates-ideal, e l'altro fattore sarebbe un elemento invertibile. Si ripete con $a_1$ al posto di $a_0$, e così via. Si ottiene una catena $(a_0) \subsetneq (a_1) \subsetneq (a_2) \subsetneq \cdots$ che non termina mai, in contraddizione con il @lem:ufd-ascending-principal.

In secondo luogo, ogni elemento irriducibile è primo, per la @prop:ufd-pid-irreducible-maximal. Quindi $R$ è un UFD per la @prop:ufd-prime-criterion.
:::

::: lean thm:ufd-pid-ufd
:::

Con il @thm:ufd-euclidean-pid si ottiene la catena di classi di domini nella @fig:ufd-hierarchy:
$$ \text{campi} \subset \text{domini euclidei} \subset \text{PID} \subset \text{UFD} \subset \text{domini} . $$
Ogni inclusione è stretta. L'anello $\mathbb{Z}$ è euclideo e non è un campo. L'anello $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ è un dominio a ideali principali e non è euclideo. L'anello $\mathbb{Z}[x]$ è un dominio a fattorizzazione unica e non è un dominio a ideali principali: il Capitolo 5 dimostra che $R[x]$ è un dominio a fattorizzazione unica quando $R$ lo è, e $(2, x)$ non è principale. L'anello $\mathbb{Z}[\sqrt{-5}]$ è un dominio d'integrità e non è un dominio a fattorizzazione unica.

::: figure fig:ufd-hierarchy {fig=a4-ufd-hierarchy width=0.9}
Le classi di domini come scatole annidate, dai campi all'interno fino a tutti i domini all'esterno. Ogni strato riporta esempi che vi appartengono e non appartengono ad alcuna classe più piccola. I campi contengono $\mathbb{Q}$ e $\mathbb{F}_p$, e i domini euclidei contengono $\mathbb{Z}$, $F[x]$ e $\mathbb{Z}[i]$. I domini a ideali principali contengono $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$, gli UFD contengono $\mathbb{Z}[x]$ e $F[x, y]$, e i domini contengono $\mathbb{Z}[\sqrt{-5}]$.
:::

::: check chk:ufd-ufd
1. Scrivi la scomposizione di $-360$ in $\mathbb{Z}$ nella forma $u \, p_1^{e_1} \cdots p_k^{e_k}$.
2. Scomponi $x^4 - 1$ in irriducibili in $\mathbb{Q}[x]$, in $\mathbb{R}[x]$ e in $\mathbb{C}[x]$.
3. In $\mathbb{Z}$, trova una catena di ideali principali che parta da $(72)$, termini in $\mathbb{Z}$ e abbia il maggior numero possibile di passi.
4. Usa gli esponenti per trovare $\gcd(x^3 - x, x^3 + x^2)$ in $\mathbb{Q}[x]$.
:::
