---
title: Fasci quasicoerenti
source: content/G13-schemes/08-quasi-coherent-sheaves/index.md
source_hash: "ac0735b5"
translator: agent
reviewed_by: ""
---

L'ideale $(x, y)$ di $k[x, y]$ è formato dai polinomi che si annullano nell'origine. Di quanti generatori ha bisogno vicino a un punto $P$ del piano? Se $P$ non è l'origine, allora $x$ o $y$ è invertibile vicino a $P$, e un generatore basta. Nell'origine ne servono due (@fig:qcoh-opening). Quindi un modulo dà una famiglia di spazi vettoriali sul piano, e la loro dimensione non è costante.

::: figure fig:qcoh-opening {fig=g13-qcoh-opening width=0.8}
Il numero di generatori di cui l'ideale $(x, y)$ ha bisogno vicino ai punti del piano su $\mathbb{F}_7$. Le coordinate orizzontale e verticale vanno da $-3$ a $3$. Il numero è $1$ in $48$ punti e $2$ nell'origine.
:::

Un modulo su un anello $A$ diventa così un oggetto sullo spazio $\operatorname{Spec} A$. Questo capitolo lo costruisce. L'oggetto è un fascio, le sue sezioni su $D(f)$ sono gli elementi di $M_f$, e la sua fibra in un punto è uno spazio vettoriale sul campo residuo. Su uno schema non affine si incollano questi fasci. Il risultato è un *fascio quasicoerente*. Questi fasci sono per uno schema ciò che i moduli sono per un anello.

Tre domande attraversano il capitolo. Quali operazioni sui moduli sopravvivono all'incollamento? Che cosa dice la dimensione delle fibre sul fascio? E come si trovano sezioni sullo spazio proiettivo, dove le funzioni sono solo le costanti?

## Obiettivi

Dopo questo capitolo potrai:

- costruire un fascio da un modulo, e recuperare il modulo dal fascio;
- decidere se un dato fascio di moduli è quasicoerente;
- calcolare immagini dirette, tirare indietro, prodotti tensoriali e fibre di fasci quasicoerenti;
- descrivere sottoschemi chiusi mediante fasci di ideali, e morfismi affini mediante fasci di algebre;
- usare il rango delle fibre per dimostrare che un fascio è localmente libero;
- trovare tutte le sezioni dei fasci $\mathcal{O}(d)$ sullo spazio proiettivo su un anello qualsiasi;
- dimostrare che un fascio coerente su un sottoschema chiuso di $\mathbb{P}^n$ ha abbastanza sezioni dopo un twist.

## Prerequisiti

Ti servono i Capitoli da 1 a 5 di questo libro, soprattutto la successione esatta del @thm:aff-exact, gli schemi quasicompatti e quasiseparati (@sec:schm-qcqs), i sottoschemi chiusi (@thm:fpr-closed-affine) e i morfismi affini (@def:mph-affine). Da F6 ti servono nuclei, conucleo e successioni esatte di fasci (Capitolo 12). Da A7 il testo usa la localizzazione, il supporto di un modulo e il lemma di Nakayama (Capitolo 2), i moduli graduati (Capitolo 9) e i moduli localmente liberi (Capitolo 12). I fibrati in rette $\mathcal{O}(d)$ di G7 (Sezione 12.8) tornano nell'ultima parte.
