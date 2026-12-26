---
title: Note
source: content/A6-modules/07-injective-flat/notes.md
source_hash: "c5901d15"
translator: agent
reviewed_by: ""
---

## Storia

Prüfer studiò i gruppi abeliani $p$-primi nel 1923 e chiese quando un gruppo numerabile sia somma diretta di gruppi ciclici [@prufer1923]. I gruppi $\mathbb{Z}(p^\infty)$ della @def:injf-prufer-group compaiono in questo lavoro e portano il suo nome. Baer dimostrò nel 1940 che i gruppi abeliani che sono addendi diretti di ogni gruppo che li contiene sono i gruppi divisibili [@baer1940]. Nello stesso articolo dimostrò il criterio del @thm:injf-baer per moduli su un anello qualsiasi e mostrò che ogni modulo è contenuto in un modulo iniettivo. La sua dimostrazione usava l'induzione transfinita, mentre la dimostrazione più breve del @thm:injf-enough-injectives con i caratteri arrivò dopo. Eckmann e Schopf mostrarono nel 1953 che ogni modulo è contenuto in un modulo iniettivo minimo, il suo involucro iniettivo (@exr:injf-eckmannschopf1953) [@eckmannschopf1953].

Serre definì i moduli piatti nel 1956 [@serre1956]. Li usò per confrontare gli anelli locali di una varietà algebrica su $\mathbb{C}$ con gli anelli delle serie di potenze convergenti nei suoi punti. Gli anelli di frazioni di un anello sono piatti su di esso, per la @prop:injf-localization-exact, e lo sono anche questi anelli di serie di potenze. Nello stesso anno, Cartan ed Eilenberg costruirono l'algebra omologica sui moduli proiettivi e iniettivi [@cartaneilenberg1956]. Lambek dimostrò il criterio del modulo dei caratteri della @prop:injf-lambek su un anello qualsiasi nel 1964 [@lambek1964]. La dimostrazione di Baer che $\mathbb{Z}^{\mathbb{N}}$ non è libero [@baer1937] dà un gruppo piatto che non è proiettivo, senza denominatori.

## Dove porta questo capitolo

A7 costruisce l'algebra commutativa sulla localizzazione della @sec:injf-localization: gli anelli locali $R_{\mathfrak{p}}$, il supporto di un modulo e le proprietà locali della @sec:injf-local. Il Capitolo 9 nomina gli anelli con un unico ideale massimale, come $\mathbb{Z}_{(p)}$, e li studia. A10 usa il @thm:injf-enough-injectives per costruire risoluzioni iniettive e con esse i gruppi $\operatorname{Ext}$. I gruppi $\operatorname{Tor}$ misurano quanto $- \otimes N$ è lontano dall'essere esatto, e si annullano quando $N$ è piatto.

In Mathlib [@mathlib2026], `Module.Injective` è la @def:injf-injective. `Module.Baer` è la condizione del @thm:injf-baer, e `Module.Baer.injective` e `Module.Baer.of_injective` danno il teorema. `Module.Baer.of_divisible` è il caso $R = \mathbb{Z}$ del punto 2 del @thm:injf-pid-divisible, e `AddCommGrpCat.injective_of_divisible` è il caso dei gruppi abeliani. `DivisibleBy` è la @def:injf-divisible. `Module.Flat` è la @def:injf-flat. `Module.Flat.iff_rTensor_injective` verifica la piattezza sugli ideali finitamente generati, e `Module.Flat.of_projective` e `Module.Flat.of_free` sono la @prop:injf-projective-flat. `Module.Flat.iff_characterModule_injective` è la @prop:injf-lambek. `Module.Flat.flat_iff_torsion_eq_bot_of_isBezout` dà il @thm:injf-flat-torsion-free, poiché un dominio a ideali principali è un dominio di Bézout. `LocalizedModule` e `IsLocalizedModule` sono la @def:injf-localized-module. `LocalizedModule.equivTensorProduct` è il @thm:injf-localization-tensor, e `IsLocalization.flat` è il punto 2 della @prop:injf-localization-exact. `injective_of_localized_maximal`, `surjective_of_localized_maximal` e `Module.subsingleton_of_localization_maximal` danno il @thm:injf-local-global, e `Module.flat_of_localized_maximal` afferma che la piattezza è locale.

## Altri libri

[@lam1999, Sezioni 3 e 4] tratta i moduli iniettivi e piatti su un anello qualsiasi, con gli involucri iniettivi e il modulo dei caratteri. [@rotman1995, Capitolo 10] dimostra la struttura dei gruppi divisibili e molto altro sui gruppi abeliani non finitamente generati. [@dummitfoote2004, Sezione 10.5] dà il criterio di Baer, i gruppi divisibili e i moduli piatti con molti esempi su $\mathbb{Z}$. [@lang2002, Capitolo II] tratta la localizzazione di anelli e moduli.
