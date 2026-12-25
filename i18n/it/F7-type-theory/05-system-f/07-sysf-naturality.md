---
title: "Collegamento: naturalità"
source: content/F7-type-theory/05-system-f/07-sysf-naturality.md
source_hash: "39bb212d"
translator: agent
reviewed_by: ""
---

Questa sezione si collega a F6: legge il teorema gratuito delle liste come quadrato di una trasformazione naturale. I capitoli successivi non dipendono da essa.

## Teoremi gratuiti e trasformazioni naturali {#sec:sysf-link-f6 link=F6}

In F6, un funtore $F$ agisce sugli oggetti e sui morfismi (@def:fnt-functor), e una trasformazione naturale $\alpha \colon F \Rightarrow G$ è una famiglia di morfismi $\alpha_X \colon F(X) \to G(X)$ con $G(f) \circ \alpha_X = \alpha_Y \circ F(f)$ per ogni $f \colon X \to Y$ (@def:fnt-natural). Le liste finite danno un funtore $\mathrm{List} \colon \mathsf{Set} \to \mathsf{Set}$: manda un insieme $S$ nell'insieme delle liste finite di elementi di $S$, e una funzione $f$ nella funzione che applica $f$ a ogni elemento. L'inversione delle liste, presa su ogni insieme $S$, è una famiglia $\mathrm{rev}_S$, e il quadrato
$$ \mathrm{List}(f) \circ \mathrm{rev}_S = \mathrm{rev}_T \circ \mathrm{List}(f) \qquad (f \colon S \to T) $$
vale, poiché entrambi i membri mandano $[s_1, \dots, s_n]$ in $[f(s_n), \dots, f(s_1)]$. Quindi $\mathrm{rev}$ è una trasformazione naturale da $\mathrm{List}$ a sé stesso.

La @prop:sysf-map è lo stesso quadrato dentro il Sistema F. Il tipo $\mathrm{List}\,B$ fa la parte di $\mathrm{List}(S)$, il termine $\mathrm{map}\,[B]\,[C]\,f$ quella di $\mathrm{List}(f)$, e le istanze $r\,[B]$ di un termine $r$ di tipo $\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ quella delle componenti. La proposizione dice che il quadrato commuta su ogni lista standard, a meno della ricostruzione del risultato, e la @fig:sysf-free-theorem lo disegna per $\mathrm{rev}$. La differenza rispetto agli insiemi sta nell'origine del quadrato. Per gli insiemi lo verifichiamo a mano per ogni famiglia, e molte famiglie di funzioni $\mathrm{List}(S) \to \mathrm{List}(S)$ non sono naturali: per esempio quella che ordina le liste di numeri e lascia invariate le altre. Nel Sistema F la parametricità dà il quadrato per ogni termine del tipo.

Il quadrato non si può leggere in $\mathsf{Set}$ per l'intero Sistema F, poiché per il @thm:sysf-reynolds i tipi non vi hanno modello. I modelli del polimorfismo in cui ogni termine di un tipo $\forall X.F(X) \to G(X)$ dà una trasformazione naturale sono costruiti a partire da altre categorie, e vanno oltre questo volume.
