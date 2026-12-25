---
title: Insiemi transitivi e i numeri naturali di von Neumann
source: content/F3-set-theory/02-relations-naturals/04-zrel-von-neumann.md
source_hash: "4841cd5d"
translator: agent
reviewed_by: ""
---

F1, Capitolo 11, ha mostrato che tutta l'aritmetica segue da un sistema di Peano, un insieme con un punto di partenza e una funzione successore che soddisfano tre assiomi (@def:peano-system). Ha detto anche che la teoria degli insiemi ne costruisce uno a partire dall'assioma dell'infinito. Questa sezione lo costruisce. Il punto di partenza è $\emptyset$ e il successore è l'operazione $S$ della Sezione 1.5.

## Il successore e i primi numeri naturali

::: definition def:zrel-successor (Successore)
Il *successore* di un insieme $x$ è l'insieme $S(x) = x \cup \{x\}$.
:::

::: lean def:zrel-successor
:::

$S(x)$ è un insieme per gli assiomi della coppia e dell'unione. I suoi elementi sono gli elementi di $x$ e $x$ stesso. Partendo da $\emptyset$, diamo un nome agli insiemi che $S$ produce:
$$ 0 = \emptyset, \quad 1 = S(0) = \{0\}, \quad 2 = S(1) = \{0, 1\}, \quad 3 = S(2) = \{0, 1, 2\}, \quad 4 = S(3) = \{0, 1, 2, 3\} . $$
Questi sono gli insiemi della @fig:zrel-opening. In ogni caso il numero $n$ è un insieme con $n$ elementi, e i suoi elementi sono i numeri che lo precedono. Quindi $n + 1 = S(n) = n \cup \{n\}$ aggiunge un elemento, $n$ stesso. Questa scelta è dovuta a von Neumann, e il Capitolo 3 la estende a tutti gli ordinali.

Gli insiemi $0, 1, 2, \dots$ hanno una proprietà che alla maggior parte degli insiemi manca. Ciascun elemento di $3$ è anche un sottoinsieme di $3$: $0 = \emptyset \subseteq 3$, $1 = \{0\} \subseteq 3$ e $2 = \{0, 1\} \subseteq 3$.

## Insiemi transitivi

::: definition def:zrel-transitive (Insieme transitivo)
Un insieme $x$ è un **insieme transitivo** se ogni elemento di un elemento di $x$ è un elemento di $x$: se $z \in y$ e $y \in x$, allora $z \in x$.
:::

::: lean def:zrel-transitive
:::

Il nome deriva dalla relazione $\in$: sugli elementi di un insieme transitivo, $z \in y \in x$ dà $z \in x$, una forma debole della transitività di F1 (@def:transitive). Altre due formulazioni della definizione sono utili. Un insieme $x$ è transitivo se e solo se ogni elemento di $x$ è un sottoinsieme di $x$, e se e solo se $\bigcup x \subseteq x$. Entrambe dicono di nuovo che gli elementi degli elementi di $x$ stanno in $x$.

Nelle immagini dell'appartenenza del Capitolo 1, un insieme è transitivo quando nessuna freccia vi entra dall'esterno: se $z \in y$ e $y$ sta nell'insieme, allora $z$ sta nell'insieme. La @fig:zrel-transitive mostra un insieme di ciascun tipo.

::: figure fig:zrel-transitive {fig=f3-zrel-transitive width=0.9}
Frecce di appartenenza: una freccia da $u$ a $v$ significa $u \in v$. A sinistra: l'insieme $3 = \{0, 1, 2\}$ con tutte le frecce tra i suoi elementi. Ogni freccia parte dall'interno del riquadro, quindi $3$ è transitivo. A destra: l'insieme $y = \{1, \{1\}\}$. Il suo elemento $1 = \{0\}$ ha l'elemento $0$, che non sta in $y$, quindi una freccia entra dall'esterno e $y$ non è transitivo.
:::

::: example ex:zrel-transitive-sets (Transitivo o meno)
1. $\emptyset$ è transitivo: non ha elementi, quindi la condizione è soddisfatta.
2. $\{\emptyset\}$ e $\{\emptyset, \{\emptyset\}\}$ sono transitivi, per una verifica di ciascun elemento.
3. $\{\{\emptyset\}\}$ non è transitivo: $\emptyset \in \{\emptyset\} \in \{\{\emptyset\}\}$, ma $\emptyset \notin \{\{\emptyset\}\}$.
4. $\{\emptyset, \{\{\emptyset\}\}\}$ non è transitivo, poiché il suo elemento $\{\{\emptyset\}\}$ ha l'elemento $\{\emptyset\}$, che manca.
:::

Il successore conserva questa proprietà. Se $x$ è transitivo e $z \in y \in S(x)$, allora $y \in x$ oppure $y = x$. Nel primo caso $z \in x$ poiché $x$ è transitivo, e nel secondo caso $z \in x$ direttamente. In entrambi i casi $z \in x \subseteq S(x)$. Quindi $S(x)$ è transitivo.

## L'insieme dei numeri naturali

I numeri naturali $0, 1, 2, \dots$ sono gli insiemi che otteniamo da $\emptyset$ con $S$. Per raccoglierli in un unico insieme usiamo gli insiemi induttivi della Sezione 1.5 (@def:zfc-inductive): insiemi che contengono $\emptyset$ e sono chiusi rispetto a $S$. L'assioma dell'infinito dice che ce n'è uno. Un insieme induttivo contiene tutti i naturali e può contenere anche altri insiemi. I naturali sono gli insiemi che stanno in ogni insieme induttivo.

::: definition def:zrel-omega (L'insieme omega)
L'insieme $\omega$ è l'intersezione di tutti gli insiemi induttivi:
$$ \omega = \{x \in I : x \in J \text{ per ogni insieme induttivo } J\} , $$
dove $I$ è un qualsiasi insieme induttivo. I suoi elementi sono i **naturali di von Neumann**, o *numeri naturali*.
:::

::: lean def:zrel-omega
:::

L'insieme non dipende da $I$: per due insiemi induttivi $I$ e $I'$, entrambe le versioni danno l'insieme degli $x$ che stanno in ogni insieme induttivo. La @fig:zrel-omega-inductive mostra l'idea. Ciascun insieme induttivo contiene la catena $0, 1, 2, \dots$ e forse altro, e la parte che tutti condividono è la catena.

::: figure fig:zrel-omega-inductive {fig=f3-zrel-omega-inductive width=0.9}
Tre insiemi induttivi $I_1$, $I_2$ e $I_3$. Ciascuno contiene la catena $0, 1, 2, \dots$ e qualche altro insieme, in grigio. La striscia colorata, dove tutti si sovrappongono, contiene solo la catena. L'intersezione di tutti gli insiemi induttivi è $\omega$.
:::

Ci servono due fatti su $\omega$. Primo, $\omega$ è induttivo. L'insieme $\emptyset$ sta in ogni insieme induttivo, quindi $\emptyset \in \omega$. Se $n \in \omega$, allora $n$ sta in ogni insieme induttivo $J$, quindi $S(n) \in J$ per ogni $J$, e $S(n) \in \omega$. Secondo, $\omega \subseteq J$ per ogni insieme induttivo $J$, per definizione. Quindi $\omega$ è il più piccolo insieme induttivo. Il secondo fatto è il principio di induzione travestito, e la Sezione 2.5 lo enuncia come teorema.

::: proposition prop:zrel-nat-transitive (I numeri naturali sono transitivi)
Ogni numero naturale è un insieme transitivo, e $\omega$ è un insieme transitivo.
:::

::: proof
Sia $T = \{n \in \omega : n \text{ è transitivo}\}$. Allora $0 = \emptyset \in T$, e se $n \in T$, allora $S(n)$ è transitivo, come mostrato sopra, quindi $S(n) \in T$. Quindi $T$ è induttivo, e $\omega \subseteq T$. Quindi $T = \omega$, e ogni naturale è transitivo.

Per $\omega$, sia $U = \{n \in \omega : n \subseteq \omega\}$. Allora $\emptyset \in U$. Se $n \in U$, allora $n \subseteq \omega$ e $n \in \omega$, quindi $S(n) = n \cup \{n\} \subseteq \omega$, e $S(n) \in U$. Quindi $U$ è induttivo e $U = \omega$. Ciascun elemento di $\omega$ è un sottoinsieme di $\omega$, quindi $\omega$ è transitivo.
:::

::: lean prop:zrel-nat-transitive
:::

Quindi ogni elemento di un numero naturale è un numero naturale. Nella Sezione 2.6 dimostriamo che gli elementi di $n$ sono esattamente i numeri naturali minori di $n$.

## I numeri naturali come codici

Ogni naturale è ereditariamente finito, quindi ha un codice nel senso della Sezione 1.7. Il successore aggiunge l'elemento $n$, il cui codice è $c(n)$, quindi
$$ c(S(n)) = c(n) + 2^{c(n)} . $$
I codici di $0, 1, 2, 3, 4$ sono $0$, $1$, $3$, $11$ e $2059$, e il codice di $5$ è $2059 + 2^{2059}$, un numero di 620 cifre.

::: algorithm alg:zrel-nat (Il naturale n come codice)
1. sia $c = 0$, il codice di $\emptyset$
2. ripeti $n$ volte: imposta il bit $c$ di $c$ a 1, il che aggiunge $2^c$
3. restituisci $c$
:::

```go file=examples/F3/hfset/hfset.go region=nat
c := new(big.Int) // the code of 0 = ∅
for i := 0; i < n; i++ {
    pos := int(c.Int64()) // the code of i, a bit position
    c.SetBit(c, pos, 1)   // i ∪ {i}: add 2^code(i)
}
return c
```

I test verificano che il codice di $n + 1$ è $c(n) + 2^{c(n)}$ per $n \le 4$, e che gli elementi di $n$ si decodificano in $0, \dots, n - 1$. Verificano anche che i codici da $0$ a $3$ superano il controllo `Transitive`, mentre il codice 2 di $\{\{\emptyset\}\}$ non lo supera.

::: check chk:zrel-von-neumann
1. Scrivi $3$ usando solo parentesi graffe e $\emptyset$, e verifica che ha tre elementi.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ è transitivo? È un numero naturale?
3. Dimostra che $\bigcup S(n) = n$ per ogni naturale $n$.
:::
