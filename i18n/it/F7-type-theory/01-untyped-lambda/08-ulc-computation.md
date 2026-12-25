---
title: "Collegamento: computazione"
source: content/F7-type-theory/01-untyped-lambda/08-ulc-computation.md
source_hash: "3f354991"
translator: agent
reviewed_by: ""
---

Questa sezione risponde a F5, che usa il λ-calcolo come modello di computazione nel suo Capitolo 5. Spiega perché un calcolo che calcola tutto non può funzionare come logica e, di conseguenza, perché il capitolo successivo aggiunge i tipi. I capitoli successivi non dipendono da questa sezione.

## Computazione {#sec:ulc-link-f5 link=F5}

I numeri possono essere codificati come termini. Si scrive $f^n x$ per $f(f(\cdots(f x)\cdots))$ con $n$ copie di $f$, in modo che $f^0 x = x$. Il numerale di Church di $n$ è il termine $\overline{n} = \lambda f.\lambda x.f^n x$, che applica una funzione $n$ volte. Quindi $\overline{0} = \lambda f.\lambda x.x$, $\overline{1} = \lambda f.\lambda x.f x$ e $\overline{2} = \lambda f.\lambda x.f(f x)$. L'aritmetica diventa allora un insieme di termini. Il successore $\lambda n.\lambda f.\lambda x.f(n f x)$ applica $f$ una volta in più rispetto a $n$, e la riga 19 della tabella della @sec:ulc-strategies mostra che manda $\overline{1}$ in $\overline{2}$ in tre passi. Il termine $\overline{m}\,\overline{n}$ applica la funzione «applica $f$ $n$ volte» $m$ volte, quindi calcola $\overline{n^m}$. La riga 9 è il caso $\overline{2}\,\overline{2}$: l'ordine normale raggiunge $\lambda x.\lambda x'.x(x(x(x x')))$, che è $\overline{4}$ con nomi legati diversi.

Un programma ha bisogno anche di cicli, e il λ-calcolo li ottiene applicando un termine a sé stesso. Sia $W = \lambda x.f(x x)$. Allora $Y f \to_\beta W W \to_\beta f(W W)$, e $f(Y f) \to_\beta f(W W)$, quindi
$$ Y f =_\beta f(Y f). $$
Dunque $Y f$ è un punto fisso di $f$, per ogni termine $f$. Con $Y$, una funzione può chiamare sé stessa, come in una [[recursive-definition|definizione ricorsiva]]. Il termine $Y f$ non ha forma normale quando $f$ è una variabile (riga 16 della tabella): ogni passo in ordine normale, dopo il primo, produce un'altra copia di $f$.

Una funzione parziale sui numeri naturali è λ-definibile se esiste un termine $F$ che fa due cose: manda ogni $\overline{n}$ nel numerale del valore in $n$ dove la funzione è definita, e in un termine senza forma normale dove non lo è. Church propose che le funzioni λ-definibili siano esattamente le funzioni calcolabili da un algoritmo [@church1936a], e Turing dimostrò che sono le funzioni calcolate dalle sue macchine [@turing1937]. F5 dimostra nel suo Capitolo 5 che le funzioni λ-definibili sono le [[computable-function|funzioni calcolabili]] del suo Capitolo 1.

Ciò ha due conseguenze per questo capitolo. La prima: poiché alcune funzioni calcolabili sono parziali, alcuni termini non hanno forma normale, come $\Omega$ ha mostrato nella @prop:ulc-omega. La seconda: nessun algoritmo decide se un termine ha una forma normale [@church1936a], quindi nessuna condizione semplice sui termini non tipati isola quelli che terminano.

Per la logica questo è fatale. Church intendeva il suo calcolo del 1932 come fondamento della logica, in cui le formule sono termini [@church1932]. Punti fissi come $Y f$ permettono a una formula di parlare di sé stessa, e Kleene e Rosser dimostrarono che i sistemi logici di Church e di Curry sono incoerenti [@kleenerosser1935]. È sopravvissuta la parte del calcolo senza logica, oggetto di questo capitolo, che è coerente nel senso della parte 3 della @prop:ulc-unique-normal-form.

La cura consiste nell'assegnare un tipo a ogni termine e nel consentire $M N$ solo quando il tipo di $N$ si adatta al tipo di $M$. Allora $x x$ non ha tipo, poiché $x$ dovrebbe avere contemporaneamente un tipo $A$ e un tipo $A \to B$. Il capitolo successivo definisce il λ-calcolo con tipi semplici e dimostra che ogni termine tipato è fortemente normalizzante. Lean ha tipi di questo genere e rifiuta il termine $\lambda x.x x$:

```lean
#check fun x => x x
```

```text
D.lean:1:16: error: Function expected at
  x
but this term has type
  ?m.1

Note: Expected a function because this term is being applied to the argument
  x
fun x => ?m.3 : (x : ?m.1) → ?m.4 x
```

Lean assegna a $x$ un tipo sconosciuto `?m.1`, scopre che `x` viene applicato a un argomento mentre il suo tipo non è un tipo funzione, e si ferma con un errore.
