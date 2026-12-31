---
title: Riepilogo
source: content/G4-manifolds/04-partitions-whitney/summary.md
source_hash: "ff8b58a6"
translator: agent
reviewed_by: ""
---

- La funzione $g(t) = e^{-1/t}$ per $t > 0$ e $0$ per $t \le 0$ è liscia con tutte le derivate nulle in $0$ (@lem:pou-flat). Da essa vengono il gradino liscio $h$ (@lem:pou-step) e le funzioni a gobba $b_{r,R}$ su $\mathbb{R}^n$ (@eq:pou-bump-rn). Su una varietà, ogni insieme chiuso $A$ contenuto in un insieme aperto $U$ ammette una funzione a gobba, che vale $1$ su $A$ e ha supporto contenuto in $U$ (@def:pou-bump, @prop:pou-cutoff).
- Una partizione dell'unità liscia subordinata a un ricoprimento aperto è una famiglia localmente finita di funzioni lisce $\psi_\alpha \ge 0$ con somma $1$ e $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$ (@def:pou-partition). Ogni ricoprimento aperto di una varietà liscia ne ammette una, grazie a un'esaustione compatta e a funzioni a gobba su corone (@thm:pou-partition-exists).
- Le partizioni dell'unità incollano oggetti locali in oggetti globali. Permettono di prolungare funzioni lisce da insiemi chiusi (@prop:pou-extension), forniscono funzioni di esaustione lisce (@prop:pou-exhaustion) e rendono ogni insieme chiuso l'insieme degli zeri di una funzione liscia (@prop:pou-zero-set).
- Un insieme di misura nulla in una varietà è quello che ha misura nulla in ogni carta (@def:pou-measure-zero), e le applicazioni lisce tra varietà della stessa dimensione conservano questa proprietà (@prop:pou-measure-zero-invariant). Il teorema di Sard afferma che i valori critici di un'applicazione liscia hanno misura nulla (@thm:pou-sard). Quindi quasi ogni valore è regolare.
- Ogni $n$-varietà liscia compatta ha un embedding in qualche $\mathbb{R}^N$ (@prop:pou-compact-embedding). Le proiezioni su iperpiani lungo quasi ogni direzione restano embedding fino a $N = 2n + 1$, e restano immersioni fino a $N = 2n$: è il teorema di embedding di Whitney (@thm:pou-whitney). Il piano proiettivo ha un embedding in $\mathbb{R}^4$ (@prop:pou-rp2-r4), e la superficie di Boy è una sua immersione in $\mathbb{R}^3$.
- Un'applicazione è trasversale a una sottovarietà $Z$ quando l'immagine del suo differenziale e gli spazi tangenti a $Z$ generano lo spazio tangente in ogni punto di $Z$ che essa incontra (@def:pou-transverse). Allora la controimmagine di $Z$ è una sottovarietà della stessa codimensione (@prop:pou-transversality). In una famiglia di applicazioni trasversale a $Z$ nel suo complesso, quasi ogni membro è trasversale a $Z$ (@prop:pou-parametric).
- Se $M$ è compatta e $N$ è connessa, tutte e due della stessa dimensione, la parità del numero di controimmagini di un valore regolare è la stessa per tutti i valori regolari. Non cambia per omotopia liscia (@thm:pou-mod2-degree). È il grado modulo $2$ (@def:pou-mod2-degree).
- Non esiste una ritrazione liscia di $\bar{B}^n$ su $S^{n-1}$ (@prop:pou-no-retraction). Quindi ogni applicazione continua $\bar{B}^n \to \bar{B}^n$ ha un punto fisso: è il teorema di Brouwer (@thm:pou-brouwer).
- Ogni varietà liscia ammette una triangolazione liscia, unica a meno di suddivisione (@thm:pou-triangulation). Questo fornisce le triangolazioni delle superfici che G3 ha usato per il teorema di Gauss e Bonnet.
- Al computer, una partizione dell'unità sulla circonferenza unitaria viene costruita con tre gobbe (@alg:pou-partition). Il grado di un'applicazione della circonferenza unitaria si trova contando i cambi di segno di una differenza di angoli (@alg:pou-degree).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{supp} f$ | il supporto di una funzione $f$, la chiusura dell'insieme dove $f$ non è $0$ | @sec:pou-bumps |
| $f \pitchfork Z$ | l'applicazione liscia $f$ è trasversale alla sottovarietà $Z$ | @sec:pou-transversality |
| $\deg_2 f$ | il grado modulo $2$ di un'applicazione liscia $f$ da una varietà compatta a una varietà connessa della stessa dimensione | @sec:pou-degree-mod-2 |
