---
title: Coppie ordinate come insiemi
source: content/F3-set-theory/02-relations-naturals/01-zrel-pairs.md
source_hash: "26e276fa"
translator: agent
reviewed_by: ""
---

In F1 una coppia ordinata $(a, b)$ era un nuovo tipo di oggetto, definito da una regola (@def:sets-ordered-pair): due coppie sono uguali esattamente quando le loro prime componenti sono uguali e le loro seconde componenti sono uguali. ZFC non ha oggetti al di fuori degli insiemi, quindi una coppia deve essere un insieme. Ci serve un insieme, costruito da $a$ e $b$ mediante gli assiomi, da cui possiamo ritrovare $a$ e $b$, nell'ordine giusto. L'insieme $\{a, b\}$ non funziona, poiché $\{a, b\} = \{b, a\}$. Dimentica l'ordine.

## La coppia di Kuratowski

L'idea è di segnare la prima componente mettendola in un insieme tutto suo.

::: definition def:zrel-kuratowski-pair (Coppia di Kuratowski)
Per gli insiemi $a$ e $b$, la **coppia di Kuratowski** di $a$ e $b$ è l'insieme
$$ (a, b) = \{\{a\}, \{a, b\}\} . $$
Chiamiamo $a$ la sua *prima coordinata* e $b$ la sua *seconda coordinata*.
:::

::: lean def:zrel-kuratowski-pair
:::

La coppia esiste per l'assioma della coppia, usato tre volte: una volta per $\{a\} = \{a, a\}$, una volta per $\{a, b\}$ e una volta per l'insieme di questi due. La @fig:zrel-kuratowski la disegna come un albero. La prima coordinata $a$ si trova in entrambi gli elementi della coppia, e la seconda coordinata $b$ si trova in un solo elemento, a meno che $b = a$.

::: figure fig:zrel-kuratowski {fig=f3-zrel-kuratowski width=0.85}
La coppia $(a, b)$ come albero di appartenenza: i figli di un nodo sono i suoi elementi. A sinistra: per $a \ne b$ la coppia ha due elementi, $\{a\}$ e $\{a, b\}$, e $a$ sta sotto entrambi. A destra: per $a = b$ i due elementi sono lo stesso insieme $\{a\}$, quindi $(a, a) = \{\{a\}\}$ ha un solo elemento.
:::

::: example ex:zrel-small-pairs (Coppie di insiemi piccoli)
Sia $0 = \emptyset$ e $1 = \{\emptyset\}$, come nella Sezione 2.4. Allora
$$ (0, 0) = \{\{0\}\} = \{1\}, \qquad (0, 1) = \{\{0\}, \{0, 1\}\}, \qquad (1, 0) = \{\{1\}, \{0, 1\}\} . $$
Gli insiemi $(0, 1)$ e $(1, 0)$ sono diversi: il primo ha l'elemento $\{0\}$, e il secondo no, poiché $\{1\} \ne \{0\}$. Nei codici della Sezione 1.7, $\{0\}$ ha codice $2^0 = 1$ e $\{0, 1\}$ ha codice $2^0 + 2^1 = 3$, quindi $(0, 1)$ ha codice $2^1 + 2^3 = 10$.
:::

## La proprietà fondamentale

La definizione è corretta se possiede la proprietà che F1 chiedeva a una coppia.

::: theorem thm:zrel-pair (La proprietà della coppia)
Per tutti gli insiemi $a, b, c, d$:
$$ (a, b) = (c, d) \quad \text{se e solo se} \quad a = c \text{ e } b = d . $$
:::

::: proof
Se $a = c$ e $b = d$, allora le due coppie sono costruite dagli stessi insiemi, quindi sono uguali. Per il viceversa, supponiamo $(a, b) = (c, d)$. Usiamo due casi.

Caso $a = b$. Allora $(a, b) = \{\{a\}\}$ ha un solo elemento. Quindi $(c, d)$ ha un solo elemento, e $\{c\} = \{c, d\}$, da cui $c = d$. Inoltre $\{\{a\}\} = \{\{c\}\}$, quindi $\{a\} = \{c\}$ e $a = c$. Quindi $a = b = c = d$.

Caso $a \ne b$. Allora $(a, b)$ ha due elementi, quindi $(c, d)$ ha due elementi, e $c \ne d$. L'elemento $\{a\}$ di $(a, b)$ ha un solo elemento, quindi in $(c, d)$ deve essere l'elemento con un solo elemento, cioè $\{c\}$. Quindi $\{a\} = \{c\}$ e $a = c$. L'altro elemento deve essere anch'esso uguale: $\{a, b\} = \{c, d\} = \{a, d\}$. Poiché $b \ne a$ e $b \in \{a, d\}$, si ha $b = d$.
:::

::: lean thm:zrel-pair
:::

Quindi la coppia di Kuratowski soddisfa la @def:sets-ordered-pair, e d'ora in poi «coppia ordinata» significa questo insieme. Una dimostrazione in F1 che usava solo la regola della coppia resta una dimostrazione. L'insieme ha altre proprietà che la regola non dà, per esempio $\{a\} \in (a, b)$. Nulla in matematica dipende da esse, e una scelta diversa di coppia andrebbe altrettanto bene. L'@exr:zrel-other-pair ne dà una.

## Leggere le coordinate

Come si trovano $a$ e $b$ dall'insieme $p = (a, b)$? La prima coordinata è l'elemento che appartiene a ogni elemento di $p$:
$$ \bigcap p = \{a\} \cap \{a, b\} = \{a\}, \qquad \bigcup p = \{a\} \cup \{a, b\} = \{a, b\} . $$
Quindi $a$ è l'unico elemento di $\bigcap p$. La seconda coordinata è l'elemento di $\bigcup p$ che non è $a$, oppure $a$ stesso se $\bigcup p$ ha un solo elemento. Entrambe le descrizioni usano solo $\in$ e $=$, quindi «$x$ è la prima coordinata di $p$» si può scrivere come formula della Sezione 1.2. È ciò che serve all'assioma di separazione quando ritaglia insiemi di coppie da insiemi più grandi nella sezione successiva.

La stessa idea dà terne e liste ordinate. Poniamo $(a, b, c) = ((a, b), c)$ e in generale $(a_1, \dots, a_{n+1}) = ((a_1, \dots, a_n), a_{n+1})$. Due applicazioni del @thm:zrel-pair mostrano che $(a, b, c) = (a', b', c')$ esattamente quando $a = a'$, $b = b'$ e $c = c'$. La Sezione 2.3 dà un secondo modo di fare liste: una lista di lunghezza $n$ è una funzione su $\{0, 1, \dots, n - 1\}$.

## Coppie come codici

Per gli insiemi ereditariamente finiti, la coppia è un calcolo sui codici. Se $a$ e $b$ hanno codici $a$ e $b$, allora $\{a\}$ ha codice $2^a$ e $\{a, b\}$ ha codice $2^a + 2^b$ per $a \ne b$.

::: algorithm alg:zrel-pair (Coppie e loro coordinate)
1. pair($a$, $b$): sia $s = 2^a$ e $p = s \mathbin{|} 2^b$; se $p = s$, restituisci la lista degli elementi $[s]$; altrimenti restituisci $[s, p]$
2. coordinates($[s]$): $a$ = l'unico elemento di $s$; restituisci $(a, a)$
3. coordinates($[s, p]$): $a$ = l'unico elemento di $s$, $b$ = l'unico elemento di $p$ che non è in $s$; restituisci $(a, b)$
:::

Il codice della coppia è $2^s + 2^p$, che per $b$ vicino a 64 ha più di $2^{63}$ cifre binarie. Quindi `KPair` nel pacchetto examples/F3/hfset restituisce i codici dei due elementi della coppia, non il codice della coppia.

```go file=examples/F3/hfset/hfset.go region=pair
s := uint64(1) << a // the code of {a}
p := s | 1<<b       // the code of {a, b}
if p == s {
    return []uint64{s} // a = b, and the pair is {{a}}
}
return []uint64{s, p} // s < p, since p has the bit of s and one more bit
```

La funzione `Coords` rilegge le coordinate. Controlla inoltre che l'ingresso sia una coppia: un solo elemento, che a sua volta ha un elemento, oppure due, uno con un elemento e uno con due, il primo contenuto nel secondo.

```go file=examples/F3/hfset/hfset.go region=coords
switch len(ms) {
case 1: // {{a}} is the pair (a, a)
    if Size(ms[0]) != 1 {
        return 0, 0, false
    }
    a = Members(ms[0])[0]
    return a, a, true
case 2: // {{a}, {a, b}} with a ≠ b
    s, p := ms[0], ms[1]
    if s > p {
        s, p = p, s
    }
    if Size(s) != 1 || Size(p) != 2 || s&p != s {
        return 0, 0, false
    }
    a = Members(s)[0]      // the first coordinate is in both members
    b = Members(p &^ s)[0] // the second coordinate is in {a, b} only
    return a, b, true
}
return 0, 0, false
```

I test del pacchetto verificano il @thm:zrel-pair su tutte le $64 \cdot 64 = 4096$ coppie di insiemi con codice inferiore a 64: le 4096 liste degli elementi sono tutte diverse, e `Coords` restituisce le due coordinate di ciascuna.

::: check chk:zrel-pairs
1. Scrivi $(1, 1)$ e $(0, \{1\})$ usando solo graffe, dove $0 = \emptyset$ e $1 = \{\emptyset\}$.
2. Dimostra che $(a, b) = \{\{b\}, \{a, b\}\}$ solo quando $a = b$.
3. È $\{\{0\}, \{1\}\}$ una coppia? Spiega con la descrizione delle coordinate.
:::
