---
title: Riepilogo
source: content/F6-category-theory/05-limits/summary.md
source_hash: "257c57a4"
translator: agent
reviewed_by: ""
---

- Un oggetto terminale ha esattamente un morfismo da ogni oggetto, e un oggetto iniziale ha esattamente un morfismo verso ogni oggetto. Due oggetti terminali sono isomorfi per esattamente un isomorfismo (@prop:lim-terminal-unique).
- Un prodotto di $X$ e $Y$ è un oggetto con due proiezioni attraverso cui ogni coppia di morfismi si fattorizza in modo unico, e un coprodotto è il duale (@def:lim-product). I prodotti sono i prodotti diretti di insiemi, gruppi, anelli e spazi. I coprodotti sono l'unione disgiunta, la somma diretta di gruppi abeliani e il prodotto libero di gruppi (@ex:lim-coproducts).
- Un equalizzatore di $f, g \colon X \to Y$ è il morfismo universale $e$ con $f \circ e = g \circ e$, e un coequalizzatore è il duale (@def:lim-equalizer). Il nucleo di un omomorfismo è un equalizzatore (@prop:lim-kernel-equalizer), e gli insiemi quoziente, i gruppi quoziente e gli spazi quoziente sono coequalizzatori (@ex:lim-coequalizers).
- Un quadrato di pullback rende universale il prodotto fibrato $X \times_Z Y$, e un quadrato di pushout incolla due oggetti lungo un terzo (@def:lim-pullback). I quadrati di pullback si incollano (@prop:lim-pasting), e il pullback di un monomorfismo è un monomorfismo (@prop:lim-mono-pullback). Le somme wedge, gli spazi di aggiunzione e i prodotti liberi amalgamati sono pushout (@ex:lim-pushouts).
- Un diagramma è un funtore $D \colon J \to \mathcal{C}$ da una categoria piccola (@def:lim-diagram). Un cono su di esso è una famiglia di morfismi che commuta con $D$ (@def:lim-cone), e un limite è un cono terminale (@def:lim-limit). I limiti sono unici a meno di un unico isomorfismo (@thm:lim-unique). In $\mathsf{Set}$ il limite è l'insieme delle famiglie compatibili, e il colimite è un quoziente dell'unione disgiunta (@prop:lim-set). I numeri $p$-adici sono il limite degli anelli $\mathbb{Z}/p^n$.
- Ogni limite è un equalizzatore di due morfismi tra prodotti (@thm:lim-products-equalizers). Quindi $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Mod}_R$, $\mathsf{Ring}$ e $\mathsf{Top}$ sono complete, e $\mathsf{Top}$ prende le topologie iniziale e finale (@thm:lim-top). Un insieme parzialmente ordinato è completo esattamente quando è un reticolo completo (@prop:lim-complete-lattice). La categoria dei campi non ha un prodotto di $\mathbb{F}_2$ e $\mathbb{F}_3$ (@prop:lim-fields).
- Un funtore può conservare, riflettere o creare limiti (@def:lim-preserves). I funtori Hom conservano i limiti (@thm:lim-hom-preserves). Il funtore dimenticante $\mathsf{Grp} \to \mathsf{Set}$ crea limiti (@prop:lim-grp-creates) ma non conserva i coprodotti. Il funtore dimenticante $\mathsf{Top} \to \mathsf{Set}$ conserva limiti e colimiti e non crea nessuno dei due. I limiti in una categoria di funtori si calcolano in ogni oggetto (@thm:lim-pointwise), e i limiti commutano con i limiti (@cor:lim-commute).
- Una categoria filtrante ha maggioranti per gli oggetti e per i morfismi paralleli (@def:lim-filtered). In un colimite filtrante di insiemi, due elementi sono uguali quando diventano uguali in uno stadio successivo (@prop:lim-filtered-set). I razionali e il gruppo di Prüfer sono colimiti filtranti. I colimiti filtranti di insiemi commutano con i limiti finiti (@thm:lim-filtered-commute), e le ipotesi sono necessarie.
- Il pacchetto `finlim` calcola i limiti di diagrammi finiti di insiemi finiti come famiglie compatibili, i colimiti tramite union-find, e verifica la proprietà universale di un cono testando tutti i coni con un dato vertice.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle f, g \rangle$ | il morfismo in un prodotto con componenti $f$ e $g$ | @sec:lim-products |
| $[f, g]$ | il morfismo da un coprodotto con componenti $f$ e $g$ | @sec:lim-products |
| $X \times_Z Y$ | il prodotto fibrato di due applicazioni $f$ da $X$ a $Z$ e $g$ da $Y$ a $Z$, l'vertice di un quadrato di pullback | @sec:lim-pullbacks |
| $B \sqcup_A C$ | il pushout di due applicazioni $f$ da $A$ a $B$ e $g$ da $A$ a $C$, l'incollamento di $B$ e $C$ lungo $A$ | @sec:lim-pullbacks |
| $\lim D$ | il limite di un diagramma $D$ | @sec:lim-general |
| $\operatorname{colim} D$ | il colimite di un diagramma $D$ | @sec:lim-general |
