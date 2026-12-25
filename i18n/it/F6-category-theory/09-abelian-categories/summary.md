---
title: Riepilogo
source: content/F6-category-theory/09-abelian-categories/summary.md
source_hash: "153ee416"
translator: agent
reviewed_by: ""
---

- Un oggetto nullo è iniziale e terminale, e determina un morfismo nullo $X \to 0 \to Y$ fra due oggetti qualsiasi (@def:abc-zero). Gli insiemi puntati, i gruppi e i moduli hanno oggetti nulli, gli insiemi no.
- Una categoria preadditiva ha gruppi abeliani di morfismi con composizione bilineare (@def:abc-preadditive). Un biprodotto $A \oplus B$ soddisfa cinque equazioni, ed è un prodotto e un coprodotto (@thm:abc-biproduct).
- Una categoria additiva è preadditiva con un oggetto nullo e biprodotti (@def:abc-additive). I suoi morfismi fra biprodotti sono matrici, e la composizione è il prodotto di matrici (@prop:abc-matrices).
- Un nucleo $\ker f$ è un morfismo universale $k$ tale che $f k = 0$, e un conucleo $\operatorname{coker} f$ è il suo duale (@def:abc-kernel). In una categoria preadditiva, $f$ è un monomorfismo esattamente quando $f g = 0$ implica $g = 0$ (@prop:abc-mono-kernel).
- Una categoria abeliana è additiva, ha nuclei e conuclei, e ogni monomorfismo è un nucleo e ogni epimorfismo è un conucleo (@def:abc-abelian). Una categoria additiva con nuclei e conuclei è abeliana esattamente quando ogni applicazione $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ è un isomorfismo (@thm:abc-coimage-image).
- I moduli, i gruppi abeliani finiti e le categorie di funtori in una categoria abeliana sono abeliane (@prop:abc-functor-category). I gruppi abeliani liberi di rango finito formano una categoria additiva con nuclei e conuclei, ma non abeliana (@prop:abc-free-not-abelian).
- Un funtore additivo è esatto a sinistra quando manda ogni successione esatta breve in una successione esatta a sinistra, ed è esatto a destra quando il risultato è esatto a destra (@def:abc-exact-functor). Il funtore $\operatorname{Hom}(A, -)$ è esatto a sinistra (@thm:abc-hom-left-exact). Un aggiunto destro è esatto a sinistra e un aggiunto sinistro è esatto a destra (@prop:abc-adjoint-exact).
- Il lemma dei cinque (@thm:abc-five) e il lemma del serpente (@thm:abc-snake) si dimostrano inseguendo gli elementi nei moduli. Il lemma del serpente dà un'applicazione di connessione $\delta \colon \ker c \to \operatorname{coker} a$ e una successione esatta a sei termini.
- Il teorema di Freyd-Mitchell immerge ogni categoria abeliana piccola in una categoria di moduli tramite un funtore esatto pienamente fedele (@thm:abc-freyd-mitchell). Quindi gli inseguimenti nei moduli dimostrano i lemmi sui diagrammi in ogni categoria abeliana.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \oplus B$ | il biprodotto di due oggetti di una categoria preadditiva | @sec:abc-additive |
| $\ker f$ | il nucleo di un morfismo $f$, un morfismo universale $k$ con $f k = 0$ | @sec:abc-kernels |
| $\operatorname{coker} f$ | il conucleo di un morfismo $f$, un morfismo universale $c$ con $c f = 0$ | @sec:abc-kernels |
| $\operatorname{coim} f$ | la coimmagine di un morfismo $f$, il conucleo del suo nucleo | @sec:abc-abelian |
| $\operatorname{im} f$ | l'immagine di un morfismo $f$, il nucleo del suo conucleo | @sec:abc-abelian |
