---
title: Note
source: content/G7-algebraic-varieties/12-spaces-with-functions/notes.md
source_hash: "f52dae63"
translator: agent
reviewed_by: ""
---

## Storia

Il libro di André Weil del 1946 definisce una «varietà astratta» con rappresentanti in spazi affini con corrispondenze birazionali tra loro [@weil1946]. Aveva bisogno di queste varietà per costruire la varietà jacobiana di una curva in ogni caratteristica. Nel 1955 Jean-Pierre Serre descrisse una varietà con i suoi anelli di funzioni sugli insiemi aperti [@serre1955]. La @sec:vspc-spaces segue questa idea.

Il lemma di Chow viene da un articolo di Wei-Liang Chow del 1957 [@chow1957]. Masayoshi Nagata dimostrò nel 1962 che ogni varietà è una parte aperta di una completa [@nagata1962b]. In un articolo dello stesso anno Heisuke Hironaka usò una varietà liscia completa di dimensione $3$ che non è proiettiva [@hironaka1962]. La dimostrazione che l'anello degli invarianti di un gruppo finito è finitamente generato in ogni caratteristica, per elementi interi e moduli finiti, è di Emmy Noether del 1926 [@noether1926].

## Dove porta

A11 Gruppi algebrici fa il quoziente di un gruppo lineare per un sottogruppo chiuso. G13 Teoria degli schemi sostituisce le funzioni con elementi di anelli.

In Mathlib [@mathlib2026] gli oggetti di questo capitolo sono schemi speciali. Il tipo degli schemi è `AlgebraicGeometry.Scheme`, con dati di incollamento `AlgebraicGeometry.Scheme.GlueData` e la proprietà `AlgebraicGeometry.Scheme.IsSeparated`. Il file `Mathlib/AlgebraicGeometry/Normalization.lean` tratta la normalizzazione di uno schema rispetto a un morfismo. Gli invarianti di un gruppo sono `FixedPoints.subalgebra`, e `Algebra.IsInvariant.isIntegral` afferma che un anello è intero sugli invarianti di un gruppo finito. Non abbiamo trovato una definizione di uno spazio con funzioni a valori in $k$ nel senso della @def:vspc-space.

## Altri libri

Il Capitolo I di Mumford definisce prevarietà, prodotti, varietà e varietà complete nelle Sezioni 5, 6 e 9 [@mumford1999]. Shafarevich tratta le varietà normali nel Capitolo II, Sezione 5, e i quozienti per gruppi finiti in esempi dei Capitoli I e II [@shafarevich2013]. Hartshorne confronta divisori e fibrati in rette nella Sezione II.6 [@hartshorne1977]. Il libro di Serre sui gruppi algebrici e i campi di classi tratta i quozienti di varietà per gruppi finiti nel Capitolo III [@serre1959].
