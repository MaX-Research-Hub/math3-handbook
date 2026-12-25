---
title: Riepilogo
source: content/F1-proofs/03-proofs/summary.md
source_hash: "ee3b5f1d"
translator: agent
reviewed_by: ""
---

- Una dimostrazione è una catena finita di enunciati. Ciascun enunciato è un assioma, una definizione, un teorema precedente, un'ipotesi, oppure segue da enunciati precedenti per una regola logica (@def:proof). Gli esempi non sono una dimostrazione.
- Un intero $n$ è pari se $n = 2k$ e dispari se $n = 2k + 1$ per un intero $k$ (@def:even, @def:odd). Ogni intero è pari o dispari, e nessun intero è entrambi (@prop:even-or-odd).
- Una dimostrazione diretta di «se $P$, allora $Q$» suppone $P$, sviluppa le definizioni e giunge a $Q$. La somma di due interi dispari è pari (@prop:sum-of-odds-even) e il loro prodotto è dispari (@prop:pf-odd-product).
- Una dimostrazione per contronominale prova «se non $Q$, allora non $P$». Mostra che $n^2$ è pari esattamente quando $n$ è pari (@prop:square-even-iff).
- Una dimostrazione per assurdo suppone la negazione e giunge a un enunciato falso. Mostra che nessun numero razionale ha quadrato 2, quindi $\sqrt2$ è irrazionale (@thm:no-rational-square-two).
- Una dimostrazione per casi prova la tesi in ciascun caso, e i casi devono coprire tutte le possibilità. Una dimostrazione per esaustione controlla un numero finito di casi uno alla volta.
- Un controesempio smentisce un enunciato «per ogni». Deve soddisfare l'ipotesi e non la tesi. La formula $n^2 + n + 41$ dà primi per $n$ da 0 a 39 e fallisce per $n = 40$.
- In Lean, `intro` prende un oggetto arbitrario o un'ipotesi, `rcases` estrae un testimone o suddivide i casi, `exact` chiude un obiettivo, `apply` usa un teorema e `by_contra` avvia una dimostrazione per assurdo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Q}$ | i numeri razionali | @sec:proof-by-contradiction |
