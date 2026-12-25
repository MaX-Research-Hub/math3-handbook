---
title: Riepilogo
source: content/F6-category-theory/10-monoidal-closed/summary.md
source_hash: "31f70440"
translator: agent
reviewed_by: ""
---

- Una categoria monoidale ha un prodotto $A \otimes B$ di oggetti e morfismi, un oggetto unità $I$ e isomorfismi naturali $\alpha$, $\lambda$ e $\rho$ che soddisfano il pentagono e il triangolo (@def:mcc-monoidal). Insiemi, spazi vettoriali, endofuntori e matrici ne danno esempi.
- Per il teorema di coerenza, tutti i diagrammi costruiti con $\alpha$, $\lambda$ e $\rho$ commutano (@thm:mcc-coherence). Un funtore monoidale lasso ha un morfismo naturale $\varphi \colon F(A) \otimes F(B) \to F(A \otimes B)$, e il funtore dello spazio vettoriale libero è forte (@prop:mcc-free-strong).
- Un intreccio è un isomorfismo naturale $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ che soddisfa due esagoni, ed è una simmetria quando $\sigma_{B, A} \sigma_{A, B} = 1$ (@def:mcc-braided). Sugli spazi vettoriali graduati la regola dei segni è una simmetria che non è lo scambio (@prop:mcc-graded-symmetric).
- Un oggetto monoide ha $\mu \colon M \otimes M \to M$ e $\eta \colon I \to M$ con le leggi del monoide scritte come equazioni tra morfismi (@def:mcc-monoid-object). Gli oggetti monoidi sono i monoidi, gli anelli, le algebre e i monoidi topologici in quattro categorie (@thm:mcc-monoid-objects), e le monadi tra gli endofuntori (@thm:mcc-endofunctor-monads).
- Una categoria monoidale è chiusa quando ogni $- \otimes A$ ha un aggiunto destro $[A, -]$ (@def:mcc-closed). Gli spazi vettoriali sono chiusi con $[V, W] = \operatorname{Hom}(V, W)$ (@thm:mcc-vect-closed).
- Una categoria cartesiana chiusa ha esponenziali $B^A$ con $\operatorname{ev} \colon B^A \times A \to B$ (@def:mcc-cartesian-closed). Gli insiemi, le categorie piccole e i prefasci formano categorie cartesiane chiuse (@thm:mcc-set-ccc, @thm:mcc-presheaf-ccc). Gli spazi topologici non lo sono (@prop:mcc-top-not-ccc), ma uno spazio di Hausdorff localmente compatto è esponenziabile (@prop:mcc-exponential-law).
- In una categoria cartesiana chiusa, i prodotti si distribuiscono sui coprodotti (@prop:mcc-distributive). Quindi una categoria con un oggetto nullo e un oggetto non nullo non è cartesiana chiusa.
- I termini del $\lambda$-calcolo con tipi semplici sono morfismi di ogni categoria cartesiana chiusa, con l'astrazione come trasposta (@eq:mcc-interpretation), e valgono le regole $\beta$ ed $\eta$ (@prop:mcc-beta-eta). I termini formano la categoria cartesiana chiusa libera.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \otimes B$ | il prodotto monoidale di due oggetti o di due morfismi di una categoria monoidale | @sec:mcc-monoidal |
| $I$ | l'oggetto unità di una categoria monoidale | @sec:mcc-monoidal |
| $\alpha_{A, B, C}$ | l'associatore di una categoria monoidale, da $(A \otimes B) \otimes C$ a $A \otimes (B \otimes C)$ | @sec:mcc-monoidal |
| $\lambda_{A}$ | l'unitore sinistro di una categoria monoidale, da $I \otimes A$ ad $A$ | @sec:mcc-monoidal |
| $\rho_{A}$ | l'unitore destro di una categoria monoidale, da $A \otimes I$ ad $A$ | @sec:mcc-monoidal |
| $\sigma_{A, B}$ | l'intreccio di una categoria monoidale intrecciata, da $A \otimes B$ a $B \otimes A$ | @sec:mcc-braided |
| $[A, B]$ | l'Hom interno di due oggetti $A$ e $B$ di una categoria monoidale chiusa | @sec:mcc-closed |
| $B^{A}$ | l'oggetto esponenziale di $A$ e $B$ in una categoria cartesiana chiusa | @sec:mcc-closed |
| $\operatorname{ev}$ | il morfismo di valutazione di un Hom interno o di un oggetto esponenziale | @sec:mcc-closed |
