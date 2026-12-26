---
title: Note
source: content/A6-modules/02-exact-sequences/notes.md
source_hash: "e136072e"
translator: agent
reviewed_by: ""
---

## Storia

Le successioni esatte nascono dalla topologia. All'inizio degli anni Quaranta Hurewicz usò successioni di gruppi di omologia e di omotopia in cui ogni immagine è il nucleo successivo, e Kelley e Pitcher le chiamarono *esatte* nel 1947. Eilenberg e Steenrod fecero della successione esatta lunga di una coppia uno degli assiomi dell'omologia nel loro libro del 1952. Il lemma dei cinque e l'inseguimento nel diagramma divennero strumenti quotidiani della topologia algebrica. Cartan ed Eilenberg costruirono poi l'algebra omologica per moduli su un anello qualsiasi [@cartaneilenberg1956]. Il loro libro dà l'omomorfismo di connessione, la successione esatta lunga del @thm:exsq-long-exact e la teoria dei funtori derivati che A10 sviluppa.

Le estensioni sono più antiche. Baer studiò le estensioni di gruppi nel 1934 e definì la somma di due estensioni di gruppi abeliani che ora porta il suo nome [@baer1934]. *Homology* di Mac Lane [@maclane1963] dà il gruppo delle classi di estensioni di moduli e dimostra che è il primo gruppo Ext. Enuncia anche i lemmi di questo capitolo in una forma valida in qualsiasi categoria abeliana, tra cui il lemma $3 \times 3$ dell'@exr:exsq-three-by-three.

## Dove porta questo capitolo

Il Capitolo 3 usa il lemma di spezzamento per descrivere i moduli proiettivi, e i Capitoli 5 e 6 chiedono quali successioni esatte restino esatte dopo un prodotto tensoriale o dopo $\operatorname{Hom}$. Il Capitolo 9 usa le successioni esatte brevi per definire la lunghezza di un modulo, che è additiva lungo di esse, come l'ordine si moltiplica lungo di esse nel @lem:exsq-alternating-product. A10 trasforma le classi della @prop:exsq-zp-extensions nel gruppo $\operatorname{Ext}^1$, e G5 calcola l'omologia degli spazi con l'@alg:exsq-homology.

In Mathlib [@mathlib2026], `Function.Exact f g` afferma che l'immagine di `f` è il nucleo di `g`, e `LinearMap.exact_iff` la trasforma in `LinearMap.ker g = LinearMap.range f` per le applicazioni lineari. `LinearMap.exact_subtype_mkQ` è la successione esatta $0 \to N \to M \to M/N \to 0$. Il lemma del serpente è `CategoryTheory.ShortComplex.SnakeInput`, con l'applicazione di connessione `SnakeInput.δ`, enunciato in una qualsiasi categoria abeliana. Il lemma dei cinque è `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`, e la prima metà del lemma dei quattro è `CategoryTheory.Abelian.mono_of_epi_of_mono_of_mono`. Mathlib non ha un indice di un'applicazione nel senso della @def:exsq-index.

## Altri libri

[@maclane1963, Capitoli I-III] tratta successioni esatte, estensioni e la somma di Baer con dimostrazioni complete. [@cartaneilenberg1956, Capitoli III-V] dà l'omomorfismo di connessione e la successione esatta lunga per moduli su un anello qualsiasi.
