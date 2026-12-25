---
title: Riepilogo
source: content/F3-set-theory/09-filters-clubs/summary.md
source_hash: "ea4e253c"
translator: agent
reviewed_by: ""
---

- Un filtro su $S$ è una famiglia di sottoinsiemi che contiene $S$, esclude $\emptyset$ ed è chiusa per sovrainsiemi e intersezioni finite (@def:club-filter). I filtri principali $\langle A \rangle$ (@def:club-principal) sono tutti i filtri su un insieme finito, quindi $n$ punti ammettono $2^n - 1$ filtri. Gli insiemi cofiniti formano il filtro di Fréchet (@def:club-frechet). Gli ideali sono i duali dei filtri (@def:club-ideal).
- Un ultrafiltro contiene, di ogni insieme, l'insieme stesso o il suo complementare (@def:club-ultrafilter). È lo stesso che dire filtro massimale, o filtro che contiene almeno una parte di ogni unione che gli appartiene (@prop:club-ultrafilter-char). Un ultrafiltro è principale se e solo se contiene un insieme finito (@prop:club-finite-principal).
- Con l'assioma della scelta, ogni filtro si estende a un ultrafiltro, per il lemma di Zorn (@thm:club-ultrafilter-exists). Esistono quindi ultrafiltri non principali su $\omega$, e la dimostrazione non dice quali insiemi contengano.
- Lungo un ultrafiltro su $\omega$, ogni successione limitata ha esattamente un limite (@ex:club-ultralimit). Un ultrafiltro non principale dà una dimostrazione breve del teorema di Ramsey per le coppie (@thm:club-ramsey), e con gli ultrafiltri si costruiscono gli ultraprodotti (Sezione 9.3).
- In un $\kappa$ regolare più che numerabile, un club è un insieme chiuso e non limitato (@def:club-club). L'intersezione di meno di $\kappa$ club è un club, e gli insiemi che contengono un club formano il filtro dei club (@thm:club-club-filter). L'immagine e i punti fissi di una funzione normale sono club (@prop:club-fixed-points).
- L'intersezione diagonale di $\kappa$ club è un club (@def:club-diagonal-intersection, @prop:club-diagonal). Un insieme stazionario interseca ogni club (@def:club-stationary). Gli ordinali di cofinalità $\omega$ formano un insieme stazionario in $\omega_2$ che non è un club (@prop:club-cof-omega-stationary).
- Lemma di Fodor: una funzione regressiva su un insieme stazionario è costante su un sottoinsieme stazionario (@def:club-regressive, @thm:club-fodor).
- Teorema di Ulam: nessun ultrafiltro non principale su $\omega_1$ è chiuso per intersezioni numerabili, quindi nessuna misura con valori $0$ e $1$ su tutti i sottoinsiemi di $\omega_1$ vale $0$ sui punti (@thm:club-ulam). La dimostrazione usa la matrice di Ulam.
- Mathlib contiene `Filter`, `Ultrafilter`, `Filter.cofinite`, `Filter.hyperfilter`, `IsClub` e `IsStationary`, e il lemma di Fodor è `exists_isStationary_preimage_singleton`.
