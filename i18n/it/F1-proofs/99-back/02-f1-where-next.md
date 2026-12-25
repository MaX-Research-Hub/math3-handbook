---
title: Dove andare avanti
source: content/F1-proofs/99-back/02-f1-where-next.md
source_hash: "c1b115cb"
translator: agent
reviewed_by: ""
---

Ora sai leggere una dimostrazione e controllarne ogni passo, e sai scrivere una dimostrazione diretta, una dimostrazione per contronominale, per assurdo, per casi e per induzione. Sai lavorare con insiemi, funzioni, relazioni di equivalenza e ordini, e conosci la divisibilità, i numeri primi e le congruenze degli interi. Sai confrontare le grandezze di insiemi infiniti e sai trasformare una dimostrazione breve in Lean. Sette libri partono da questo, e tutti e sette sono scritti. Alcuni dei libri successivi non sono ancora scritti, e le sezioni qui sotto dicono quali.

## N1, *Analisi*

La Sezione 11.5 ha trovato che l'insieme dei razionali il cui quadrato è minore di 2 non ha estremo superiore in $\mathbb{Q}$. N1 parte da lì. Il suo Capitolo 1 prende i numeri reali come un campo ordinato in cui ogni insieme non vuoto limitato superiormente ha un estremo superiore, come nella Sezione 6.7. Poi N1 definisce i limiti con i quantificatori del Capitolo 2, nella forma «per ogni $\varepsilon > 0$ esiste $N$». Il suo traguardo è il teorema fondamentale dell'analisi, nel Capitolo 11. Da questo libro usa soprattutto i Capitoli 2, 3, 5, 6, 7, 10 e 11. A2, *Algebra lineare avanzata*, N2, *Analisi in più variabili*, N3, *Analisi reale*, e P1, *Probabilità*, partono da N1, e tutti e quattro sono scritti. A2 e N2 hanno bisogno anche di A1, *Algebra lineare*, e P1 ha bisogno di D1.

## D1, *Matematica discreta*

D1 conta. Parte dalle funzioni del Capitolo 5, dall'induzione e dal teorema del binomio del Capitolo 7, e dal principio dei cassetti della Sezione 10.2. Conta con inclusione ed esclusione, il che dà una formula per la funzione di Eulero della Sezione 9.5, e risolve ricorrenze con le funzioni generatrici. Il suo Capitolo 8 conta le partizioni di un insieme, che sono le relazioni di equivalenza del Capitolo 6. La seconda metà del libro riguarda grafi, alberi, abbinamenti e colorazioni. L'ultimo capitolo misura la velocità degli algoritmi, con il teorema master e i cammini minimi di Dijkstra. Da questo libro D1 usa i Capitoli da 3 a 10. D2, *Combinatoria*, D3, *Teoria dei grafi*, D11, *Combinatoria per le Olimpiadi* e P1, *Probabilità*, partono da D1, e tutti e quattro sono scritti. D2 e D3 hanno bisogno anche di A1, *Algebra lineare*, e P1 ha bisogno di N1.

## T1, *Teoria elementare dei numeri*

Il Capitolo 9 si è concluso con le congruenze, i teoremi di Fermat ed Eulero, il teorema cinese del resto e RSA. T1 chiede quali numeri sono quadrati modulo un primo, quali primi sono somma di due quadrati e quali equazioni hanno soluzioni in interi. Il suo traguardo è la legge di reciprocità quadratica, con due dimostrazioni, nel suo Capitolo 4. Il suo Capitolo 11 verifica la primalità di numeri grandi e li scompone, che è il problema su cui si fonda la sicurezza di RSA. T1 usa soprattutto i Capitoli 8 e 9, insieme ai Capitoli 3, 6 e 7 e al principio dei cassetti della Sezione 10.2. Dai libri scolastici usa anche S15 e il Capitolo 10 di S23. T4, *Curve ellittiche*, parte da T1 ed è scritto. T2, *Teoria algebrica dei numeri*, e T3, *Teoria analitica dei numeri*, partiranno da esso, ma non sono ancora scritti.

## F2, *Logica*

I Capitoli 1 e 2 hanno usato tavole di verità e quantificatori come strumenti. F2 li fa diventare oggetti di studio. Definisce formule, dimostrazioni e strutture, e chiede quando una formula vera in ogni struttura ha una dimostrazione. Il suo traguardo è il teorema di completezza di Gödel, nel suo Capitolo 7, insieme ai teoremi di compattezza e di Löwenheim-Skolem nel suo Capitolo 8. Il suo Capitolo 10 confronta l'assioma di induzione della Sezione 11.1 con la sua forma del primo ordine, e studia i modelli dell'aritmetica di Peano non isomorfi a $\mathbb{N}$. Il suo ultimo capitolo enuncia i teoremi di incompletezza. F2 usa soprattutto i Capitoli 1, 2, 7, 10 e 11. F5, *Calcolabilità*, e F7, *Teoria dei tipi*, partono da F2 e sono scritti, e F7 ha bisogno anche di F4, *Matematica formale*. F8, *Teoria dei modelli*, F9, *Forcing*, e F10, *Teoria dei topos*, partiranno da F2, ma non sono ancora scritti.

## F3, *Teoria degli insiemi*

La Sezione 4.7 ha mostrato che l'insieme di tutti gli insiemi che non contengono sé stessi porta a una contraddizione. F3 parte da questo paradosso e dà gli assiomi di Zermelo e Fraenkel, che lo evitano. Costruisce i numeri naturali e gli ordinali dentro questi assiomi. Il suo Capitolo 6 sui cardinali parte dal Capitolo 10, con il teorema di Schröder-Bernstein e il teorema di Cantor. Il suo Capitolo 7 dimostra che l'assioma della scelta della Sezione 10.8 è equivalente al lemma di Zorn e al teorema del buon ordinamento. Il suo traguardo è l'aritmetica dei cardinali infiniti: $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito $\kappa$, e il teorema di König, che mostra che $2^{\aleph_0} \ne \aleph_\omega$. F3 usa soprattutto i Capitoli da 4 a 7, 10 e 11, e le sue sezioni in Lean usano il Capitolo 12. G1, *Topologia*, parte da F3 e N3, *Analisi reale*, ed è scritto. F8, *Teoria dei modelli*, partirà da F3 e F2, ma non è ancora scritto.

## A3, *Gruppi*, e F4, *Matematica formale*

Entrambi i libri hanno bisogno anche di A1, *Algebra lineare*, oltre a questo libro.

A3 parte dalle otto simmetrie di un quadrato. Le classi laterali sinistre di un sottogruppo sono le classi di equivalenza del Capitolo 6, e gli insiemi quoziente della Sezione 6.5 diventano gruppi quoziente. Le congruenze del Capitolo 9 danno i gruppi $\mathbb{Z}_n$, e il piccolo teorema di Fermat diventa un caso del teorema di Lagrange. Il suo traguardo sono i teoremi di Sylow, nel suo Capitolo 5. A3 richiede tutto questo libro, e usa soprattutto i Capitoli da 5 a 9. A4, *Anelli*, parte da A3 e A2, *Algebra lineare avanzata*, ed è scritto.

F4 ti insegna a scrivere dimostrazioni in Lean 4 con la sua libreria Mathlib. Richiede tutto questo libro, e soprattutto il Capitolo 12. Il suo Capitolo 8 fa in Lean gli insiemi, le funzioni e i quozienti dei Capitoli da 4 a 6. Il suo Capitolo 9 formalizza il Capitolo 6 di A1, fino al teorema del rango, che è il suo traguardo. F7, *Teoria dei tipi*, parte da F4 e F2, ed è scritto.

## Altri libri

*How to Prove It* di Velleman e *Book of Proof* di Hammack, che è gratuito, coprono gran parte di questo libro, con molti esercizi in più. *The Mechanics of Proof* di Macbeth dà ogni dimostrazione in Lean accanto alla dimostrazione in parole, al livello di questo libro. *How to Solve It* di Pólya è un libro breve su come trovare l'idea di una dimostrazione. *Naive Set Theory* di Halmos va oltre i Capitoli 4 e 10, e F3 va ancora oltre. *An Introduction to the Theory of Numbers* di Hardy e Wright è il riferimento classico per i risultati dei Capitoli 8 e 9, e va molto oltre. *Foundations of Analysis* di Landau e *Analysis I* di Tao costruiscono i numeri a partire dagli assiomi di Peano, come fa il Capitolo 11, e poi passano ai numeri reali. Il *Natural Number Game* dimostra le regole della Sezione 11.2 in Lean, un livello alla volta, in un browser. Le note di ogni capitolo nominano questi e altri libri.
