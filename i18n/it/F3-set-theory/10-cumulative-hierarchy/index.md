---
title: La gerarchia cumulativa e il principio di riflessione
source: content/F3-set-theory/10-cumulative-hierarchy/index.md
source_hash: "cf426c36"
translator: agent
reviewed_by: ""
---

Parti dall'insieme vuoto. Prendi tutti i sottoinsiemi di ciò che hai, e ripeti lungo gli ordinali. A ogni limite, raccogli tutto ciò che hai costruito fino a quel punto. Gli insiemi che ottieni formano gli stadi $V_\alpha$ della gerarchia cumulativa, e la @fig:cum-opening li disegna come la lettera V. Questo capitolo mostra che, sotto l'assioma di fondazione, ogni insieme appare a qualche stadio. Quindi gli stadi danno una carta geografica dell'intero universo degli insiemi.

::: figure fig:cum-opening {fig=f3-cum-opening width=0.75}
L'universo $V$ come la lettera V. Gli ordinali salgono lungo l'asse, e lo stadio $V_\alpha$ è la parte sotto il livello $\alpha$. Gli stadi crescono con $\alpha$, e ogni insieme sta in qualche stadio.
:::

La Sezione 10.1 definisce gli stadi e trova la cardinalità dei primi; $V_\omega$ è l'insieme degli insiemi ereditariamente finiti del Capitolo 1. La Sezione 10.2 definisce il rango di un insieme, cioè lo stadio in cui l'insieme appare per la prima volta, e la Sezione 10.3 trasforma la fondazione in un principio di induzione e di ricorsione su $\in$. La Sezione 10.4 colloca i sistemi numerici del Capitolo 2 nella gerarchia. La Sezione 10.5 mostra che $V_\kappa$ è un modello di ZFC quando $\kappa$ è un cardinale inaccessibile, quindi ZFC non può dimostrare che questi cardinali esistano. La Sezione 10.6 dimostra il principio di riflessione: ogni formula vera in $V$ è vera in qualche stadio. La Sezione 10.7 dà i nomi usati in Mathlib.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare gli stadi $V_n$ per $n$ piccolo, con le loro grandezze e i loro codici di Ackermann, tramite l'@alg:cum-stage;
- dimostrare che ogni stadio è transitivo e che la fondazione colloca ogni insieme in qualche stadio;
- calcolare il rango e la chiusura transitiva di un insieme, a mano e con l'@alg:cum-rank e l'@alg:cum-transitive-closure;
- dimostrare enunciati su tutti gli insiemi con l'induzione su $\in$, e definire funzioni con la ricorsione su $\in$;
- trovare lo stadio di $\omega$, $\mathbb{R}$ e $\mathcal{P}(\mathbb{R})$, e mostrare che $V_{\omega + \omega}$ è un modello degli assiomi di Zermelo ma non del rimpiazzamento;
- dimostrare che $V_\kappa$ è un modello di ZFC per un $\kappa$ inaccessibile, e spiegare perché ZFC non dimostra che $\kappa$ esista;
- enunciare e dimostrare il principio di riflessione, e dedurne che ZFC non ha un insieme finito di assiomi;
- leggere i nomi in Mathlib `ZFSet.vonNeumann`, `ZFSet.rank`, `ZFSet.inductionOn` e `Cardinal.IsInaccessible`.

## Prerequisiti

Ti servono gli assiomi del Capitolo 1, in particolare la fondazione (@def:zfc-foundation, @def:zfc-replacement), e gli insiemi ereditariamente finiti con i loro codici di Ackermann (@def:zfc-hereditarily-finite, @thm:zfc-ackermann). Ti servono gli insiemi transitivi e le coppie del Capitolo 2 (@def:zrel-transitive, @def:zrel-kuratowski-pair). Ti servono gli ordinali del Capitolo 3 (@def:wo-ordinal, @def:wo-limit), e la ricorsione su relazioni ben fondate del Capitolo 4 (@thm:tfr-recursion, @thm:tfr-recursion-wf, @prop:tfr-epsilon-well-founded). Dai Capitoli 6 e 8 ti servono i numeri beth, i cardinali regolari e i limiti forti (@def:crd-beth, @def:cof-regular, @def:cof-strong-limit). La Sezione 10.5 enuncia il secondo teorema di incompletezza di Gödel (@thm:inc-second).
