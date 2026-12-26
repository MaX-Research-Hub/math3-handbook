---
title: Note
source: content/N7-functional-analysis/11-banach-algebras/notes.md
source_hash: "4bc638ff"
translator: agent
reviewed_by: ""
---

## Storia

Wiener dimostrò il lemma della Sezione 11.1 nella sua memoria sui teoremi tauberiani, con inversi locali e una partizione dell'unità [@wiener1932]. La stessa memoria dimostrò il suo teorema tauberiano per $L^1(\mathbb{R})$ e ne dedusse il teorema dei numeri primi. Stone aveva dimostrato il teorema sulle algebre dense di funzioni continue nel 1937 [@stone1937]. Il Capitolo 7 ha usato la dimostrazione di de Branges con i punti estremi [@debranges1959].

L'articolo di Gelfand del 1941 fondò la teoria degli anelli normati [@gelfand1941]. Dimostrò che ogni spettro è non vuoto, la formula per il raggio spettrale e la rappresentazione di un anello commutativo con funzioni sui suoi ideali massimali. Nello stesso anno Gelfand usò questa teoria per la dimostrazione breve del lemma di Wiener. L'@exr:gelf-gelfand1941 segue il suo studio del radicale. Gelfand e Naimark dimostrarono nel 1943 che una C\*-algebra commutativa è un $C(K)$ e immersero le C\*-algebre in $B(H)$ con ulteriori condizioni [@gelfandnaimark1943]. L'@exr:gelf-gelfandnaimark1943 segue la loro immersione. Rickart dimostrò più tardi la formula di Gelfand senza la teoria delle funzioni complesse [@rickart1958].

## Dove porta

N12 dimostra il teorema spettrale per operatori autoaggiunti limitati e poi non limitati. Per un operatore limitato estende il calcolo funzionale della Sezione 11.6 alle funzioni di Borel limitate. N8 studia la trasformata di Fourier su $L^1(\mathbb{R})$ e costruisce la dualità di Pontryagin per gruppi abeliani localmente compatti, che la Sezione 11.7 inizia.

## Altri libri

Mathlib dimostra che gli elementi invertibili di un'algebra di Banach formano un insieme aperto, `Units.isOpen`, con la serie `NormedRing.inverse_one_sub` [@mathlib2026]. Lo spettro è `spectrum`, con `spectrum.nonempty`, `spectrum.isCompact` e la formula di Gelfand `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`. Il teorema di Gelfand-Mazur è `NormedRing.algEquivComplexOfComplete`. Lo spazio dei caratteri è `WeakDual.characterSpace`, con un'istanza `CompactSpace`, e la trasformata è `WeakDual.gelfandTransform`. Le C\*-algebre sono `CStarRing`, con `CStarRing.norm_star_mul_self`. Per una C\*-algebra commutativa, `gelfandTransform_isometry` e `gelfandTransform_bijective` danno il @thm:gelf-naimark, e `gelfandStarTransform` è l'isomorfismo. `IsSelfAdjoint.mem_spectrum_eq_re` e `IsStarNormal.spectralRadius_eq_nnNorm` sono la @prop:gelf-self-adjoint-real. Il calcolo funzionale continuo è `cfc`, con il teorema dell'applicazione spettrale `cfc_map_spectrum`. Mathlib non ha una forma del lemma di Wiener (@thm:gelf-wiener).
