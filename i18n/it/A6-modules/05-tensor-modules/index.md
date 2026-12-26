---
title: Prodotti tensoriali di moduli
source: content/A6-modules/05-tensor-modules/index.md
source_hash: "1e628ab1"
translator: agent
reviewed_by: ""
---

A2 ha costruito il prodotto tensoriale di due spazi vettoriali, lo spazio in cui le applicazioni bilineari diventano lineari. Questo capitolo lo costruisce per i moduli su un anello, dove la risposta può essere molto più piccola di quanto suggerisca A2: $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ ha due elementi e $\mathbb{Q} \otimes \mathbb{Z}/n$ ne ha uno. Il capitolo trova prima le applicazioni giuste da fattorizzare, cioè le applicazioni bilanciate. Poi costruisce $M \otimes_R N$ come quoziente di un gruppo abeliano libero e dimostra la sua proprietà universale. Calcola prodotti tensoriali su $\mathbb{Z}$, mostra che il prodotto tensoriale conserva l'esattezza solo a destra, cambia l'anello mediante estensione degli scalari e moltiplica algebre. Le ultime sezioni scrivono il prodotto tensoriale di due campi come prodotto di anelli, a partire dai fattori di un polinomio. Il pacchetto Go calcola questi prodotti tensoriali e i suoi test verificano i numeri principali del capitolo. La @fig:tnsm-opening mostra la proprietà universale, in generale e per $\mathbb{Z}/4 \otimes \mathbb{Z}/6$.

::: figure fig:tnsm-opening {fig=a6-tnsm-opening width=0.95}
La proprietà universale del prodotto tensoriale. (a) Un'applicazione bilanciata $\beta$ da $M \times N$ a un gruppo abeliano $A$ si fattorizza attraverso l'applicazione $\otimes$ con un unico omomorfismo $\tilde\beta$, la freccia tratteggiata. (b) Il caso $\mathbb{Z}/4 \times \mathbb{Z}/6$ su $\mathbb{Z}$: l'applicazione $(a, b) \mapsto ab \bmod 2$ è la più generale, e $\tilde\beta$ è un isomorfismo da $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ su $\mathbb{Z}/2$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un'applicazione è bilanciata e usare le applicazioni bilanciate per mostrare che un tensore non è $0$;
- costruire $M \otimes_R N$ da generatori e relazioni, enunciarne la proprietà universale e usarla;
- calcolare $\mathbb{Z}/m \otimes \mathbb{Z}/n$, $\mathbb{Q} \otimes A$, $R/I \otimes_R M$ e il prodotto tensoriale di due gruppi abeliani finitamente generati;
- fare il prodotto tensoriale di una successione esatta e dire dove l'esattezza può fallire;
- cambiare l'anello di un modulo o di una matrice mediante estensione degli scalari;
- moltiplicare nel prodotto tensoriale di due algebre, e trovare $M_m(k) \otimes M_n(k)$ e $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$;
- scrivere il prodotto tensoriale di due campi della forma $k[x]/(f)$ come prodotto di anelli, a mano e con il programma del capitolo.

## Prerequisiti

Dal Capitolo 11 di A2 servono il [[tensor-product|prodotto tensoriale]] di spazi vettoriali e la sua proprietà universale (@def:tp-tensor-product, @thm:tp-universal, @thm:tp-basis), il [[kronecker-product|prodotto di Kronecker]] e le sue regole (@def:tp-kronecker, @prop:tp-kronecker-rules, @prop:tp-kronecker-eigen) e la complessificazione (@def:tp-complexification). Dal Capitolo 7 di A2 serve la [[companion-matrix|matrice compagna]] (@def:rcf-companion, @thm:rcf-cyclic-companion). Da A4 servono gli [[quotient-ring|anelli quoziente]] e le radici aggiunte (@prop:rquo-irreducible-maximal), il teorema cinese dei resti per gli anelli (@thm:rcrt-crt, @prop:rcrt-idempotent-split) e il lemma di Gauss (@thm:pring-gauss-lemma). Servono anche i [[free-module|moduli liberi]], le somme dirette e le presentazioni (@def:modh-free, @thm:modh-free-universal, @def:modh-direct-sum, @def:modh-presentation), e la [[smith-normal-form|forma normale di Smith]] con la struttura dei gruppi abeliani finiti (@cor:snf-abelian-groups, @thm:snf-elementary). Dal Capitolo 1 servono i [[right-module|moduli destri]] e i [[bimodule|bimoduli]] (@def:lmod-right-module, @def:lmod-bimodule), e dal Capitolo 2 le successioni esatte di moduli (@ex:exsq-two).
