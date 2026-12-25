---
title: Filtri e ideali su un insieme
source: content/F3-set-theory/09-filters-clubs/01-club-filters.md
source_hash: "15bfd993"
translator: agent
reviewed_by: ""
---

Molti enunciati in analisi dicono che qualcosa vale per «quasi tutti» i punti. Una successione converge a $L$ quando i suoi termini sono vicini a $L$ per tutti gli indici tranne un numero finito. Un filtro rende preciso «quasi tutti»: è una famiglia di insiemi che contano come grandi. In questa sezione $S$ è un insieme non vuoto.

::: definition def:club-filter (Filtro)
Un **filtro** su $S$ è una famiglia $F \subseteq \mathcal{P}(S)$ con queste quattro proprietà.

1. $S \in F$.
2. $\emptyset \notin F$.
3. Se $A \in F$ e $A \subseteq B \subseteq S$, allora $B \in F$.
4. Se $A \in F$ e $B \in F$, allora $A \cap B \in F$.
:::

::: lean def:club-filter
:::

Si legge $A \in F$ come «$A$ è grande». Allora l'insieme intero è grande e l'insieme vuoto non lo è, un sovrainsieme di un insieme grande è grande, e due insiemi grandi hanno intersezione grande. Per induzione, l'intersezione di un numero finito di elementi di $F$ appartiene a $F$, quindi non è vuota. Alcuni testi omettono la proprietà 2 e chiamano *proprio* un filtro che soddisfa la proprietà 2. Anche Mathlib lo fa, come mostra la Sezione 9.8.

::: definition def:club-principal (Filtro principale)
Sia $A$ un sottoinsieme non vuoto di $S$. Il **filtro principale** di $A$ è la famiglia $\langle A \rangle = \{B \subseteq S : A \subseteq B\}$. Un filtro è *principale* se è $\langle A \rangle$ per un certo $A$, ed è *non principale* altrimenti.
:::

::: lean def:club-principal
:::

La famiglia $\langle A \rangle$ soddisfa le quattro proprietà. Contiene $S$. Non contiene $\emptyset$, poiché $A \ne \emptyset$. Un sovrainsieme di un sovrainsieme di $A$ contiene $A$, e se $B \supseteq A$ e $C \supseteq A$, allora $B \cap C \supseteq A$. Il filtro minimo su $S$ è $\langle S \rangle = \{S\}$. Se $A \subseteq B$, allora $\langle B \rangle \subseteq \langle A \rangle$: un insieme più piccolo dà un filtro più grande.

Su un insieme finito, ogni filtro è principale. Sia $F$ un filtro su un insieme finito $S$ e sia $A$ l'intersezione di tutti gli elementi di $F$. Gli elementi sono in numero finito, quindi $A \in F$ per la proprietà 4, e $A$ non è vuoto. Ogni elemento di $F$ contiene $A$, e ogni sovrainsieme di $A$ appartiene a $F$ per la proprietà 3. Quindi $F = \langle A \rangle$. Un insieme con $n$ punti ha quindi esattamente $2^n - 1$ filtri, uno per ogni sottoinsieme non vuoto. La @fig:club-filter-lattice mostra i sette filtri su un insieme di tre punti.

::: figure fig:club-filter-lattice {fig=f3-club-filter-lattice width=0.7}
I filtri su $S = \{a, b, c\}$. Ciascuno è il filtro principale $\langle A \rangle$ di un $A \subseteq S$ non vuoto. Una linea sale da un filtro a un filtro più grande. Il filtro minimo è $\langle S \rangle = \{S\}$. I tre filtri in alto, in colore, sono gli ultrafiltri della Sezione 9.2.
:::

Gli insiemi infiniti hanno filtri che non sono principali.

::: definition def:club-frechet (Filtro di Fréchet)
Sia $S$ un insieme infinito. Il **filtro di Fréchet** su $S$ è la famiglia dei sottoinsiemi cofiniti di $S$: gli insiemi $A \subseteq S$ tali che $S \setminus A$ è finito.
:::

::: lean def:club-frechet
:::

Il filtro di Fréchet è un filtro. L'insieme $S \setminus S = \emptyset$ è finito, e $S \setminus \emptyset = S$ non lo è. Se $A \subseteq B$, allora $S \setminus B \subseteq S \setminus A$. Inoltre $S \setminus (A \cap B) = (S \setminus A) \cup (S \setminus B)$ è l'unione di due insiemi finiti. Il filtro di Fréchet è non principale. Supponiamo che sia $\langle A \rangle$. Per ogni $x \in S$ l'insieme $S \setminus \{x\}$ è cofinito, quindi $A \subseteq S \setminus \{x\}$. Allora $A$ non ha elementi, il che è impossibile.

Su $\omega$, il filtro di Fréchet dà i limiti di F1 e dell'analisi. Una successione $(x_n)$ di numeri reali converge a $L$ se e solo se, per ogni $\varepsilon > 0$, l'insieme $\{n : |x_n - L| < \varepsilon\}$ appartiene al filtro di Fréchet. Questa è l'espressione «per tutti gli $n$ tranne un numero finito» in una forma nuova.

*Filtri generati da una famiglia.* Una famiglia $\mathcal{B}$ di sottoinsiemi di $S$ ha la *proprietà dell'intersezione finita* se ogni intersezione $B_1 \cap \dots \cap B_k$ di un numero finito di elementi di $\mathcal{B}$, con $k \ge 1$, è non vuota. Allora gli insiemi $C \subseteq S$ che contengono un'intersezione di questo tipo, insieme a $S$, formano un filtro. È il *filtro generato da* $\mathcal{B}$. Ogni filtro che contiene $\mathcal{B}$ lo contiene, per le proprietà 3 e 4. Per esempio, la famiglia $\{\{a, b\}, \{b, c\}\}$ su $\{a, b, c\}$ genera $\langle \{b\} \rangle$. Su un insieme infinito $S$, la famiglia degli insiemi $S \setminus \{x\}$ genera il filtro di Fréchet. Se $S$ è più che numerabile, gli insiemi con complementare numerabile formano un filtro più grande, poiché l'unione di due insiemi numerabili è numerabile.

I filtri raccolgono gli insiemi grandi. Gli ideali raccolgono gli insiemi piccoli.

::: definition def:club-ideal (Ideale)
Un **ideale** su $S$ è una famiglia $I \subseteq \mathcal{P}(S)$ tale che $\emptyset \in I$ e $S \notin I$, ogni sottoinsieme di un elemento di $I$ appartiene a $I$, e l'unione di due elementi di $I$ appartiene a $I$.
:::

::: lean def:club-ideal
:::

Le due nozioni sono duali. Se $F$ è un filtro su $S$, allora $\{S \setminus A : A \in F\}$ è un ideale, l'*ideale duale* di $F$. Le quattro proprietà di un ideale seguono da quelle di un filtro per le leggi di De Morgan. La stessa applicazione trasforma un ideale in un filtro, il suo *filtro duale*. I sottoinsiemi finiti di un insieme infinito formano l'ideale duale del filtro di Fréchet. L'ideale duale di $\langle A \rangle$ è la famiglia dei sottoinsiemi di $S \setminus A$.

*Tutti i filtri su un insieme finito.* Un computer può trovare i filtri su un insieme piccolo cercando tra tutte le famiglie. Codifichiamo i sottoinsiemi di $S = \{0, 1, \dots, n - 1\}$ come numeri minori di $2^n$: il codice di $A$ ha il bit $x$ uguale a $1$ quando $x \in A$. Allora $A \subseteq B$ è il criterio `a&b == a`, e $A \cap B$ ha codice `a&b`.

::: algorithm alg:club-filters (I filtri su un insieme finito)
1. dati: un numero $n \le 4$
2. per ogni famiglia $F$ di sottoinsiemi di $S = \{0, \dots, n - 1\}$:
3. | se $S \in F$ e $\emptyset \notin F$:
4. | | se per ogni $A \in F$ e $B \subseteq S$, $A \subseteq B$ implica $B \in F$, e $B \in F$ implica $A \cap B \in F$:
5. | | | restituisci $F$
:::

Il pacchetto `examples/F3/filter` codifica una famiglia come una parola a 64 bit il cui bit $a$ vale $1$ quando il sottoinsieme di codice $a$ è un elemento. Le righe 3 e 4 sono il criterio

```go file=examples/F3/filter/filter.go region=filter
full := uint(1)<<n - 1 // the code of the whole set S
if !f.Has(full) || f.Has(0) {
    return false
}
for a := uint(0); a <= full; a++ {
    if !f.Has(a) {
        continue
    }
    for b := uint(0); b <= full; b++ {
        if a&b == a && !f.Has(b) { // a is a subset of b
            return false
        }
        if f.Has(b) && !f.Has(a&b) { // the intersection is missing
            return false
        }
    }
}
return true
```

e la ricerca scorre su tutte le $2^{2^n}$ famiglie:

```go file=examples/F3/filter/filter.go region=filters
var out []Family
m := uint(1) << n // the number of subsets of S
for f := uint64(0); f < uint64(1)<<m; f++ {
    if IsFilter(n, Family(f)) {
        out = append(out, Family(f))
    }
}
return out
```

Per $n = 0, 1, 2, 3, 4$ trova rispettivamente $0, 1, 3, 7$ e $15$ filtri, cioè $2^n - 1$. I test verificano che ciascuno sia il filtro principale dell'intersezione dei suoi elementi, come dimostra il ragionamento fatto sopra. Per $n = 4$ la ricerca esamina $65536$ famiglie. Per $n = 5$ ci sono circa $4.3 \times 10^9$ famiglie, e il ragionamento fatto sopra è più veloce di qualsiasi ricerca.

::: check chk:club-filters
1. Quali di queste famiglie di sottoinsiemi di $\omega$ sono filtri? (a) Gli insiemi che contengono $0$ e $1$. (b) Gli insiemi infiniti. (c) Gli insiemi che contengono ogni numero pari. (d) Gli insiemi che contengono tutti i numeri pari tranne un numero finito.
2. Scrivi come elenco di insiemi il filtro su $\{a, b, c\}$ generato da $\{\{a, b\}, \{b, c\}\}$.
3. Qual è il filtro duale dell'ideale dei sottoinsiemi numerabili di $\omega_1$?
:::
