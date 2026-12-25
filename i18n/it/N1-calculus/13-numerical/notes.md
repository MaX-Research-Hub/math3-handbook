---
title: Note
source: content/N1-calculus/13-numerical/notes.md
source_hash: "84fc7ccc"
translator: agent
reviewed_by: ""
---

## Storia

Nel manoscritto *De analysi* del 1669 Newton risolse $x^3 - 2x - 5 = 0$: partendo da 2 scrisse $x = 2 + q$, tenne i termini di primo grado in $q$ e ripeté la sostituzione con il nuovo polinomio [@ypma1995]. Joseph Raphson pubblicò nel 1690 una forma più semplice, che lavorava sul polinomio originale a ogni passo [@ypma1995]. Nessuno dei due usò le derivate. Thomas Simpson diede il metodo per equazioni generali, con le flussioni, nel 1740, quindi la forma dell'@eq:num-newton è sua [@oconnor2005s; @ypma1995]. In compenso, la regola della @def:simpson-rule è più antica di Simpson: la imparò da Newton, come egli stesso dichiarò [@oconnor2005s].

Stefan Banach dimostrò il teorema del punto fisso per contrazioni nella sua tesi del 1922, per gli spazi normati completi, definiti in quello stesso lavoro [@banach1922]. Il @thm:contraction-fixed-point ne è il caso particolare per un intervallo.

Lewis Fry Richardson calcolò le tensioni in una diga in muratura nel 1911 con due diverse maglie ed eliminò il termine principale dell'errore [@richardson1911]; nel 1927 lui e J. Arthur Gaunt descrissero il metodo in generale come «l'approccio differito al limite» [@richardson1927]. Werner Romberg dispose l'estrapolazione ripetuta come una tabella nel 1955. Huygens usò l'idea nel 1654 per migliorare le sue stime di $\pi$ [@oconnor2013r].

I numeri in virgola mobile della @def:num-float sono quelli dello standard IEEE 754 del 1985, seguito da quasi tutti i computer. Prima, ogni marca di computer aveva la sua aritmetica [@goldberg1991; @higham2002].

## Dove porta questo capitolo

I Capitoli 14 e 15 studiano i limiti di funzioni e le serie di potenze; i polinomi di Taylor sono allora un metodo di calcolo, e i loro resti danno stime dell'errore come quelle dimostrate in questo capitolo. Il Capitolo 16 definisce $\exp$, $\ln$, $\sin$ e $\cos$, e i metodi di questo capitolo ne calcolano i valori. Il Capitolo 17 costruisce soluzioni approssimate di equazioni differenziali passo per passo, con un passo e un ordine di convergenza.

Per una funzione periodica liscia su un periodo completo i termini della formula di Eulero-Maclaurin si annullano, e la regola dei trapezi converge più rapidamente di qualsiasi potenza di $h$ [@trefethen2014]. Le formule di integrazione di Gauss raggiungono la stessa rapidità per funzioni lisce su un intervallo [@trefethen2019]. Il volume C1 sull'analisi numerica riprende queste regole e gli arrotondamenti degli algoritmi nel loro insieme.

## Altri libri

Süli e Mayers [@suli2003] sono un primo corso di analisi numerica con dimostrazioni complete. Higham [@higham2002] è il testo di riferimento sugli errori di arrotondamento. Ortega e Rheinboldt [@ortega2000] trattano il metodo di Newton in più variabili, con il teorema di Kantorovich dell'@exr:num-kantorovich.
