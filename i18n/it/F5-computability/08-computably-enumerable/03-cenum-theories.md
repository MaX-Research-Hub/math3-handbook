---
title: Teoremi di una teoria
source: content/F5-computability/08-computably-enumerable/03-cenum-theories.md
source_hash: "6504b1a0"
translator: agent
reviewed_by: ""
---

F2 ha dimostrato che un programma elenca gli enunciati validi del primo ordine (@prop:henk-listable). Questa sezione riformula tale risultato, e due sue conseguenze, nel linguaggio degli insiemi ricorsivamente enumerabili (r.e.). Gli enunciati sono codificati da numeri, come nella @sec:inc-numbering. L'insieme dei codici degli enunciati è decidibile, e così lo è anche la relazione «$d$ codifica una derivazione di $\sigma$ dalle ipotesi $\alpha_1, \dots, \alpha_n$» (@prop:inc-derivation-check).

::: theorem thm:cenum-theories (I teoremi formano un insieme r.e.) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
Sia $T$ una teoria in un linguaggio finito il cui insieme di assiomi è r.e. Allora l'insieme $\{ \sigma : T \models \sigma \}$ delle sue conseguenze è r.e.
:::

::: proof
Se $T$ non ha assiomi, le sue conseguenze sono gli enunciati validi, e la @prop:henk-listable li elenca. Altrimenti, per il @thm:cenum-equivalent-forms, gli assiomi sono i valori $g(0), g(1), \dots$ di una funzione calcolabile totale $g$. Sia $R(\sigma, z)$ la relazione che dice che $z = \pi(d, n)$ e $d$ codifica una derivazione di $\sigma$ le cui ipotesi aperte sono tra $g(0), \dots, g(n)$. Allora $R$ è decidibile. Per la completezza, $T \models \sigma$ esattamente quando $\exists z \, R(\sigma, z)$, che è della forma 4.
:::

L'elenco è ordinato secondo la grandezza del testimone $z$, approssimativamente secondo la lunghezza della derivazione. La @fig:cenum-theory elenca i teoremi del sistema MIU di Hofstadter in questo modo [@hofstadter1979]. Il suo unico assioma è $\mathrm{MI}$, e ha quattro regole di riscrittura. L'elenco raggiunge ogni teorema in tempo finito. Non dice mai che $\mathrm{MU}$ manca, e questa domanda richiede un invariante: il numero di lettere $\mathrm{I}$ non è mai un multiplo di $3$.

::: figure fig:cenum-theory {fig=f5-cenum-theory width=1.0}
I teoremi del sistema MIU per lunghezza della loro derivazione più breve, da $0$ a $3$ passi. Le regole sono $x\mathrm{I} \to x\mathrm{IU}$ (1), $\mathrm{M}x \to \mathrm{M}xx$ (2), $\mathrm{III} \to \mathrm{U}$ (3) e $\mathrm{UU} \to$ niente (4). Una freccia porta il numero della regola che applica. Il livello successivo aggiunge $14$ teoremi. La parola $\mathrm{MU}$ non appare mai.
:::

Per il linguaggio finito del teorema di Church (@thm:rice-church), gli enunciati validi sono r.e. e non decidibili. Quindi sono un secondo esempio di un insieme che è r.e. e non co-r.e. Gli enunciati non validi sono quelli che ammettono un contromodello, e nessun programma li elenca.

Una teoria completa si trova in una posizione migliore. Per ogni enunciato, essa dimostra l'enunciato o la sua negazione, e un programma può attendere quello dei due che arriva prima.

::: proposition prop:cenum-complete-decidable (Le teorie complete sono decidibili) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
Una teoria completa in un linguaggio finito con un insieme di assiomi r.e. è decidibile: l'insieme delle sue conseguenze è decidibile.
:::

::: proof
Sia $C$ l'insieme delle conseguenze, che è r.e. per il @thm:cenum-theories. Una teoria completa ha un modello (@def:dfn-complete-theory), quindi non dimostra sia $\sigma$ sia $\neg \sigma$. Perciò un numero sta fuori da $C$ esattamente quando non è un enunciato oppure il codice di $\neg \sigma$ sta in $C$. Le due condizioni definiscono insiemi r.e., quindi $\overline{C}$ è r.e. per la @prop:cenum-union, e il @thm:cenum-complement si applica.
:::

Questo dimostra l'@rem:dfn-complete-decidable di F2 per un linguaggio finito. Letto al contrario, dice che una teoria completa indecidibile non ha un insieme di assiomi r.e. La teoria dei numeri naturali è completa. Perciò dire che nessun programma la elenca (@exr:inc-th-not-listable) equivale a dire che essa non è decidibile. Il Capitolo 9 dimostra ciò a partire dal problema dell'arresto.

::: check chk:cenum-theories
1. L'insieme degli enunciati che non sono validi è r.e.?
2. Perché l'elenco della @fig:cenum-theory non mostra mai che $\mathrm{MU}$ non è un teorema?
3. Una teoria completa $T$ ha un insieme di assiomi r.e. Sull'ingresso $\sigma$, per quali due enunciati attende la procedura di decisione?
:::
