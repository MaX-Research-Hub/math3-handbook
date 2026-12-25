---
title: Automazione
source: content/F4-formal-mathematics/07-automation/index.md
source_hash: "5ebc550c"
translator: agent
reviewed_by: ""
---

Nei capitoli precedenti di questo libro, la maggior parte dei passi di una dimostrazione usava un lemma. Molti passi di una dimostrazione su carta sono di routine: sviluppare un quadrato, sommare due disuguaglianze, verificare che 97 sia primo, vedere che una somma di quadrati non è negativa. Lean ha tattiche che compiono tali passi senza aiuto. Questo capitolo mostra che cosa risolve ciascuna, come funziona al suo interno, che cosa stampa quando fallisce e che cosa fare in quel caso. La @fig:auto-opening le classifica in base ai problemi che risolvono.

::: figure fig:auto-opening {fig=f4-auto-opening width=1.0}
Le tattiche di questo capitolo, ordinate in base ai problemi che risolvono. Ogni casella indica il tipo di obiettivo, le tattiche per esso e la sezione che le spiega. Le tattiche nella riga superiore decidono una classe fissa di enunciati. Le tattiche nella riga inferiore cercano e possono fallire su un enunciato vero.
:::

La Sezione 7.1 spiega `simp`, che riscrive un'espressione con molti lemmi finché nessun lemma si applica più. La Sezione 7.2 calcola con i numeri: `norm_num`, `decide`, `omega` e le tattiche per le conversioni. La Sezione 7.3 dimostra equazioni in anelli, campi e gruppi con `ring`, `field_simp`, `linear_combination`, `abel` e `group`. La Sezione 7.4 dimostra disuguaglianze con `linarith`, `nlinarith`, `positivity` e `gcongr`, e dimostra il lemma di Farkas, che è la ragione per cui `linarith` funziona. La Sezione 7.5 cerca dimostrazioni in logica con `tauto`, `aesop` e `grind`, e dimostra la continuità con `fun_prop`. La Sezione 7.6 spiega che cosa l'automazione non fa e quando scrivere i passi direttamente.

## Obiettivi

Dopo questo capitolo sai:

- Scegliere una tattica per un obiettivo in base alla sua forma e dire perché le altre tattiche falliscono su di esso;
- Usare `simp`, `simp only` e `simp?`, contrassegnare un lemma per `simp` ed evitare un ciclo;
- Calcolare con `norm_num`, `decide` e `omega`, e spostare le conversioni con `push_cast`;
- Dimostrare equazioni con `ring`, `field_simp` e `linear_combination`, e spiegare la forma normale che `ring` calcola;
- Dimostrare disuguaglianze con `linarith`, `nlinarith`, `positivity` e `gcongr`, e spiegare il certificato che `linarith` trova;
- Dimostrare il lemma di Farkas mediante l'eliminazione di Fourier e Motzkin;
- Usare `aesop`, `grind` e `fun_prop`, e leggere i loro script;
- Riconoscere quando una tattica è lenta o fragile, e sostituirla con passi espliciti.

## Prerequisiti

Sono necessari i Capitoli 1-6 di questo libro. In particolare, servono lo stato delle tattiche e le dimostrazioni con tattiche del Capitolo 3, le proposizioni decidibili della Sezione 4.7, la struttura di Mathlib del Capitolo 5 e le ricerche del Capitolo 6. Dalla matematica servono le disuguaglianze lineari di S11 e i polinomi di S15. I gruppi e gli anelli appaiono come esempi; il Capitolo 4 li ha introdotti come classi e A3 studia i gruppi. La Sezione 7.4 usa l'eliminazione di una variabile da due disuguaglianze, come nella soluzione di un sistema di due disuguaglianze lineari nel piano.
