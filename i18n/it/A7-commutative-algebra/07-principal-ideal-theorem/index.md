---
title: Il teorema dell'ideale principale di Krull
source: content/A7-commutative-algebra/07-principal-ideal-theorem/index.md
source_hash: "02385c18"
translator: agent
reviewed_by: ""
---

Nello spazio un'equazione individua una superficie, e due equazioni individuano una curva. La cubica gobba è una curva, ma per il suo ideale servono tre generatori. Due superficie quadriche la contengono, ma condividono anche una retta (@fig:kpit-opening). In questo capitolo confrontiamo due numeri associati a un ideale: quanti generatori richiede e di quanto abbassa la dimensione. Il secondo numero è l'altezza.

::: figure fig:kpit-opening {fig=a7-kpit-opening width=0.8}
La cubica gobba nella carta $w = 1$, dove è la curva $(z^3, z^2, z)$. Le superficie quadriche $xz = y^2$ e $y = z^2$ la contengono entrambe. Condividono anche la retta $y = z = 0$, tratteggiata, quindi due delle tre equazioni da sole non individuano la cubica.
:::

Il teorema dell'ideale principale di Krull afferma che in un anello noetheriano un primo minimale sopra un elemento ha altezza al più $1$. Il suo teorema dell'altezza estende questo risultato a $n$ elementi con altezza al più $n$, e un teorema viceversa mostra che il valore $n$ è raggiunto. Da questi risultati derivano la finitezza della dimensione di ogni anello locale noetheriano e la dimensione di un anello di polinomi $A[x]$. Si ottengono anche un criterio per la fattorizzazione unica basato sui primi di altezza $1$ e una limitazione per la dimensione di una fibra. L'esempio di Nagata mostra che un anello noetheriano può comunque avere dimensione infinita.

## Obiettivi

Dopo questo capitolo saprai:

- usare lo scansamento dei primi per trovare un elemento di un ideale fuori da un numero finito di primi;
- calcolare l'altezza di un ideale a partire dai suoi primi minimali e confrontarla con la dimensione del quoziente;
- dimostrare il teorema dell'ideale principale mediante potenze simboliche e lunghezza, e il teorema dell'altezza per induzione;
- limitare la dimensione di un anello locale noetheriano con il numero di generatori del suo ideale massimale;
- scegliere dei generatori uno alla volta in modo che un primo di altezza $n$ sia minimale sopra $n$ elementi;
- dimostrare che $\dim A[x] = \dim A + 1$ per un anello noetheriano $A$, e riconoscere la fattorizzazione unica dai primi di altezza $1$;
- dimostrare che l'ideale della cubica gobba ha altezza $2$ e richiede tre generatori, e limitare la dimensione di un anello su un anello locale mediante la sua fibra.

## Prerequisiti

Da A4 servono gli [[noetherian-ring|anelli noetheriani]] con il [[hilbert-basis-theorem|teorema della base di Hilbert]] (Capitolo 11) e i [[unique-factorization-domain|domini a fattorizzazione unica]] (Capitolo 4). Da A6 servono il [[nakayama-lemma|lemma di Nakayama]] e la [[module-length|lunghezza]] (Capitoli 9 e 12). Da questo volume servono l'[[prime-height|altezza di un primo]], la [[krull-dimension|dimensione di Krull]] e gli [[minimal-prime-ideal|primi minimali]] (Capitolo 1). Servono inoltre la [[ring-localization|localizzazione]] e le [[ring-map-fibre|fibre]] (Capitolo 2), e gli anelli artiniani (Capitolo 3). Le dimostrazioni usano anche le [[symbolic-power|potenze simboliche]] (Capitolo 4), le [[integral-extension|estensioni intere]] (Capitolo 5) e la dimensione delle algebre affini (Capitolo 6).
