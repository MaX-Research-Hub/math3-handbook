---
title: Note
source: content/F6-category-theory/12-sheaves/notes.md
source_hash: "8925635c"
translator: agent
reviewed_by: ""
---

## Storia

Leray introdusse i fasci, sotto il nome di *faisceaux*, nelle sue note del 1946 sull'omologia di un'applicazione continua, insieme alle successioni spettrali [@leray1946]. I suoi fasci associavano moduli agli insiemi chiusi di uno spazio. Il seminario di Cartan spostò la definizione agli insiemi aperti, e lo spazio étalé della @sec:shv-etale divenne un modo comune di definire un fascio.

L'articolo di Serre sui fasci coerenti portò i fasci nella geometria algebrica, con la topologia di Zariski e i fasci di moduli sopra il fascio delle funzioni regolari [@serre1955]. Il libro di Godement fece della teoria dei fasci e della sua coomologia uno strumento standard [@godement1958]. La successione esatta della @prop:shv-exponential è un esempio classico delle successioni esatte lunghe di quella coomologia.

## Dove porta questo capitolo

G13 costruisce gli schemi a partire da fasci di anelli su spazi, e G7 studia le funzioni regolari sulle varietà, che formano un fascio. G4 lavora con le funzioni lisce sulle varietà differenziabili, che formano anch'esse un fascio, e G5 mette in relazione i fasci localmente costanti con i rivestimenti. La condizione di fascio dipende solo dai ricoprimenti. Sostituendo gli insiemi aperti con gli oggetti di una categoria dotata di una nozione di ricoprimento si ottengono i fasci su un sito e i topos di Grothendieck.

Il pacchetto `sheaf` implementa gli algoritmi del capitolo, e i suoi test verificano i conti della @sec:shv-sheaves sullo spazio di Sierpiński e sullo spazio span. Su tutte le $29$ topologie su $3$ punti, verificano che la fascificazione sia un fascio con le stesse spighe.

## Mathlib

In Mathlib [@mathlib2026] gli insiemi aperti di uno spazio sono `TopologicalSpace.Opens`, un prefascio è un `TopCat.Presheaf`, e un fascio è un `TopCat.Sheaf`, con la condizione `TopCat.Presheaf.IsSheaf`. La forma equalizzatore del @thm:shv-equalizer è `TopCat.Presheaf.isSheaf_iff_isSheafEqualizerProducts`. La forma di incollamento è `TopCat.Presheaf.IsSheafUniqueGluing`, con `TopCat.Sheaf.existsUnique_gluing` e `TopCat.Sheaf.eq_of_locally_eq`.

Le spighe e i germi sono `TopCat.Presheaf.stalk` e `TopCat.Presheaf.germ`, e la @prop:shv-germs-equal è `TopCat.Presheaf.section_ext`. Il @thm:shv-stalks-iso è `TopCat.Presheaf.isIso_iff_stalkFunctor_map_iso` e `TopCat.Presheaf.app_injective_iff_stalkFunctor_map_injective`. Lo spazio étalé è `TopCat.Presheaf.EtaleSpace`. La fascificazione è `TopCat.Presheaf.sheafify`, costruita a partire dai germi, con `TopCat.Presheaf.toSheafify`, `TopCat.Presheaf.sheafifyStalkIso` e, per i siti, `CategoryTheory.sheafificationAdjunction`.

I fasci delle applicazioni continue della @prop:shv-continuous sono `TopCat.sheafToTypes` e `TopCat.continuousLocal`. Il fascio grattacielo è `skyscraperSheaf`. L'immagine diretta e la controimmagine sono `TopCat.Presheaf.pushforward` e `TopCat.Presheaf.pullback`, con l'aggiunzione `TopCat.Presheaf.pullbackPushforwardAdjunction`. L'estensione di Kan destra della @prop:shv-finite è `Topology.IsUpperSet.isSheaf_of_isRightKanExtension`, per la topologia di Alexandrov di un preordine.

## Altri libri

[@tennison1975] è una breve introduzione a prefasci, fasci, spighe, spazi étalé e fascificazione. [@maclanemoerdijk1992, Capitolo II] tratta i fasci di insiemi su uno spazio, con l'immagine diretta e la controimmagine, come primo passo verso i topos.
