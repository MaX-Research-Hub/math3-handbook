---
title: Rango e fondazione
source: content/F3-set-theory/10-cumulative-hierarchy/02-cum-rank.md
source_hash: "7fd251e9"
translator: agent
reviewed_by: ""
---

Ogni insieme appare in qualche stadio? Gli stadi sono costruiti a partire dall'insieme vuoto, quindi un insieme con una catena decrescente infinita $x_0 \ni x_1 \ni x_2 \ni \dots$ non potrebbe mai apparire. L'assioma di fondazione (@def:zfc-foundation) esclude queste catene, e questa sezione mostra che è proprio ciò che ci serve. La dimostrazione esamina gli elementi di $x$, i loro elementi, e così via.

::: definition def:cum-transitive-closure (Chiusura transitiva)
Sia $x$ un insieme. Definisci $x_0 = x$ e $x_{n+1} = \bigcup x_n$ per ricorsione su $n$. La **chiusura transitiva** di $x$ è l'insieme $\operatorname{TC}(x) = \bigcup_{n \in \omega} x_n$.
:::

::: lean def:cum-transitive-closure
:::

Gli insiemi $x_n$ esistono per il teorema di ricorsione del Capitolo 2 (@thm:zrel-recursion), e l'unione esiste per rimpiazzamento e unione. Quindi $\operatorname{TC}(x)$ contiene gli elementi di $x$, gli elementi degli elementi, e così via. È transitiva: se $z \in y \in x_n$, allora $z \in x_{n+1}$. Contiene $x$, poiché $x = x_0$. È il più piccolo insieme con questa proprietà. Se $T$ è transitivo e $x \subseteq T$, allora per induzione ogni $x_n \subseteq T$, quindi $\operatorname{TC}(x) \subseteq T$. Un insieme transitivo è la propria chiusura transitiva. La @fig:cum-transitive-closure mostra un esempio.

::: figure fig:cum-transitive-closure {fig=f3-cum-transitive-closure width=0.85}
L'insieme $x = \{\{\{\emptyset\}\}, 2\}$ come albero, con $2 = \{\emptyset, \{\emptyset\}\}$. La chiusura transitiva $\operatorname{TC}(x)$ è l'insieme dei nodi sotto la radice: $\{\emptyset\}$, $\{\{\emptyset\}\}$, $2$ e $\emptyset$. I nodi sotto la radice sono in colore. Insiemi uguali appesi in posizioni diverse sono un solo elemento di $\operatorname{TC}(x)$.
:::

::: theorem thm:cum-foundation-hierarchy (La fondazione colloca ogni insieme in uno stadio)
Sotto gli assiomi di ZF, ogni insieme è elemento di qualche stadio $V_\alpha$. Quindi $V$ è la classe di tutti gli insiemi.
:::

::: proof
Supponiamo che un insieme $x$ non sia in nessuno stadio. Sia $T = \operatorname{TC}(\{x\})$, un insieme transitivo con $x \in T$. Per separazione, $Y = \{z \in T : z \text{ non è in nessuno stadio}\}$ è un insieme, e $x \in Y$. Per fondazione, $Y$ ha un elemento $z$ con $z \cap Y = \emptyset$. Ogni $w \in z$ è in $T$, poiché $T$ è transitivo, e $w \notin Y$. Quindi ogni $w \in z$ è in qualche stadio; sia $\alpha_w$ il più piccolo $\alpha$ tale che $w \in V_\alpha$. Per rimpiazzamento, $\alpha = \sup\{\alpha_w : w \in z\}$ esiste. Allora $w \in V_{\alpha_w} \subseteq V_\alpha$ per ogni $w \in z$, per la @prop:cum-stage-transitive. Quindi $z \subseteq V_\alpha$, e $z \in V_{\alpha + 1}$. Questo contraddice $z \in Y$.
:::

::: lean thm:cum-foundation-hierarchy
:::

Ogni insieme appare in un primo stadio, e usiamo quello stadio per misurare l'insieme.

::: definition def:cum-rank (Rango)
Il **rango** di un insieme $x$, scritto $\operatorname{rank}(x)$, è il più piccolo ordinale $\alpha$ tale che $x \subseteq V_\alpha$.
:::

::: lean def:cum-rank
:::

Il più piccolo $\alpha$ esiste per il @thm:cum-foundation-hierarchy: se $x \in V_\beta$, allora $x \subseteq V_\beta$ poiché $V_\beta$ è transitivo. Poiché $x \subseteq V_\alpha$ significa $x \in V_{\alpha + 1}$, il rango di $x$ è anche il più piccolo $\alpha$ tale che $x \in V_{\alpha + 1}$. Mathlib usa questa definizione, come mostra la Sezione 10.7. Per esempio, $\operatorname{rank}(\emptyset) = 0$ e $\operatorname{rank}(\{\emptyset\}) = 1$. La @fig:cum-rank mostra i ranghi in un piccolo insieme.

::: figure fig:cum-rank {fig=f3-cum-rank width=0.85}
Un insieme e i suoi elementi alle altezze dei loro ranghi. Una linea unisce ogni insieme ai suoi elementi. Il rango di ogni insieme supera di uno il massimo rango dei suoi elementi, e l'insieme $\{3, \{\{\emptyset\}\}\}$ in cima ha rango $4$.
:::

::: proposition prop:cum-rank-properties (Proprietà del rango)
Per tutti gli insiemi $x$, $y$ e ogni ordinale $\alpha$:

1. $x \in V_\alpha$ esattamente quando $\operatorname{rank}(x) < \alpha$; quindi $V_\alpha = \{x : \operatorname{rank}(x) < \alpha\}$;
2. se $y \in x$, allora $\operatorname{rank}(y) < \operatorname{rank}(x)$;
3. $\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$;
4. $\operatorname{rank}(\alpha) = \alpha$.
:::

::: proof
Punto 1. Se $\operatorname{rank}(x) = \beta < \alpha$, allora $x \in V_{\beta + 1} \subseteq V_\alpha$. Viceversa, sia $x \in V_\alpha$ e sia $\beta$ il più piccolo ordinale tale che $x \in V_\beta$. Allora $\beta$ non è $0$, e non è un limite, poiché un elemento di un'unione $\bigcup_{\gamma < \beta} V_\gamma$ è in uno stadio precedente. Quindi $\beta = \gamma + 1$, con $x \subseteq V_\gamma$, e $\operatorname{rank}(x) \le \gamma < \beta \le \alpha$.

Punto 2. Sia $\alpha = \operatorname{rank}(x)$. Allora $y \in x \subseteq V_\alpha$, quindi $\operatorname{rank}(y) < \alpha$ per il punto 1.

Punto 3. Sia $\alpha$ l'estremo superiore. Per il punto 2, $\operatorname{rank}(y) + 1 \le \operatorname{rank}(x)$ per ogni $y \in x$, quindi $\alpha \le \operatorname{rank}(x)$. Viceversa, ogni $y \in x$ ha $\operatorname{rank}(y) < \alpha$, quindi $y \in V_\alpha$ per il punto 1, e $x \subseteq V_\alpha$. Quindi $\operatorname{rank}(x) \le \alpha$.

Punto 4. Per induzione su $\alpha$ e per il punto 3, $\operatorname{rank}(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$.
:::

::: lean prop:cum-rank-properties
:::

Il punto 4 mostra che $V$ contiene ogni ordinale. Quindi $V$ non è un insieme, per il paradosso di Burali-Forti del Capitolo 3. Il punto 3 calcola il rango dai ranghi degli elementi, senza riferimento agli stadi. Per un insieme ereditariamente finito, dato dal suo codice di Ackermann, questa è una breve ricorsione.

::: algorithm alg:cum-rank (Il rango di un insieme codificato)
1. dati: il codice di Ackermann $x$ di un insieme ereditariamente finito
2. $r \gets 0$
3. per ogni bit $y$ uguale a $1$ in $x$:
4. | $r \gets \max(r, \operatorname{rank}(y) + 1)$
5. restituisci $r$
:::

```go file=examples/F3/hfset/cum.go region=rank
r := 0 // the supremum of the empty set
for _, y := range Members(x) {
    if s := Rank(y) + 1; s > r {
        r = s // rank(x) = sup{rank(y) + 1 : y ∈ x}
    }
}
return r
```

Ogni elemento di $x$ ha un codice più piccolo di $x$, quindi la ricorsione termina. Un elemento $y$ di $x$ ha un codice minore della lunghezza in bit di $x$, e per induzione $\operatorname{rank}(x)$ è al più la lunghezza in bit di $x$. I test verificano questa stima per tutti i codici minori di $65536$. Verificano anche la @prop:cum-rank-properties, punto 1: il codice $x$ è un sottoinsieme di $V_{\operatorname{rank}(x)}$ e di nessuno stadio precedente. La chiusura transitiva di un insieme codificato si ottiene con una ricerca che raccoglie gli elementi degli elementi.

::: algorithm alg:cum-transitive-closure (La chiusura transitiva di un insieme codificato)
1. dati: il codice $x$ di un insieme ereditariamente finito
2. $t \gets x$; $s \gets$ la lista degli elementi di $x$
3. finché $s$ non è vuota:
4. | rimuovi un codice $y$ da $s$
5. | per ogni elemento $z$ di $y$ con $z \notin t$:
6. | | aggiungi $z$ a $t$ e a $s$
7. restituisci $t$
:::

```go file=examples/F3/hfset/cum.go region=closure
tc := x
todo := Members(x)
for len(todo) > 0 {
    y := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    for _, z := range Members(y) {
        if !In(z, tc) { // z is a member of a member: put it in
            tc |= 1 << z
            todo = append(todo, z)
        }
    }
}
return tc
```

Il Capitolo 4 calcola i ranghi di una relazione ben fondata finita con l'@alg:tfr-rank. La relazione di appartenenza su un insieme transitivo è una relazione di questo tipo, e i suoi ranghi sono i ranghi di questa sezione. I test verificano che i due programmi concordino: per ogni codice $x$ minore di $4096$, applicano l'@alg:tfr-rank a $\in$ su $\operatorname{TC}(x)$.

*Senza fondazione.* La dimostrazione del @thm:cum-foundation-hierarchy è l'unico punto in cui usiamo la fondazione. Senza di essa, la classe $\mathrm{WF} = \bigcup_\alpha V_\alpha$ degli insiemi ben fondati può essere più piccola dell'universo. Ogni assioma di ZF è ancora vero quando si leggono i suoi quantificatori solo su $\mathrm{WF}$, fondazione inclusa. Quindi se ZF senza fondazione è coerente, lo è anche ZF [@kunen2011]. Quindi la fondazione non aggiunge alcun rischio di contraddizione.

::: check chk:cum-rank
1. Trova i ranghi di $\{\{\emptyset\}\}$, $\{\emptyset, \{\{\emptyset\}\}\}$ e $\omega$.
2. Trova $\operatorname{TC}(\{\{\{\emptyset\}\}\})$.
3. Se $\operatorname{rank}(x) = 5$, quali stadi contengono $x$?
:::
