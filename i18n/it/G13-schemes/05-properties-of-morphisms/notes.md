---
title: Note
source: content/G13-schemes/05-properties-of-morphisms/notes.md
source_hash: "95d8f46e"
translator: agent
reviewed_by: ""
---

## Storia

Chevalley dimostrò il teorema sulle immagini nel seminario di geometria algebrica del 1955 e 1956 [@chevalley1955, Exposé 7]. Lo stesso exposé contiene la normalizzazione di uno schema nel suo senso, e l'osservazione che un insieme costruibile è chiuso quando è stabile per specializzazione. L'articolo di Zariski sulle corrispondenze birazionali [@zariski1943] è l'origine del nome del @thm:mph-zariski. Grothendieck diede le forme generali con morfismi di presentazione finita: il teorema sulle immagini [@grothendieck1964, Teorema 1.8.4], la propagazione e il teorema principale [@grothendieck1966, Sezione 8]. Ax trovò la dimostrazione dell'@exr:mph-ax mediante insiemi finiti [@ax1969].

## Dove porta

Il Capitolo 6 aggiunge le condizioni separato e proprio, e dice quando l'immagine di un chiuso è chiusa dopo ogni cambio di base. Il Capitolo 8 descrive i morfismi affini con fasci di algebre. Il Capitolo 11 torna alla propagazione e ai punti dove una proprietà delle fibre vale, e tratta la dimensione delle fibre di un morfismo piatto. L'algebra alla base di questo capitolo è in A7: estensioni intere nel Capitolo 5, normalizzazione su un campo nel Capitolo 6, e la dimensione delle fibre nel Capitolo 7. Le versioni di questi risultati per le varietà sono nei Capitoli 4 e 12 di G7.

In Mathlib [@mathlib2026] le proprietà sono `AlgebraicGeometry.IsAffineHom`, `QuasiCompact`, `LocallyOfFiniteType`, `LocallyOfFinitePresentation`, `IsFinite`, `IsIntegralHom` e `LocallyQuasiFinite`, tutte nello stesso spazio dei nomi. Il teorema di Chevalley è `AlgebraicGeometry.Scheme.Hom.isConstructible_image`, per morfismi di presentazione finita. Il file `Normalization.lean` contiene la normalizzazione relativa, `Scheme.Hom.normalization`. Per $\operatorname{Spec} L \to X$ è lo schema $X'$ del @thm:mph-normalization. Il teorema principale in `ZariskisMainTheorem.lean` la usa: un morfismo separato e quasifinito $X \to Y$ è un'immersione aperta nella normalizzazione di $Y$ in $X$, seguita da un morfismo intero. Non abbiamo trovato una classe per gli schemi normali.

## Altri libri

Hartshorne contiene la maggior parte delle proprietà di questo capitolo nel Capitolo II, Sezione 3, e molte di esse come esercizi [@hartshorne1977]. Görtz e Wedhorn trattano le condizioni di finitezza e il teorema di Chevalley nel Capitolo 10, e i morfismi affini, finiti e quasifiniti nel Capitolo 12 [@gortzwedhorn2010]. Vakil ha un capitolo sulle classi di morfismi con molte figure, e dimostra il teorema di Chevalley presto [@vakil2025]. Lo Stacks project raccoglie gli enunciati senza le condizioni che non ti servono [@stacksproject2026].
