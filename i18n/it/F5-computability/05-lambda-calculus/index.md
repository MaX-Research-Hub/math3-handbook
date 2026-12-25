---
title: "Il λ-calcolo come modello di calcolo"
source: content/F5-computability/05-lambda-calculus/index.md
source_hash: "919dc2a5"
translator: agent
reviewed_by: ""
---

I Capitoli da 1 a 4 hanno costruito tre modelli di calcolo: macchine a registri, macchine di Turing e funzioni ricorsive parziali. Questo capitolo aggiunge un modello del tutto privo di memoria. Un λ-termine è una funzione scritta come regola, e l'unico passo di calcolo consiste nell'applicare una regola a un argomento: $(\lambda x.\, M) N$ diventa $M$ con $N$ al posto di $x$. Church costruì il calcolo intorno al 1932 come fondamento della logica, ed è diventato il primo modello nel quale fu dimostrata l'indecidibilità di un problema.

I numeri sono codificati come termini che iterano una funzione, così che $2$ è «applica $f$ due volte». La ricorsione deriva da un termine $\mathsf{Y}$ tale che $\mathsf{Y} F = F (\mathsf{Y} F)$. Con queste due codifiche il calcolo definisce esattamente le funzioni ricorsive parziali. Questo chiude il cerchio del Capitolo 4, ridisegnato nella @fig:lcalc-opening, dove le frecce tratteggiate della @fig:murec-opening ora sono piene.

::: figure fig:lcalc-opening {fig=f5-lcalc-opening width=1.0}
I quattro modelli del volume. Una freccia da un modello a un altro significa che ogni funzione parziale calcolata nel primo è calcolata nel secondo; l'etichetta indica come. Le due frecce tra le funzioni ricorsive parziali e il λ-calcolo sono la @prop:lcalc-recursive-definable e la seconda metà del @thm:lcalc-equivalence di questo capitolo.
:::

I passi possono essere eseguiti in qualsiasi ordine. Il teorema di Church-Rosser afferma che il risultato non dipende dall'ordine, e il teorema di standardizzazione afferma che un ordine fisso trova il risultato ogni volta che esiste.

Il pacchetto Go `examples/F5/lambda` analizza e riduce termini, conta i passi e traduce i termini in combinatori, così che i numeri del capitolo possano essere verificati direttamente.

## Obiettivi

Dopo questo capitolo saprai:

- sostituire nei λ-termini senza cattura e ridurli con ordine normale e applicativo;
- dimostrare il teorema di Church-Rosser mediante riduzione parallela e concludere che le forme normali sono uniche;
- calcolare con i numerali di Church, valori di verità e coppie, e definire la ricorsione mediante punti fissi;
- dimostrare che le funzioni λ-definibili sono le funzioni ricorsive parziali;
- tradurre i λ-termini nei combinatori $\mathsf{S}$ e $\mathsf{K}$.

## Prerequisiti

Da F1 servono le variabili legate (@sec:for-all-there-exists), e da F2 la sostituzione e la cattura (@def:fol-term-substitution, @def:fol-substitutable). Da questo volume servono le funzioni parziali (@def:rgm-partial-function), la ricorsione primitiva e la codifica delle sequenze (@def:prec-primitive-recursive, @prop:prec-coding), e la forma normale di Kleene (@thm:murec-normal-form).
