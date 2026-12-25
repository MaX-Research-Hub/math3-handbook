---
title: Cofinalità, cardinali regolari e teorema di König
source: content/F3-set-theory/08-cofinality-konig/index.md
source_hash: "1a933f0a"
translator: agent
reviewed_by: ""
---

Ad alcuni cardinali infiniti si arriva da sotto con un percorso breve, ad altri no. Il cardinale $\aleph_\omega$ è il limite di $\aleph_0, \aleph_1, \aleph_2, \dots$, quindi una successione di lunghezza $\omega$ lo raggiunge. Nessuna successione di lunghezza $\omega$ raggiunge $\aleph_1$ o $\aleph_{\omega_1}$. La lunghezza minima di un percorso di questo tipo è la cofinalità. Divide i cardinali infiniti in regolari, ai quali non arriva nessun percorso più breve, e singolari. La @fig:cof-opening mostra due percorsi.

::: figure fig:cof-opening {fig=f3-cof-opening width=0.8}
Due percorsi verso gli aleph. Nella riga superiore, $\omega$ passi $\aleph_0, \aleph_1, \aleph_2, \dots$ raggiungono $\aleph_\omega$, quindi $\operatorname{cf} \aleph_\omega = \omega$. Nella riga inferiore, i passi superano $\aleph_\omega$ e $\aleph_{\omega+1}$, e sono necessari $\omega_1$ passi per raggiungere $\aleph_{\omega_1}$.
:::

La cofinalità controlla le potenze di cardinali. Il teorema di König afferma che una somma di cardinali è minore di un prodotto di cardinali maggiori. Dà $\kappa < \kappa^{\operatorname{cf} \kappa}$, e quindi $2^{\aleph_0} \ne \aleph_\omega$. Questo è quasi tutto ciò che ZFC dimostra sulla grandezza del continuo: Gödel, Cohen ed Easton hanno mostrato che gli altri valori sono coerenti con ZFC. Il capitolo finisce con le potenze $\kappa^\lambda$ sotto l'ipotesi del continuo generalizzata, la formula di Hausdorff e gli enunciati di Mathlib.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la cofinalità di un ordinale, e di ogni ordinale minore di $\varepsilon_0$ con l'@alg:cof-ordinal;
- dimostrare che $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$, che ogni cardinale successore è regolare, e che $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$ per un $\alpha$ limite;
- dimostrare il teorema di König con un ragionamento diagonale, e calcolare il punto diagonale per una famiglia finita con l'@alg:cof-konig-finite;
- dimostrare $\kappa < \kappa^{\operatorname{cf} \kappa}$ e $\operatorname{cf} 2^\kappa > \kappa$, e dedurre $2^{\aleph_0} \ne \aleph_\omega$;
- enunciare $\mathsf{CH}$, $\mathsf{GCH}$ e il teorema di Easton, e dire che cosa dimostra ZFC su $2^\kappa$;
- calcolare $\kappa^\lambda$ sotto $\mathsf{GCH}$, e usare la formula di Hausdorff;
- leggere gli enunciati di Mathlib `Ordinal.cof`, `Cardinal.IsRegular`, `Cardinal.sum_lt_prod` e `Cardinal.lt_power_cof_ord`.

## Prerequisiti

Ti servono gli ordinali, i successori e i limiti del Capitolo 3 (@def:wo-ordinal, @def:wo-successor, @def:wo-limit), e la forma normale del Capitolo 5 (@thm:oar-cantor-normal-form). Ti servono gli aleph, le somme, i prodotti e le potenze di cardinali, e la stima per l'unione del Capitolo 6 (@def:crd-aleph, @def:crd-family-sum, @def:crd-power, @thm:crd-union-bound, @thm:crd-hessenberg). Dalla Sezione 8.2 in poi usiamo l'assioma della scelta, come nel Capitolo 7 (@cor:cho-cardinal).
