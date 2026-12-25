---
title: Perché un sistema di dimostrazioni
source: content/F2-logic/03-propositional-deduction/01-pnd-why.md
source_hash: "7193ae81"
translator: agent
reviewed_by: ""
---

Una tavola di verità stabilisce se una formula è una tautologia, e il Capitolo 2 ha reso la decisione più rapida in molti casi. Allora perché abbiamo bisogno di dimostrazioni? Questa sezione dà tre motivi e poi espone ciò che un sistema di dimostrazioni deve fornire.

## Tre limiti della tavola

Il primo limite è la dimensione. Una formula in $n$ variabili ha una tavola con $2^n$ righe (@alg:plf-truth-table). Sia $\varphi$ una qualsiasi formula in 40 variabili. La tavola di $\varphi \to \varphi$ ha $2^{40}$ righe, circa $10^{12}$, ma il motivo per cui è una tautologia sta in una riga: se $\varphi$ è vera, allora $\varphi$ è vera. Una dimostrazione può usare la forma della formula, la tavola no.

Il secondo limite è quello dei quantificatori. Il Capitolo 5 aggiunge formule come $\forall x\, (P(x) \to P(x))$, la cui variabile $x$ varia su un insieme che può essere infinito. Una formula così non ha nessuna tavola finita. Ma il ragionamento «prendi un qualsiasi $x$; se $P(x)$, allora $P(x)$» è comunque una dimostrazione breve. I metodi che si limitano a calcolare non arrivano alla logica del primo ordine, e i metodi che dimostrano sì. Il Capitolo 6 estende le regole di questo capitolo ai quantificatori.

Il terzo limite è la fiducia. Una tavola risponde «tautologia» o «non è una tautologia», e non dà nessuna ragione che un lettore possa seguire. Una dimostrazione è una catena di passi, e ogni passo si può verificare da solo. F1 ha definito una dimostrazione come una sequenza di enunciati in cui ogni enunciato è un'ipotesi, un fatto noto, oppure segue da enunciati precedenti per una regola logica (@def:proof). Quella definizione non dice che cosa sia «una regola logica». Un lettore di F1 ha accettato il modus ponens, la dimostrazione per casi e la dimostrazione per assurdo perché coincidono con le tavole di verità di F1, Capitolo 1. Questo capitolo rende esplicito e finito l'elenco delle regole.

## Che cosa fornisce un sistema di dimostrazioni

Un sistema di dimostrazioni per la logica proposizionale fissa un insieme di oggetti, le dimostrazioni, e per ogni dimostrazione indica quale formula dimostra e da quali ipotesi. Gli chiediamo quattro cose.

1. Ogni dimostrazione è un oggetto finito, costruito a partire da formule mediante un elenco fisso di regole.
2. Un algoritmo può verificare se un oggetto è una dimostrazione di $\varphi$ da ipotesi date, in un tempo che cresce lentamente con la dimensione dell'oggetto.
3. Il sistema è corretto: ogni formula che dimostra da $\Gamma$ è una conseguenza semantica di $\Gamma$ (@def:plf-consequence).
4. Il sistema è completo: ogni conseguenza semantica di $\Gamma$ ha una dimostrazione da $\Gamma$.

La deduzione naturale, definita nella @sec:pnd-trees, ha tutte e quattro le proprietà. La @sec:pnd-checking dà l'algoritmo per la proprietà 2, e il Capitolo 4 dimostra le proprietà 3 e 4. La proprietà 2 è ciò di cui ha bisogno un assistente di dimostrazione come Lean: F4 enuncia teoremi di matematica in Lean, e Lean verifica ogni dimostrazione con un programma di questo tipo.

Le proprietà 1 e 2 non dicono nulla su come trovare una dimostrazione. Una derivazione di una tautologia può essere molto più breve della sua tavola, come per $\varphi \to \varphi$ sopra. Ma non si conosce nessun metodo che trovi una dimostrazione breve per ogni tautologia, e le questioni del Capitolo 2 sul SAT tornano qui in una forma nuova. Questo libro non le tratta oltre.

## Due linguaggi

Una derivazione è un oggetto matematico, un albero di formule, e noi dimostriamo teoremi sulle derivazioni. Quindi ci sono due linguaggi in gioco, come nella @fig:plf-object-meta. Le formule della derivazione stanno nel linguaggio oggetto. Le affermazioni sulle derivazioni, come «questo albero è una derivazione di $\varphi$ da $\Gamma$» oppure «ogni derivazione ha un numero finito di ipotesi», stanno nel metalinguaggio, che è l'italiano con la matematica di F1. Il simbolo $\vdash$ della @sec:pnd-trees appartiene al metalinguaggio, come $\models$ del Capitolo 1. La connettivo $\to$ appartiene al linguaggio oggetto. Una parte coerente di questo capitolo mette in relazione i due: la regola ${\to}\mathrm{I}$ della @sec:pnd-and-implies trasforma una derivazione di $\psi$ da $\varphi$, un fatto del metalinguaggio, in una derivazione della formula $\varphi \to \psi$.

::: check chk:pnd-why
1. Quante righe ha la tavola di $(p_1 \wedge \dots \wedge p_{30}) \to p_1$? Spiega in una riga perché è una tautologia.
2. Quali di queste stanno nel linguaggio oggetto: $p \to q$, «$p \to q$ è una tautologia», $\{p\} \models q$?
3. Un sistema dimostra ogni formula. Quali delle quattro proprietà falliscono?
:::
