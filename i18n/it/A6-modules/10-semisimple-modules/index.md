---
title: Moduli semplici e semisemplici
source: content/A6-modules/10-semisimple-modules/index.md
source_hash: "33415dc7"
translator: agent
reviewed_by: ""
---

L'algebra di gruppo $\mathbb{Q}[C_6]$ del gruppo ciclico di ordine $6$ è un anello di dimensione $6$ su $\mathbb{Q}$. Si spezza come prodotto di quattro campi, $\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$, di dimensioni $1$, $1$, $2$ e $2$ (@fig:ssm-opening). Ciascun fattore è un modulo i cui unici sottomoduli sono $0$ e se stesso, e l'anello è la loro somma diretta. Questo capitolo studia questi moduli, quelli semplici, e i moduli che sono somma diretta di essi, quelli semisemplici. Il lemma di Schur controlla le applicazioni tra di essi, e ne segue una descrizione di ogni modulo su anelli come $\mathbb{Q}[C_6]$. Le stesse idee stabiliscono quando una matrice ammette un complemento invariante per ogni sottospazio invariante.

::: figure fig:ssm-opening {fig=a6-ssm-opening width=0.9}
L'anello $\mathbb{Q}[C_6] \cong \mathbb{Q}[x]/(x^6 - 1)$ come barra lunga $6$, la sua dimensione, spezzato dai fattori di $x^6 - 1 = \Phi_1 \Phi_2 \Phi_3 \Phi_6$ in quattro addendi semplici di dimensioni $1$, $1$, $2$ e $2$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- determinare i moduli semplici su $\mathbb{Z}$, $k[x]$ e $M_n(D)$, e usare il lemma di Schur sulle applicazioni tra di essi;
- stabilire se un modulo è semisemplice, in ciascuna delle sue tre forme equivalenti;
- stabilire, dal polinomio minimo, se una matrice dà un modulo semisemplice;
- spezzare l'algebra di gruppo di un gruppo ciclico in addendi semplici, e capire perché non funziona quando la caratteristica divide l'ordine;
- determinare le componenti isotipiche, l'anello degli endomorfismi e il soccolo di un modulo;
- riconoscere gli anelli semisemplici, e usare il fatto che tutti i loro moduli sono semisemplici e proiettivi.

## Prerequisiti

Servono il [[zorns-lemma|lemma di Zorn]] (@thm:fld-zorn) e i teoremi di isomorfismo per i moduli (@thm:modh-isomorphism-theorems). Servono inoltre il [[module-of-operator|modulo di un operatore]] con i suoi divisori elementari (@def:canf-module-of-operator, @thm:snf-elementary), le [[group-algebra|algebre di gruppo]] (@def:lmod-group-algebra), gli [[endomorphism-ring|anelli di endomorfismi]] (@thm:lmod-end-of-r) e i [[projective-module|moduli proiettivi]] (@thm:proj-equivalent). Il Capitolo 9 tratta le [[composition-series|serie di composizione]] (@thm:flen-jordan-holder), e A4 dà il teorema cinese dei resti (@thm:rcrt-crt). Gli [[semisimple-operator|operatori semisemplici]] di A2 (@def:minp-semisimple) sono il punto di partenza della @sec:ssm-operators.
