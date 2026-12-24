---
title: Note
source: content/S14-linear-functions/07-substitution-method/notes.md
source_hash: "290cd6ca"
translator: agent
reviewed_by: ""
---

## Storia

I metodi per i sistemi di equazioni lineari sono antichi. In Europa, i primi risultati pubblicati sui determinanti compaiono nel *Trattato di algebra* di Colin Maclaurin, pubblicato nel 1748, due anni dopo la sua morte [@oconnor1996]. Il libro dimostra una regola per i sistemi di due e di tre equazioni lineari [@oconnor1996]. Gabriel Cramer diede la regola generale per un numero qualsiasi di equazioni nel 1750, senza una dimostrazione [@oconnor1996]. Oggi questa regola è chiamata regola di Cramer.

Per due equazioni, la regola di Cramer è una formula per la soluzione di $px + qy = r$, $sx + ty = u$. La sua prima coordinata è $x = \frac{rt - qu}{pt - qs}$ quando $pt - qs \neq 0$. Nell'@exr:sub-formula dimostri questa formula per sostituzione. Il numero $pt - qs$ gioca il ruolo di $p + qm$ nel @thm:sub-cases: quando è 0, il sistema non ha soluzioni oppure ne ha infinite.

::: note {for=history}
Lo sapevi? In Giappone, Seki Takakazu scrisse un libro nel 1683 che risolve i sistemi con tabelle di numeri, come i cinesi nei *Nove capitoli* [@oconnor1996]. Il primo determinante in Europa comparve dieci anni dopo, in una lettera di Leibniz del 1693 [@oconnor1996].
:::

## Dove porta questo capitolo

Il Capitolo 8 risolve i sistemi per riduzione, cioè somma o sottrae equazioni intere. La sostituzione è più facile quando un'equazione dà già un'incognita, e la riduzione è spesso più facile quando nessun coefficiente è 1. Il Capitolo 10 usa la sostituzione per trovare quando due tariffe hanno lo stesso costo. In S15, nel Capitolo 12, la sostituzione di una retta nell'equazione di una parabola dà un'equazione di secondo grado, e il sistema può allora avere due soluzioni. In A1, la regola di Cramer ritorna con i determinanti, per sistemi di qualsiasi dimensione.

## Altri libri

Gelfand, Glagoleva e Kirillov [@gelfand1990] risolvono i sistemi per sostituzione e mostrano perché può non esserci una soluzione. Rusczyk [@rusczyk2007] risolve molti problemi per sostituzione, tra cui problemi di età e di cifre. Wu [@wu2020] dimostra che la sostituzione conserva le soluzioni di un sistema, come nel @thm:sub-works. Il libro giapponese per la seconda media [@kodaira1992c] insegna la sostituzione insieme alla riduzione, e confronta i due metodi.
