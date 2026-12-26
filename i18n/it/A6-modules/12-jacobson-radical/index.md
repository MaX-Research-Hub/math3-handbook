---
title: Il radicale di Jacobson e il lemma di Nakayama
source: content/A6-modules/12-jacobson-radical/index.md
source_hash: "0319d92a"
translator: agent
reviewed_by: ""
---

L'anello $T_3(k)$ delle matrici triangolari superiori $3 \times 3$ su un campo $k$ è artiniano e non è semisemplice. Le sue matrici strettamente triangolari superiori formano un ideale bilatero $J$ con $J^3 = 0$. Se togliamo $J$, resta la diagonale: $T_3(k)/J \cong k \times k \times k$, un anello semisemplice (@fig:jrad-opening). Quindi $T_3(k)$ è un anello semisemplice con uno strato nilpotente sopra. Questo capitolo mostra che ogni anello $R$ possiede un ideale di questo tipo, il radicale di Jacobson $J(R)$. È la parte di $R$ che ogni modulo semplice ignora. Per un anello artiniano a sinistra, $J(R)$ è nilpotente e $R/J(R)$ è semisemplice, quindi il Capitolo 11 descrive il quoziente.

::: figure fig:jrad-opening {fig=a6-jrad-opening width=0.85}
A sinistra: una matrice di $T_3(k)$. I tre elementi sopra la diagonale, nel colore in evidenza, formano il radicale $J$. A destra: il quoziente $T_3(k)/J$ conserva i tre elementi diagonali ed è il prodotto $k \times k \times k$.
:::

Il radicale porta anche al lemma di Nakayama: un modulo finitamente generato $M$ con $J(R) M = M$ è $0$. I generatori di $M/J(R)M$ si sollevano a generatori di $M$ e su un anello locale tutti gli insiemi minimali di generatori hanno lo stesso numero di elementi.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il radicale di Jacobson di $\mathbb{Z}/n$, di anelli locali, di $T_n(k)$ e delle algebre di gruppo $\mathbb{F}_p[C_n]$;
- stabilire se un elemento appartiene a $J(R)$ con il criterio che $1 - rx$ sia un elemento invertibile;
- dimostrare e usare il lemma di Nakayama e trovare insiemi minimali di generatori su un anello locale;
- dimostrare che il radicale di un anello artiniano a sinistra è nilpotente con quoziente semisemplice, e che un anello artiniano a sinistra è noetheriano a sinistra;
- sollevare idempotenti modulo un ideale nilpotente con il passo $a \mapsto 3a^2 - 2a^3$, e trovare i moduli principali indecomponibili di una piccola algebra.

## Prerequisiti

Servono i [[simple-module|moduli semplici]] (@def:ssm-simple-module, @prop:ssm-simple-cyclic, @cor:ssm-simple-quotient) e gli [[semisimple-ring|anelli semisemplici]] (@def:ssm-semisimple-ring, @thm:ssm-ring-modules) del Capitolo 10, e il criterio del @thm:artw-no-nilpotent, nel Capitolo 11. Dal Capitolo 9 servono i [[artinian-module|moduli artiniani]] e gli anelli artiniani (@def:flen-artinian-module, @def:flen-left-artinian), la lunghezza (@def:flen-length, @thm:flen-finite-length) e gli [[local-ring|anelli locali]] (@def:flen-local-ring, @prop:flen-local-ideal). La Sezione 12.3 usa i [[projective-module|moduli proiettivi]] (@def:proj-projective, @thm:proj-equivalent). Da A4 servono gli [[maximal-ideal|ideali massimali]] (@def:rquo-maximal-ideal), gli [[nilpotent-element|elementi nilpotenti]], gli [[idempotent-element|idempotenti]] (@def:rng-nilpotent, @def:rng-idempotent) e il teorema cinese dei resti (@thm:rcrt-crt).
