---
title: "La corrispondenza di Curry-Howard"
source: content/F7-type-theory/03-curry-howard/index.md
source_hash: "250fc16f"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha assegnato a ogni λ-termine un tipo, e le sue regole sembravano regole logiche: la regola ${\to}\mathrm{E}$ è il modus ponens, e la regola ${\to}\mathrm{I}$ dimostra un'implicazione a partire da una derivazione sotto un'ipotesi. Questo capitolo mostra che la somiglianza è esatta. Un tipo è una formula, un termine di quel tipo è una derivazione della formula nella deduzione naturale intuizionistica, e un passo di riduzione del termine elimina una deviazione dalla derivazione. La @fig:cuho-opening mostra una derivazione e il suo termine affiancati.

::: figure fig:cuho-opening {fig=f7-cuho-opening width=1.0}
Una dimostrazione in due forme. A sinistra, la derivazione in deduzione naturale di $(p \to q) \to (q \to r) \to p \to r$, con le etichette $1$, $2$, $3$ sulle ipotesi e sulle regole che le scaricano. A destra, il suo termine di prova, $\lambda x_1{:}p \to q.\lambda x_2{:}q \to r.\lambda x_3{:}p.x_2(x_1 x_3)$, come albero. Ogni regola ${\to}\mathrm{I}$ con etichetta $n$ è una $\lambda x_n$, ogni regola ${\to}\mathrm{E}$ è un'applicazione, e ogni ipotesi con etichetta $n$ è la variabile $x_n$.
:::

Il capitolo parte dall'interpretazione di Brouwer, Heyting e Kolmogorov, in cui una dimostrazione è una costruzione, e la corrispondenza di Curry e Howard rende questa interpretazione precisa. La normalizzazione forte del Capitolo 2 diventa allora un teorema sulle dimostrazioni: le derivazioni in forma normale hanno la proprietà della sottoformula, e quindi la logica è coerente e ha la proprietà della disgiunzione. Una ricerca di termini e modelli di Kripke decidono cosa dimostra la logica intuizionistica, e la traduzione di Gödel e Gentzen immerge la logica classica in essa. Il pacchetto Go `examples/F7/cuho` verifica ogni affermazione su una formula nel testo.

## Obiettivi

Dopo questo capitolo sei in grado di:

- leggere una formula della logica intuizionistica come un tipo, e una derivazione come un termine, in entrambe le direzioni;
- trovare le deviazioni in una derivazione, eliminarle, e usare le derivazioni in forma normale per dimostrare la coerenza, la proprietà della sottoformula e la proprietà della disgiunzione;
- decidere mediante una ricerca di termini se una formula costruita con $\to$, $\wedge$ e $\bot$ è derivabile in modo intuizionistico;
- costruire un contromodello di Kripke per una formula non derivabile, e dimostrare la correttezza e la completezza della logica intuizionistica per modelli di Kripke finiti;
- tradurre una derivazione classica in una intuizionistica mediante la doppia negazione, e dire che cosa fa Lean con la logica classica.

## Prerequisiti

Ti serve il Capitolo 2: i giudizi di tipizzazione (@def:stlc-typing), i prodotti e le somme della @sec:stlc-rules, la conservazione del tipo (@thm:stlc-subject-reduction) e il metodo di Tait (@sec:stlc-tait). Da F2 ti servono la deduzione naturale (@def:pnd-rule, @def:pnd-derivation), la [[intuitionistic-logic|logica intuizionistica]] (@def:pnd-intuitionistic) e il verificatore dell'@alg:pnd-check, il cui formato testuale per le derivazioni è quello letto dai programmi di questo capitolo. Da F4 ti serve l'interpretazione delle proposizioni come tipi in Lean (@def:typ-propositions-as-types).
