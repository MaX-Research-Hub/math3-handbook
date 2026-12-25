---
title: La struttura di math3-lean
source: content/F4-formal-mathematics/11-math3-lean/01-m3l-layout.md
source_hash: "e826cb2a"
translator: agent
reviewed_by: ""
---

Il repository `tamnd/math3-lean` è un unico pacchetto Lake col nome `Math3` [@math3lean2026]. Questo capitolo usa il commit fissato da questa edizione del libro: tag v0.2.8, con Lean e Mathlib v4.36.0.

## Librerie

Un pacchetto Lake suddivide i propri file in librerie. Il file `lakefile.toml` le elenca. Ecco il suo inizio, con la libreria di A1 e la libreria degli esercizi.

```toml
name = "Math3"
version = "0.2.0"
defaultTargets = ["Math3Core", "F1", "A1", "A2", "N1", "N2", "D1", "P1", "S1", "S11", "S23"]

[leanOptions]
autoImplicit = false
relaxedAutoImplicit = false

[[require]]
name = "mathlib"
git = "https://github.com/leanprover-community/mathlib4"
rev = "v4.36.0"

[[lean_lib]]
name = "A1"
roots = ["Math3.A1"]
globs = ["Math3.A1.*"]

[[lean_lib]]
name = "Exercises"
roots = ["Math3.Exercises"]
globs = ["Math3.Exercises.*"]
```

La struttura segue alcune regole.

- Ogni volume con Lean è una libreria, col codice del volume come nome. I suoi file sono in `Math3/<codice>/`, un file per ogni capitolo, come `Math3/A1/Ch06LinearMaps.lean`. Le sue dichiarazioni sono nel namespace `Math3.<codice>`, come `Math3.A1.Orthogonal`.
- La libreria `Math3Core` contiene ciò che serve a due o più volumi, e nulla della matematica di un singolo volume. Al commit fissato contiene l'attributo `book` della Sezione 11.2. Core importa solo Lean e Mathlib.
- La libreria `Exercises` contiene gli esercizi del libro in Lean, ciascuno con uno scheletro che contiene `sorry`. La libreria `Solutions` contiene una dimostrazione per ciascuno di essi. Nessuna altra libreria importa queste due.
- La libreria `Math3Test` contiene i test, e tre programmi (`bookexport`, `checkaxioms` e `checkimports`) eseguono le verifiche della Sezione 11.3.

L'opzione `autoImplicit = false` fa sì che Lean rifiuti una variabile che il file non dichiara.

## Il grafo dei volumi

Un volume può importare solo i volumi di cui ha bisogno. Il file `volumes.json` indica quali sono. Ogni volume elenca i propri prerequisiti nel campo `requires`, come nella tabella di marcia della serie.

```json
{ "code": "A2", "title": "Advanced Linear Algebra", "level": "undergraduate", "year": 1, "requires": ["A1", "N1"] },
{ "code": "P1", "title": "Probability", "level": "undergraduate", "year": 1, "requires": ["N1", "D1"] },
```

Un file di P1 può importare moduli di N1 e D1, e di F1, che N1 e D1 richiedono. Non può importare moduli di A1. La @fig:m3l-libraries disegna il grafo al commit fissato. È il grafo degli import della Sezione 5.3, con i volumi al posto dei file.

::: figure fig:m3l-libraries {fig=f4-m3l-libraries width=1.0}
Le librerie di math3-lean al commit fissato. Una freccia va da un volume a ciascun volume che esso richiede in `volumes.json`. Ogni volume importa Core, e Core importa solo Lean e Mathlib. Exercises importa i volumi, e Solutions importa Exercises. Il riquadro tratteggiato è questo volume: la sua voce in `volumes.json` richiederà F1 e A1, ma al commit fissato non ha ancora una libreria.
:::

::: check chk:m3l-layout
1. In quale file e in quale namespace ti aspetti la forma Lean di un teorema del Capitolo 3 di N1?
2. Un file di N2 può importare un modulo di F1? Usa la @fig:m3l-libraries.
3. Perché nessuna libreria principale importa `Exercises`?
:::
