---
title: Esercizi
source: content/G2-classical-geometry/04-wallpaper-groups/exercises.md
source_hash: "fb52a2af"
translator: agent
reviewed_by: ""
---

::: exercise exr:wpg-frieze-letters {level=1}
Trova il gruppo di ogni fregio.

1. $\ldots$ L L L L $\ldots$
2. $\ldots$ b d b d $\ldots$
3. $\ldots$ H H H H $\ldots$
4. $\ldots$ p b p b $\ldots$, con le lettere p e b alla stessa altezza.
:::

::: exercise exr:wpg-lattice-type {level=1}
Trova il tipo del reticolo con ciascuna base: (1) $(3, 0)$, $(0, 2)$; (2) $(2, 0)$, $(1, \sqrt{3})$; (3) $(1, 2)$, $(2, -1)$; (4) $(2, 1)$, $(3, 3)$.
:::

::: exercise exr:wpg-hex-orders {level=1}
Per quali $n$ in $\{2, 3, 4, 5, 6\}$ una rotazione di ordine $n$ attorno a $O$ manda $\Lambda_6$ in sé?
:::

::: exercise exr:wpg-reduce-hand {level=2}
Riduci la base $(6, 1)$, $(10, 3)$ con l'@alg:wpg-lattice-reduce. Trova il tipo e l'area del reticolo.
:::

::: exercise exr:wpg-p4g-point-group {level=2}
Elenca le otto matrici del gruppo puntuale di p4g. Per quali di esse un elemento di p4g con questa matrice è una riflessione?
:::

::: exercise exr:wpg-frieze-generators {level=2}
Mostra che ogni gruppo di fregio è generato da al massimo tre elementi. Quali gruppi di fregio sono generati da un elemento?
:::

::: exercise exr:wpg-symmorphic-four {level=2}
Mostra che i gruppi pg, pmg, pgg e p4g del @thm:wpg-seventeen non sono simmorfici, e che gli altri tredici lo sono.
:::

::: exercise exr:wpg-brick-wall {level=2}
Un muro è costruito con mattoni di dimensione $2 \times 1$. I mattoni della fila $k \le y \le k + 1$ hanno gli angoli $(2m + k, k)$ con $m$ interi. Trova il reticolo, gli specchi e il gruppo del muro.
:::

::: exercise exr:wpg-no-translations {level=3}
Sia $G$ un gruppo discreto di isometrie la cui unica traslazione è l'identità. Mostra che $G$ è finito, e quindi è uno dei gruppi del @thm:ipl-leonardo.
:::

::: exercise exr:wpg-crystallographic-cyclotomic {level=3}
Dai una terza dimostrazione del @thm:wpg-crystallographic. Mostra che il polinomio caratteristico di $R_{2\pi/n}$ ha coefficienti interi quando $R_{2\pi/n}$ lascia invariato un reticolo, e usa il grado di $e^{2\pi i/n}$ su $\mathbb{Q}$.
:::

::: exercise exr:wpg-forced-lattice {level=3}
Sia $G$ un gruppo discreto di isometrie con $\Lambda \ne \{0\}$, e $G_0$ contenga una rotazione di ordine $n \ge 3$. Mostra che $G$ è un gruppo cristallografico piano.
:::

::: exercise exr:wpg-pm-pg {level=3}
Mostra che pm e pg non sono isomorfi come gruppi astratti, benché abbiano lo stesso gruppo puntuale e lo stesso reticolo.
:::

::: exercise exr:wpg-domain-p4g {level=3}
Trova un dominio fondamentale di p4g che sia un triangolo, e verifica la sua area con la @prop:wpg-domain-area.
:::

::: exercise exr:wpg-compute-name {level=3 compute=true}
Con il pacchetto `examples/G2/wallpaper`, costruisci il gruppo con base del reticolo $(3, 1)$, $(5, 2)$ e generatori $R_{\pi/2}$ e $(S_0, (1/2, 1/2))$, e il gruppo con base $(1, 0)$, $(21/2, \sqrt{3}/2)$ e generatori $R_{2\pi/3}$ e $S_0$. Stampa una base ridotta, il tipo del reticolo e il nome di ciascun gruppo. Poi spiega perché `New` fallisce per la base $(1, 0)$, $(0, 1)$ e i generatori $R_{\pi/2}$ e $(S_0, (0, 1/2))$.
:::

::: exercise exr:wpg-fedorov {level=4 source=fedorov1891}
Fedorov diede la prima lista completa dei diciassette gruppi piani [@fedorov1891]. Usando l'illustrazione in [@schattschneider1978], associa i suoi gruppi alle righe del @thm:wpg-seventeen.
:::

::: exercise exr:wpg-polya-motif {level=4 source=polya1924}
Pólya disegnò un motivo per ciascuno dei diciassette gruppi [@polya1924]. Mostra che ogni gruppo cristallografico piano $G$ è il gruppo completo di simmetrie di qualche motivo. Prendi un punto $P$ il cui stabilizzatore è banale, e poni in ogni punto $g(P)$ l'immagine di un piccolo motivo senza simmetrie.
:::

::: exercise exr:wpg-full-symbols {level=4 source=schattschneider1978}
Leggi le regole per i simboli internazionali completi in [@schattschneider1978]. Scrivi il simbolo completo di ciascuno dei diciassette gruppi, e spiega ogni lettera a partire dagli specchi e dagli assi di glissoriflessione dei motivi della @fig:wpg-seventeen-a e la @fig:wpg-seventeen-b.
:::

::: exercise exr:wpg-cost-list {level=4 source=conway2008}
Trova tutte le parole della forma nella @def:wpg-orbifold-signature il cui costo nel @thm:wpg-cost è $2$, e mostra che ce ne sono esattamente diciassette [@conway2008].
:::

## Parliamone

- La dimostrazione del @thm:wpg-seventeen è un lungo studio di casi, mentre lo schema della @fig:wpg-flowchart è breve. Quale dei due useresti per convincere un amico che esistono solo diciassette gruppi?
- La restrizione cristallografica esclude una rotazione di ordine $5$. Eppure alcune tassellazioni del piano, come quelle di Penrose, hanno una simmetria di ordine cinque attorno a un punto. Quale ipotesi di questo capitolo non vale per loro?
- Progetto: fotografa dieci motivi su muri, pavimenti e tessuti, e trova il gruppo di ciascuno con la @fig:wpg-flowchart. Quali gruppi sono comuni, e quali non hai trovato?
