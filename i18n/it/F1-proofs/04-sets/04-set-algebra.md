---
title: Le leggi dell'algebra degli insiemi
source: content/F1-proofs/04-sets/04-set-algebra.md
source_hash: "25a96f60"
translator: agent
reviewed_by: ""
---

I numeri obbediscono a leggi come $a + b = b + a$ e $a(b + c) = ab + ac$. Anche gli insiemi obbediscono a leggi dello stesso tipo per $\cup$, $\cap$ e il complementare. Ogni legge degli insiemi deriva da una legge della logica, perché $\cup$ si basa su «o», $\cap$ su «e», e il complementare su «non». Il metodo è la dimostrazione per elementi, con la @prop:extensionality.

::: proposition prop:sets-basic-laws (Prime leggi di unione e intersezione)
Siano $A$, $B$ e $C$ degli insiemi. Allora:

1. $A \cup B = B \cup A$ e $A \cap B = B \cap A$;
2. $(A \cup B) \cup C = A \cup (B \cup C)$ e $(A \cap B) \cap C = A \cap (B \cap C)$;
3. $A \cup A = A$ e $A \cap A = A$;
4. $A \cup \varnothing = A$ e $A \cap \varnothing = \varnothing$;
5. $A \cap B \subseteq A \subseteq A \cup B$.
:::

::: proof
Dimostriamo la prima legge del punto 2. Le altre seguono nello stesso modo dalle leggi corrispondenti della logica. Per ogni $x$,
$$ \begin{aligned} x \in (A \cup B) \cup C &\iff (x \in A \text{ oppure } x \in B) \text{ oppure } x \in C \\ &\iff x \in A \text{ oppure } (x \in B \text{ oppure } x \in C) \\ &\iff x \in A \cup (B \cup C) . \end{aligned} $$
Il primo e l'ultimo passo sono la definizione di unione, usata due volte. Il passo centrale è la legge $(P \lor Q) \lor R \iff P \lor (Q \lor R)$ del Capitolo 1. Quindi i due insiemi hanno gli stessi elementi, e sono uguali.
:::

Questa dimostrazione è una catena di bicondizionali, e dimostra entrambe le inclusioni insieme. Una catena di questo tipo è la dimostrazione più breve quando ogni passo è una legge della logica. Quando un passo richiede più riflessione, due inclusioni separate sono più chiare. La dimostrazione seguente mostra entrambi gli stili.

::: proposition prop:distributive-sets (Leggi distributive)
Siano $A$, $B$ e $C$ degli insiemi. Allora
$$ A \cap (B \cup C) = (A \cap B) \cup (A \cap C) \quad\text{e}\quad A \cup (B \cap C) = (A \cup B) \cap (A \cup C) . $$
:::

::: proof
Dimostriamo la prima legge con due inclusioni.

Sia $x \in A \cap (B \cup C)$. Allora $x \in A$, e $x \in B$ oppure $x \in C$. Consideriamo i due casi. Se $x \in B$, allora $x \in A$ e $x \in B$, quindi $x \in A \cap B$. Se $x \in C$, allora nello stesso modo $x \in A \cap C$. In entrambi i casi $x \in (A \cap B) \cup (A \cap C)$.

Ora sia $x \in (A \cap B) \cup (A \cap C)$. Allora $x \in A \cap B$ oppure $x \in A \cap C$. Nel primo caso $x \in A$ e $x \in B$. Allora $x \in B \cup C$, quindi $x \in A \cap (B \cup C)$. Il secondo caso è analogo con $C$ al posto di $B$. Quindi i due insiemi sono uguali.

Per la seconda legge usiamo una catena. Per ogni $x$,
$$ x \in A \cup (B \cap C) \iff P \lor (Q \land R) \iff (P \lor Q) \land (P \lor R) \iff x \in (A \cup B) \cap (A \cup C), $$
dove $P$, $Q$ e $R$ sono gli enunciati $x \in A$, $x \in B$ e $x \in C$. Il passo centrale è la legge distributiva della «o» rispetto alla «e» del Capitolo 1.
:::

Un diagramma di Venn ti aiuta a intuire una legge e a verificarla. Nella @fig:venn-three, $B \cup C$ è l'insieme delle regioni da 2 a 7, quindi $A \cap (B \cup C)$ è formato dalle regioni 4, 5 e 7. Nel membro di destra, $A \cap B$ è formato dalle regioni 4 e 7, e $A \cap C$ delle regioni 5 e 7, quindi la loro unione è formata dalle regioni 4, 5 e 7. I due membri coincidono. Questa verifica è in realtà una dimostrazione, perché le otto regioni coprono tutti gli otto schemi di appartenenza. Per quattro o più insiemi, i dischi non possono mostrare tutti gli schemi, e allora la logica della dimostrazione qui sopra è più affidabile di un disegno.

## Leggi di De Morgan

Il Capitolo 1 ha mostrato che «non ($P$ o $Q$)» significa «(non $P$) e (non $Q$)», e che «non ($P$ e $Q$)» significa «(non $P$) o (non $Q$)». Queste sono le leggi di De Morgan per gli enunciati. Per gli insiemi dicono come il complementare agisce su unioni e intersezioni.

::: theorem thm:de-morgan-sets (Leggi di De Morgan per gli insiemi)
Siano $A$ e $B$ sottoinsiemi di un insieme universo $U$. Allora
$$ (A \cup B)^{c} = A^{c} \cap B^{c} \quad\text{e}\quad (A \cap B)^{c} = A^{c} \cup B^{c} . $$
:::

::: proof
Per ogni $x \in U$,
$$ x \in (A \cup B)^{c} \iff \text{non } (x \in A \text{ oppure } x \in B) \iff x \notin A \text{ e } x \notin B \iff x \in A^{c} \cap B^{c} . $$
Il passo centrale è la legge di De Morgan per gli enunciati. La seconda legge ha la stessa dimostrazione con «e» e «o» scambiati.
:::

::: lean thm:de-morgan-sets
:::

La @fig:de-morgan-sets mostra la prima legge. La stessa dimostrazione dà le leggi con un qualsiasi insieme $C$ al posto di $U$, come $C \setminus (A \cup B) = (C \setminus A) \cap (C \setminus B)$.

::: figure fig:de-morgan-sets {fig=f1-de-morgan-sets width=1.0}
La legge di De Morgan $(A \cup B)^{c} = A^{c} \cap B^{c}$. (a) L'unione di $A$ e $B$. (b) Il suo complementare in $U$. (c) I complementari di $A$ e di $B$, ciascuno con una tinta leggera. Le due tinte si sovrappongono nella regione scura, che è la regione di (b).
:::

## Leggi con le inclusioni

::: proposition prop:sets-subset-intersection (Inclusione e intersezione)
Per gli insiemi $A$ e $B$, $A \subseteq B$ se e solo se $A \cap B = A$.
:::

::: proof
Supponiamo $A \subseteq B$. Per il punto 5 della @prop:sets-basic-laws, $A \cap B \subseteq A$. Per l'altra inclusione, sia $x \in A$. Allora $x \in B$, poiché $A \subseteq B$, quindi $x \in A \cap B$. Quindi $A \cap B = A$.

Viceversa, supponiamo $A \cap B = A$, e sia $x \in A$. Allora $x \in A \cap B$, quindi $x \in B$. Quindi $A \subseteq B$.
:::

Lo stesso fatto vale per l'unione: $A \subseteq B$ se e solo se $A \cup B = B$. Lo dimostri nell'@exr:sets-union-subset.

## Una legge falsa

Non tutte le formule che sembrano giuste sono leggi. Vale $(A \cup B) \setminus B = A$ per tutti gli insiemi? Prova con $A = B = \{1\}$. Il membro di sinistra è $\{1\} \setminus \{1\} = \varnothing$, e quello destro è $\{1\}$. Quindi la formula è falsa, e un solo controesempio lo dimostra. La legge corretta è $(A \cup B) \setminus B = A \setminus B$: rimuovere $B$ rimuove anche la parte di $A$ che è dentro $B$.

::: check chk:sets-laws
1. Usa le regioni della @fig:venn-three per verificare $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$.
2. Dimostra $A \setminus B = A \cap B^{c}$ per sottoinsiemi $A$ e $B$ di $U$, con una catena di bicondizionali.
3. Vale $A \setminus (B \setminus C) = (A \setminus B) \setminus C$ per tutti gli insiemi? Prova con $A = B = C = \{1\}$.
:::
