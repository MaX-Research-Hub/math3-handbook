---
title: Componenti isolate e immerse
source: content/A7-commutative-algebra/04-primary-decomposition/05-pdec-embedded.md
source_hash: "09316586"
translator: agent
reviewed_by: ""
---

I radicali di una decomposizione minimale sono fissi, ma le componenti possono non esserlo. Nella @sec:pdec-opening la componente $(x)$ non cambiava mai, mentre la componente nell'origine si muoveva. La differenza sta nell'ordine dei radicali: $(x)$ è minimale tra essi, mentre $(x, y)$ non lo è.

## Primi isolati e immersi

::: definition def:pdec-embedded-prime (Primi isolati e immersi)
Sia $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ una decomposizione primaria minimale, con $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$. Il primo $\mathfrak{p}_i$ è *isolato* se nessun altro $\mathfrak{p}_j$ è contenuto in $\mathfrak{p}_i$. Altrimenti è un **primo immerso** di $I$, e $\mathfrak{q}_i$ è una *componente immersa*.
:::

::: lean def:pdec-embedded-prime
:::

::: definition def:pdec-isolated-component (Componente primaria isolata)
Con le notazioni della @def:pdec-embedded-prime, la componente $\mathfrak{q}_i$ è una **componente primaria isolata** di $I$ quando $\mathfrak{p}_i$ è isolato.
:::

::: lean def:pdec-isolated-component
:::

Per il @thm:pdec-first-uniqueness dipende solo da $I$ quali primi siano isolati e quali immersi. Il @thm:pdec-second-uniqueness mostrerà lo stesso per le componenti isolate. I primi isolati hanno una descrizione che non menziona affatto la decomposizione.

::: proposition prop:pdec-isolated-minimal (I primi isolati sono primi minimali)
Se $I$ ammette una decomposizione primaria minimale, allora i suoi primi isolati sono esattamente i primi minimali sopra $I$. Allora $\operatorname{rad}(I)$ è l'intersezione dei primi isolati, e le componenti di $V(I)$ sono gli insiemi $V(\mathfrak{p}_i)$ per gli $\mathfrak{p}_i$ isolati.
:::

::: proof
Ogni $\mathfrak{p}_i$ contiene $I$. Un primo $\mathfrak{p} \supseteq I$ contiene il prodotto $\mathfrak{q}_1 \cdots \mathfrak{q}_r \subseteq I$, quindi contiene qualche $\mathfrak{q}_i$ e dunque $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$. Così ogni primo sopra $I$ contiene qualche $\mathfrak{p}_i$. Se $\mathfrak{p}$ è minimale sopra $I$, coincide con quel $\mathfrak{p}_i$, che è quindi isolato. Se $\mathfrak{p}_i$ è isolato e $\mathfrak{p} \subseteq \mathfrak{p}_i$ è un primo sopra $I$, allora $\mathfrak{p} \supseteq \mathfrak{p}_j$ per un certo $j$. Dunque $\mathfrak{p}_j \subseteq \mathfrak{p}_i$, e $j = i$, quindi $\mathfrak{p} = \mathfrak{p}_i$. Il resto segue dal @cor:prsp-radical-primes e dal @cor:prsp-minimal-components.
:::

::: lean prop:pdec-isolated-minimal
:::

Su un anello noetheriano questo è il caso $M = A/I$ del @thm:pdec-ass-supp, poiché i primi isolati sono gli elementi minimali di $\operatorname{Ass}(A/I)$. Un ideale radicale $I \neq A$ di un anello noetheriano non ha primi immersi. Per l'@eq:prsp-radical-minimal è l'intersezione dei suoi primi minimali, e quella è una decomposizione primaria minimale, quindi i suoi primi associati sono i primi minimali.

## Il secondo teorema di unicità

La localizzazione in un primo isolato elimina tutte le altre componenti.

::: theorem thm:pdec-second-uniqueness (Secondo teorema di unicità)
Sia $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ una decomposizione primaria minimale e sia $\mathfrak{p}_i$ isolato. Sia $\iota : A \to A_{\mathfrak{p}_i}$ l'applicazione di localizzazione. Allora
$$ \mathfrak{q}_i = \iota^{-1}(I A_{\mathfrak{p}_i}) = \{ a \in A : sa \in I \text{ per un certo } s \notin \mathfrak{p}_i \} . $$ {#eq:pdec-isolated}
Quindi le componenti isolate dipendono solo da $I$.
:::

::: proof
Poniamo $S = A \setminus \mathfrak{p}_i$. Per $j \neq i$, il primo $\mathfrak{p}_j$ non è contenuto in $\mathfrak{p}_i$, poiché $\mathfrak{p}_i$ è isolato e i radicali sono distinti. Scegliamo $s \in \mathfrak{p}_j \setminus \mathfrak{p}_i$. Qualche potenza $s^n$ appartiene a $\mathfrak{q}_j \cap S$, quindi $S^{-1}\mathfrak{q}_j = A_{\mathfrak{p}_i}$ per il @lem:lclz-ideals. La localizzazione commuta con intersezioni finite (@prop:lclz-operations), quindi
$$ I A_{\mathfrak{p}_i} = S^{-1}\mathfrak{q}_1 \cap \dots \cap S^{-1}\mathfrak{q}_r = S^{-1}\mathfrak{q}_i . $$
Se $a/1 \in S^{-1}\mathfrak{q}_i$, allora $ta \in \mathfrak{q}_i$ per un certo $t \in S$, come nella @def:pdec-symbolic-power. Nessuna potenza di $t$ appartiene a $\mathfrak{q}_i$, quindi $a \in \mathfrak{q}_i$. Dunque $\iota^{-1}(S^{-1}\mathfrak{q}_i) = \mathfrak{q}_i$. Lo stesso calcolo con $I$ al posto di $\mathfrak{q}_i$ dà la seconda forma dell'@eq:pdec-isolated.
:::

::: lean thm:pdec-second-uniqueness
:::

La dimostrazione non usa nessuna condizione della catena. L'@exr:pdec-second-uniqueness estende il teorema da un singolo primo isolato a un insieme di radicali che contiene, con ciascuno di essi, quelli più piccoli. Per $I = (x^2, xy)$ e $\mathfrak{p} = (x)$, l'elemento $s = y$ sta fuori da $(x)$, e $y \cdot x = xy \in I$. Quindi $x \in \iota^{-1}(I A_{(x)})$, e l'@eq:pdec-isolated dà la componente $(x)$ in ogni decomposizione.

In un anello noetheriano, l'ideale $\mathfrak{p}^n$ ha il solo primo minimale $\mathfrak{p}$, quindi la sua componente $\mathfrak{p}$-primaria è isolata e coincide con $\iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}}) = \mathfrak{p}^{(n)}$. Sul cono della @prop:pdec-power-not-primary, $\mathfrak{p}^2 = \mathfrak{p}^{(2)} \cap \mathfrak{m}^2$ con $\mathfrak{p}^{(2)} = (x)$.

## Le componenti immerse si muovono

In un primo immerso $\mathfrak{p}_i$, la localizzazione conserva anche le componenti nei primi contenuti in $\mathfrak{p}_i$. Per $I = (x^2, xy)$ e $\mathfrak{m} = (x, y)$, non si elimina nulla, poiché $(x) \subseteq \mathfrak{m}$: $I A_{\mathfrak{m}} = (x) A_{\mathfrak{m}} \cap (x^2, y) A_{\mathfrak{m}}$. Quindi la componente nell'origine non è fissa, e l'@eq:pdec-opening-a dà infinite scelte quando $k$ è infinito.

Le scelte non sono arbitrarie. Per ogni $\mathfrak{p}_i$, il ragionamento della dimostrazione mostra che $\iota^{-1}(I A_{\mathfrak{p}_i})$ è l'intersezione dei $\mathfrak{q}_j$ con $\mathfrak{p}_j \subseteq \mathfrak{p}_i$, quindi dipende solo da $I$. Per $(x^2, xy)$ in $(x, y)$ è $I$ stesso, e ogni scelta di $\mathfrak{q}_2$ deve soddisfare $(x) \cap \mathfrak{q}_2 = I$.

## La lettura geometrica

Su un anello noetheriano, la @prop:pdec-isolated-minimal trasforma una decomposizione in un disegno.

1. I primi isolati sono i punti generici delle componenti irriducibili di $V(I)$. Le loro componenti sono fisse.
2. Un primo immerso dà un insieme chiuso irriducibile $V(\mathfrak{p}_i)$ che sta dentro una componente. Non aggiunge punti a $V(I)$. Esprime condizioni in più che $I$ impone lungo $V(\mathfrak{p}_i)$, come una derivata nell'origine.
3. I radicali, isolati e immersi, sono i primi associati di $A/I$, quindi dipendono solo da $I$. Le componenti immerse non sono fisse. Hanno un radicale fisso, e intersecano le altre componenti in un ideale fisso.

La @fig:pdec-dictionary riassume il dizionario. Nella @sec:pdec-opening la retta $x = 0$ è una componente con il punto generico $(x)$, e l'origine è un punto immerso. Sul cono la retta doppia è una componente, e il vertice è un punto immerso.

::: figure fig:pdec-dictionary {fig=a7-pdec-dictionary width=0.95}
Il dizionario tra algebra e geometria per $I = (x^2, xy)$. Una componente primaria $\mathfrak{q}_i$ diventa una parte di $V(I)$ con una struttura in più. Un primo associato è il punto generico di quella parte. Un primo isolato dà una componente irriducibile, qui la retta $x = 0$. Un primo immerso dà un punto immerso, qui l'origine.
:::

::: check chk:pdec-embedded
1. Trova i primi isolati e immersi di $(x^2, xy)$ e di $(xy)$ in $k[x, y]$.
2. Usa l'@eq:pdec-isolated per trovare la componente $(x)$-primaria di $(x^3, x^2 y)$.
3. Perché $(12)$ non ha primi immersi in $\mathbb{Z}$?
:::
