---
title: Estensioni algebriche e campi di spezzamento
source: content/A5-galois-theory/02-splitting-fields/index.md
source_hash: "81e1795d"
translator: agent
reviewed_by: ""
---

Il polinomio $x^3 - 2$ ha tre radici complesse: il numero reale $\theta = \sqrt[3]{2}$ e i due numeri $\omega\theta$ e $\omega^2\theta$, con $\omega = e^{2\pi i/3}$ (@fig:splf-opening). Ciascuna radice genera un campo di grado 3 su $\mathbb{Q}$. I tre campi sono isomorfi, poiché ciascuno è una copia di $\mathbb{Q}[x]/(x^3 - 2)$. Però ciascuno contiene una sola radice, senza le altre due. Quanto è grande il più piccolo campo che contiene tutte e tre le radici?

::: figure fig:splf-opening {fig=a5-splf-opening width=0.95}
Le tre radici di $x^3 - 2$ nel piano complesso, con $\theta = \sqrt[3]{2}$. Ciascuna radice genera un campo di grado 3 su $\mathbb{Q}$: $\mathbb{Q}(\theta)$ è contenuto in $\mathbb{R}$, mentre $\mathbb{Q}(\omega\theta)$ e $\mathbb{Q}(\omega^2\theta)$ non lo sono. Ciascuno dei tre campi contiene una sola radice. Il più piccolo campo che contiene tutte e tre è $\mathbb{Q}(\theta, \omega)$, di grado 6.
:::

La risposta è $\mathbb{Q}(\theta, \omega)$, di grado 6, e questo capitolo costruisce campi di questo tipo per ogni polinomio. Un campo di spezzamento di $f$ su $K$ è un campo generato su $K$ da tutte le radici di $f$. La costruzione di Kronecker del Capitolo 1, ripetuta una volta per ciascuna radice, mostra che un campo di spezzamento esiste. Un teorema sull'estensione degli isomorfismi mostra che è unico a meno di isomorfismo. Lo stesso teorema conta gli automorfismi del campo di spezzamento che fissano $K$. Gli automorfismi permutano le radici e, per $x^3 - 2$, sono tutte e sei le permutazioni delle tre radici cubiche. Questi gruppi di automorfismi sono l'oggetto del resto del volume.

L'ultima sezione presenta lo strumento più antico della teoria. Un'espressione nelle radici che non cambia quando le radici vengono permutate è un polinomio nei coefficienti. Questo è il teorema fondamentale sui polinomi simmetrici. Con esso calcoliamo le somme di potenze delle radici, con le identità di Newton, e troviamo come risultante un polinomio su $\mathbb{Q}$ che ha la radice $\sqrt 2 + \sqrt[3]{3}$, senza usare l'algebra lineare in $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$. Un pacchetto Go scrive i polinomi simmetrici con quelli elementari e calcola risultanti con razionali esatti.

## Obiettivi

Dopo questo capitolo saprai:

- trovare il campo di spezzamento di un polinomio su $\mathbb{Q}$ o su un campo finito, e calcolare il suo grado;
- estendere un isomorfismo di campi a un'estensione semplice e a un campo di spezzamento, e contare le estensioni;
- elencare gli automorfismi di un piccolo campo di spezzamento come permutazioni delle radici, come per $\mathbb{Q}(\sqrt 2, \sqrt 3)$ e $\mathbb{Q}(\sqrt[3]{2}, \omega)$;
- scrivere un polinomio simmetrico come polinomio in quelli elementari, e calcolare le somme di potenze delle radici con le identità di Newton;
- calcolare un risultante, e usarlo per trovare un polinomio che ha la radice $\alpha + \beta$.

## Prerequisiti

Dal Capitolo 1 servono le [[field-extension|estensioni di campi]], il [[algebraic-degree|grado]] e il [[element-minimal-polynomial|polinomio minimo]] di un elemento algebrico, e la struttura $K(\alpha) \cong K[x]/(m_\alpha)$. Da A4 servono la [[adjoined-root|radice aggiunta]] (Capitolo 2), gli [[ring-isomorphism|isomorfismi di anelli]] e i [[multivariate-polynomial-ring|polinomi in più variabili]] (Capitolo 5). Da A3 servono il [[symmetric-group|gruppo simmetrico]], il [[klein-four-group|gruppo di Klein]] e gli [[automorphism|automorfismi]]. Da A1 servono i [[determinant|determinanti]]. Da S15 servono le [[vieta-formulas|formule di Viète]] e le [[symmetric-expression|espressioni simmetriche]] nelle due radici di un'equazione di secondo grado.
