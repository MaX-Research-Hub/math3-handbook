---
title: Note
source: content/G13-schemes/01-locally-ringed-spaces/notes.md
source_hash: "971b686d"
translator: agent
reviewed_by: ""
---

## Storia

Leray introdusse i fasci nel 1946, in brevi note sull'omologia di un'applicazione continua [@leray1946]. I suoi fasci davano un modulo a ogni chiuso di uno spazio. In una conferenza del 1951, Cartan definì un fascio con le sue spighe: uno spazio con una proiezione sulla base che è localmente un omeomorfismo. Cartan attribuisce questa forma della definizione a Lazard [@cartan1951].

Serre portò i fasci nella geometria algebrica nel 1955 [@serre1955]. Una varietà algebrica nel suo articolo è uno spazio con un fascio di funzioni a valori in un campo algebricamente chiuso, ottenuto incollando pezzi affini. Grothendieck mantenne lo spazio e il fascio, e abbandonò la condizione che le sezioni siano funzioni a valori in un campo [@grothendieck1960]. Il capitolo preliminare del suo libro contiene i fasci su una base, l'incollamento dei fasci e gli spazi anellati.

Gelfand e Kolmogorov dimostrarono nel 1939 che uno spazio di Hausdorff compatto è determinato dal suo anello di funzioni continue [@gelfandkolmogorov1939]. Lo dimostri tu nell'@exr:lrs-gelfand, dove i punti riappaiono come ideali massimali.

## Dove porta

Il Capitolo 2 definisce un fascio di anelli sullo spettro di un anello con il @thm:lrs-basis, e lì $X_f$ è l'aperto principale $D(f)$. Il Capitolo 3 definisce gli schemi e li incolla con il @thm:lrs-glue-spaces. I fibrati in rette del Capitolo 9 sono incollati con unità, così come il fascio dell'@ex:lrs-twisted è incollato con segni. Il Capitolo 12 descrive uno schema con i morfismi verso di esso, e parte dalla @prop:lrs-glue-morphisms.

Un'immagine diretta può perdere l'esattezza a destra (@ex:lrs-not-exact). A10 misura la perdita con i gruppi di coomologia di un fascio, e lì i fasci fiacchi dell'@exr:lrs-flasque non hanno coomologia superiore.

In Mathlib [@mathlib2026] un fascio su uno spazio è `TopCat.Sheaf`, e le sue spighe sono `TopCat.Presheaf.stalk`. Gli spazi di questo capitolo sono `AlgebraicGeometry.RingedSpace` e `AlgebraicGeometry.LocallyRingedSpace`, e l'aperto $X_f$ è `AlgebraicGeometry.RingedSpace.basicOpen`. La condizione su un omomorfismo di anelli è `IsLocalHom`.

## Altri libri

Hartshorne tratta i fasci nel Capitolo II, Sezione 1, e gli spazi localmente anellati all'inizio della sua Sezione 2 [@hartshorne1977]. Vakil tratta i fasci nel suo Capitolo 2, con molti piccoli esercizi [@vakil2025]. Görtz e Wedhorn trattano i fasci e gli spazi localmente anellati nel loro Capitolo 2, insieme allo spettro di un anello [@gortzwedhorn2010]. Il capitolo «Sheaves on Spaces» dello Stacks Project contiene dimostrazioni complete, anche per una base non chiusa per intersezioni finite (§tag 009H) [@stacksproject2026].
