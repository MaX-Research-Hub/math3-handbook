---
title: Gli schemi in Lean, e dove porta tutto questo
source: content/G13-schemes/12-functor-of-points/09-fop-next.md
source_hash: "973531b5"
translator: agent
reviewed_by: ""
---

## In Mathlib

La libreria Mathlib [@mathlib2026] definisce uno schema come uno spazio localmente anellato che è localmente lo spettro di un anello, come nel Capitolo 3. Il funtore $h_X$ è `CategoryTheory.yoneda.obj X`. La *topologia di Zariski* sulla categoria degli schemi è una lista delle famiglie che contano come ricoprimenti, `AlgebraicGeometry.Scheme.zariskiTopology`. Un'istanza con nome `subcanonical_zariskiTopology` è la @prop:fop-sheaf, e il @thm:fop-representable è `AlgebraicGeometry.Scheme.LocalRepresentability.isRepresentable`. Uno schema in gruppo è un oggetto di gruppo `CategoryTheory.GrpObj` nella categoria dei $S$-schemi. Per gli schemi affini questo è un'algebra di Hopf. Il funtore della grassmanniana è presente come `Module.Grassmannian.functor`, con i quozienti al posto dei sottospazi. Il file elenca ancora come lavoro aperto il teorema che uno schema lo rappresenta.

I matematici hanno formalizzato anche oggetti molto più recenti. Nel 2020 Buzzard, Commelin e Massot hanno definito gli spazi perfectoidi in Lean [@buzzardcommelinmassot2020]. Nel dicembre 2020 Scholze chiese una prova formale di un teorema sugli spazi vettoriali liquidi [@scholze2022]. Un gruppo attorno a Commelin lo completò nel 2022 [@leanliquid2022]. Questo *Liquid Tensor Experiment* richiese gli insieme condensati, che ora sono in Mathlib come `Condensed`.

## Quattro strade

Dove si può andare da qui? La @fig:fop-map mostra quattro volumi.

::: figure fig:fop-map {fig=g13-fop-map width=0.95}
Quattro strade da questo volume. Ogni casella indica da quale parte di G13 la strada ha origine.
:::

*Coomologia degli schemi (G14).* Per un sottoschema chiuso $Z \subseteq X$ non ogni sezione di $\mathcal{O}_Z(n)$ è la restrizione di una sezione su $X$. I gruppi di coomologia misurano ciò che manca. Con essi i teoremi che questo volume ha solo enunciato ottengono una dimostrazione, per esempio la costanza del polinomio di Hilbert.

*Coomologia étale (G19).* La condizione di fascio della @def:fop-sheaf usa ricoprimenti per aperti. Possiamo prendere come ricoprimenti le applicazioni étale, oppure quelle piatto-faithfully piatte e quasicompatte. Il funtore di uno schema è ancora un fascio per esse, e il passo principale è la discesa del Capitolo 11. Questa topologia più fine dà gruppi di coomologia che contano i punti sui campi finiti.

*Stack e moduli (G23).* Le curve di genere $g$ non hanno uno spazio dei moduli fine. Uno stack manda $T$ in una categoria di famiglie e non solo in un insieme.

*Matematica condensata (X6).* Qui gli oggetti di prova non sono anelli. Sono insieme profiniti, limiti di insieme finiti, come gli interi $p$-adici. Un *insieme condensato* è un funtore su di essi che è un fascio rispetto ai ricoprimenti formati da un numero finito di applicazioni la cui immagine totale è tutto. Così uno spazio topologico $X$ diventa il funtore $T \mapsto \{\text{mappe continue } T \to X\}$. Hai già visto tutte le idee: oggetti di prova, ricoprimenti, fasci e il lemma di Yoneda.

::: check chk:fop-next
1. Quale enunciato di questo capitolo dice che la topologia di Zariski è «subcanonical», cioè che ogni funtore $h_X$ è un fascio?
2. In Mathlib un punto della grassmanniana è un quoziente. Quale quoziente di $A^n$ appartiene a un sommando diretto $W$ di rango $r$, e quanto vale il suo rango?
3. Sia $T$ un insieme profinito con infiniti punti. Perché un'applicazione $T \to \mathbb{R}$ è più di una famiglia di numeri reali?
:::
