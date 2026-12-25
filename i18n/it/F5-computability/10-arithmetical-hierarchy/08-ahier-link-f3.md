---
title: "Collegamento: salti lungo gli ordinali"
source: content/F5-computability/10-arithmetical-hierarchy/08-ahier-link-f3.md
source_hash: "7c13e52f"
translator: agent
reviewed_by: ""
---

I salti $\emptyset, \emptyset', \emptyset'', \dots$ proseguono oltre i livelli finiti, lungo gli ordinali di F3. I capitoli successivi di questo volume non dipendono da questa sezione.

## Oltre gli insiemi aritmetici {#sec:ahier-link-ordinals link=F3}

Metti insieme i salti finiti in un unico insieme,
$$ \emptyset^{(\omega)} = \{ \pi(n, x) : x \in \emptyset^{(n)} \} . $$
Poiché $x \mapsto \pi(n, x)$ riduce $\emptyset^{(n)}$ a esso, $\emptyset^{(\omega)}$ non è aritmetico (@thm:ahier-proper, @thm:ahier-closure). Il suo salto è $\emptyset^{(\omega + 1)}$, indicizzato da un ordinale (@def:wo-ordinal). Per proseguire, un programma ha bisogno di nomi per ordinali più grandi.

Un buon ordinamento calcolabile è un buon ordinamento (@def:wo-well-order) con campo e relazione decidibili. L'ordine lessicografico su $\mathbb{N} \times \mathbb{N}$ è un buon ordinamento per la @prop:wo-lex-product, di tipo d'ordine $\omega^2$ (@def:wo-order-type): le coppie $(0, b)$ formano una copia di $\omega$, poi le coppie $(1, b)$, e così via. Con la funzione coppia (@alg:rgm-pair) è calcolabile (@fig:ahier-ordinals).

::: figure fig:ahier-ordinals {fig=f5-ahier-ordinals width=1.0}
L'ordine lessicografico su $\mathbb{N} \times \mathbb{N}$. Ogni colonna è una copia di $\omega$, e le colonne si susseguono, quindi il tipo è $\omega^2$. Ogni punto è etichettato con il suo codice $\pi(a, b)$.
:::

Il salto si itera lungo un buon ordinamento calcolabile, mettendo insieme i precedenti, come sopra, ai limiti. L'$\mathcal{O}$ di Kleene nomina gli ordinali di tali ordini [@kleene1938], e il teorema di ricorsione (@thm:cenum-recursion) definisce il salto lungo un nome. Gli insiemi calcolabili in tali salti iterati sono gli insiemi iperaritmetici. Kleene dimostrò che sono gli insiemi $\Delta^1_1$ della gerarchia analitica, i cui quantificatori variano anche sugli insiemi [@kleene1955]. F13 misura le teorie tramite ordinali calcolabili.

::: check chk:ahier-link-ordinals
1. $\emptyset^{(\omega)}$ è calcolabile in $\emptyset^{(n)}$ per un certo $n$?
2. Quale coppia è il minimo elemento sopra tutte le coppie $(0, b)$ nell'ordine della @fig:ahier-ordinals?
3. Trova un buon ordinamento calcolabile di tipo $\omega + 1$ su $\mathbb{N}$.
:::
