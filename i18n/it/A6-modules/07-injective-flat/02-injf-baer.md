---
title: Il criterio di Baer
source: content/A6-modules/07-injective-flat/02-injf-baer.md
source_hash: "1073466f"
translator: agent
reviewed_by: ""
---

## Estensione dagli ideali

L'anello $\mathbb{Z}/4$ è un modulo iniettivo su se stesso? La definizione riguarda tutte le applicazioni iniettive $A \to B$, e non possiamo verificarle una per una. Baer dimostrò che basta prendere $B = R$ e $A$ un ideale. Gli ideali di $\mathbb{Z}/4$ sono $0$, $(2) = \{0, 2\}$ e $\mathbb{Z}/4$. Un'applicazione lineare $f: (2) \to \mathbb{Z}/4$ è determinata da $y = f(2)$, e $2y = f(4) = f(0) = 0$, quindi $y = 0$ oppure $y = 2$. Se $y = 0$, allora $f$ è la restrizione di $0$. Se $y = 2$, allora $f$ è la restrizione dell'identità. Così ogni applicazione da un ideale si estende a $\mathbb{Z}/4$, e il teorema seguente mostra che $\mathbb{Z}/4$ è iniettivo.

Il $\mathbb{Z}/4$-modulo $\mathbb{Z}/2$ invece non supera la verifica. L'applicazione $f: (2) \to \mathbb{Z}/2$ con $f(2) = 1$ è lineare, poiché $r \cdot 2 = 0$ in $\mathbb{Z}/4$ solo per $r$ pari. Un'estensione $g$ avrebbe $g(2) = 2g(1) = 0 \neq 1$.

::: theorem thm:injf-baer (Criterio di Baer)
Sia $R$ un anello ed $E$ un $R$-modulo sinistro. Allora $E$ è iniettivo esattamente quando, per ogni ideale sinistro $I$ di $R$, ogni applicazione $R$-lineare $f: I \to E$ si estende a un'applicazione $R$-lineare $R \to E$. Equivalentemente, per ogni $f$ di questo tipo esiste $e \in E$ con $f(a) = ae$ per ogni $a \in I$.
:::

::: lean thm:injf-baer
:::

Le due formulazioni della condizione coincidono, poiché un'applicazione $R$-lineare $g: R \to E$ è data da $r \mapsto r\,g(1)$. Quindi $g$ estende $f$ esattamente quando $e = g(1)$ soddisfa $f(a) = ae$ su $I$.

::: proof
La condizione è il caso $A = I$, $B = R$ della definizione, quindi ogni modulo iniettivo la soddisfa. Viceversa, supponiamo che la condizione valga. Sia $i: A \to B$ un'applicazione iniettiva e $f: A \to E$. Sostituiamo $A$ con $i(A)$, così che $A \subseteq B$ e $i$ sia l'inclusione.

Un'estensione parziale è una coppia $(C, h)$ formata da un sottomodulo $C$ con $A \subseteq C \subseteq B$ e un'applicazione lineare $h: C \to E$ che coincide con $f$ su $A$. Poniamo $(C, h) \leq (C', h')$ quando $C \subseteq C'$ e $h'$ coincide con $h$ su $C$. La coppia $(A, f)$ è un'estensione parziale. Sia $(C_k, h_k)$ una catena di estensioni parziali. L'unione $C$ dei $C_k$ è un sottomodulo, poiché due elementi qualsiasi di $C$ appartengono a un medesimo $C_k$. Poniamo $h(c) = h_k(c)$ per $c \in C_k$. Questo non dipende da $k$, poiché le $h_k$ coincidono dove si sovrappongono. Quindi $(C, h)$ è una limitazione superiore della catena. Per il lemma di Zorn (@thm:fld-zorn) esiste un'estensione parziale massimale $(C, h)$.

Supponiamo che $C \neq B$ e scegliamo $b \in B$ con $b \notin C$. L'insieme $I = \{r \in R : rb \in C\}$ è un ideale sinistro, e $\varphi(r) = h(rb)$ è un'applicazione lineare $I \to E$. Per la condizione esiste $e \in E$ con $h(rb) = re$ per ogni $r \in I$. Poniamo $C' = C + Rb$ e $h'(c + rb) = h(c) + re$. Questa definizione è ben posta: se $c + rb = c' + r'b$, allora $(r - r')b = c' - c \in C$, quindi $r - r' \in I$ e $h(c') - h(c) = h((r - r')b) = (r - r')e$. L'applicazione $h'$ è lineare e coincide con $h$ su $C$, quindi $(C', h')$ è un'estensione parziale più grande di $(C, h)$. È impossibile, dunque $C = B$ e $g = h$ estende $f$.
:::

La @fig:injf-zorn illustra la dimostrazione. Il lemma di Zorn non fornisce un metodo per trovare $g$. Per un $B$ finitamente generato, il passaggio da $C$ a $C + Rb$, applicato una volta per ogni generatore, produce $g$ in un numero finito di passi.

::: figure fig:injf-zorn {fig=a6-injf-zorn width=0.9}
La dimostrazione del criterio di Baer. Le estensioni parziali $(C, h)$ di $f: A \to E$ crescono all'interno di $B$, e l'unione di una catena di esse è un'estensione parziale. In un'estensione parziale massimale $(C, h)$, un elemento $b \notin C$ determina l'ideale $I = \{r : rb \in C\}$. Un elemento $e$ con $h(rb) = re$ su $I$ estende $h$ a $C + Rb$ con $h(c + rb) = h(c) + re$.
:::

## Moduli divisibili

Su $\mathbb{Z}$, la condizione di Baer è facile da leggere. Un ideale non nullo è $n\mathbb{Z}$ con $n \geq 1$, e un'applicazione $f: n\mathbb{Z} \to E$ è determinata da $d = f(n)$, che può essere qualsiasi elemento di $E$. Quest'applicazione si estende quando esiste $e$ tale che $ne = d$. Quindi $E$ è iniettivo quando ogni elemento di $E$ è divisibile per ogni $n \geq 1$.

::: definition def:injf-divisible (Modulo divisibile)
Sia $R$ un dominio d'integrità. Un $R$-modulo $D$ è un **modulo divisibile** se per ogni $d \in D$ e ogni $r \in R$ non nullo esiste $x \in D$ con $rx = d$, cioè se $rD = D$ per ogni $r \neq 0$. Un $\mathbb{Z}$-modulo divisibile è un gruppo divisibile.
:::

::: lean def:injf-divisible
:::

::: theorem thm:injf-pid-divisible (Iniettivo equivale a divisibile)
Sia $R$ un dominio d'integrità ed $E$ un $R$-modulo.

1. Se $E$ è iniettivo, allora $E$ è divisibile.
2. Se $R$ è un dominio a ideali principali ed $E$ è divisibile, allora $E$ è iniettivo.
:::

::: proof
1. Sia $d \in E$ e $r \neq 0$. Poiché $R$ è un dominio, $sr = 0$ solo per $s = 0$, quindi $f: Rr \to E$, $f(sr) = sd$, è un'applicazione lineare ben definita. Per il @thm:injf-baer esiste $e$ con $f(a) = ae$ su $Rr$. Per $a = r$ si ottiene $re = d$.

2. Sia $I$ un ideale e $f: I \to E$ lineare. Allora $I = (a)$ per un certo $a$. Se $a = 0$, l'applicazione $0$ estende $f$. Se $a \neq 0$, scegliamo $e$ con $ae = f(a)$. Allora $f(sa) = s f(a) = (sa)e$ per ogni $sa \in I$. Per il @thm:injf-baer, $E$ è iniettivo.
:::

::: lean thm:injf-pid-divisible
:::

::: example ex:injf-divisible-groups (Gruppi divisibili)
1. $\mathbb{Q}$ è divisibile, poiché $d = n(d/n)$. Lo sono anche $\mathbb{R}$, $\mathbb{C}$ e ogni spazio vettoriale su $\mathbb{Q}$.
2. $\mathbb{Q}/\mathbb{Z}$ è divisibile: $a/b + \mathbb{Z} = n\bigl(a/(bn) + \mathbb{Z}\bigr)$. Quindi $\mathbb{Q}$ e $\mathbb{Q}/\mathbb{Z}$ sono $\mathbb{Z}$-moduli iniettivi.
3. $\mathbb{Z}$ non è divisibile, poiché $1 \notin 2\mathbb{Z}$. Un gruppo finito $A \neq 0$ non è divisibile, poiché la moltiplicazione per $\lvert A \rvert$ è $0$ su $A$.
4. Per un campo $k$, il campo $k(x)$ delle funzioni razionali è un $k[x]$-modulo divisibile, e quindi è iniettivo.
:::

Il punto 2 del teorema richiede più di un dominio d'integrità. Su $k[x, y]$, per esempio, esistono moduli divisibili che non sono iniettivi [@lam1999, Sezione 3].

::: check chk:injf-baer
1. Usa il @thm:injf-baer per dimostrare che $\mathbb{Z}/9$ è un $\mathbb{Z}/9$-modulo iniettivo.
2. Quali tra $\mathbb{Z} \oplus \mathbb{Q}$, $\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$ e $\mathbb{Z}[1/2]$ sono $\mathbb{Z}$-moduli iniettivi?
3. Trova $n \geq 1$ e $d \in \mathbb{Z}/6$ tali che $nx = d$ non abbia soluzione in $\mathbb{Z}/6$.
:::
