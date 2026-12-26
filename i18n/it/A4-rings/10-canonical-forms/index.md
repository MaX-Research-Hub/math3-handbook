---
title: Le forme canoniche di A2, di nuovo
source: content/A4-rings/10-canonical-forms/index.md
source_hash: "a48d71d3"
translator: agent
reviewed_by: ""
---

A2, Capitoli 6 e 7, ha classificato le matrici quadrate su un campo a meno di similitudine. Ha costruito la forma di Jordan a partire dagli autospazi generalizzati e dalle catene, e la forma canonica razionale a partire dai sottospazi ciclici e dalla forma di Smith di $xI - A$. Ogni dimostrazione era fatta per il proprio scopo. Il Capitolo 9 di questo libro ha dimostrato un teorema per ogni modulo finitamente generato su un dominio a ideali principali. Questo capitolo applica quel teorema all'anello $F[x]$ e al modulo $V_A$ di una matrice, e ricava entrambe le forme di A2 come corollari.

La @fig:canf-opening mostra l'intero percorso per una matrice. La matrice $A$ presenta il modulo $V_A$ tramite $xI - A$. La forma normale di Smith di $xI - A$ dà i fattori invarianti, e questi danno la forma canonica razionale. Le loro potenze di fattori irriducibili, i divisori elementari, danno la forma di Jordan quando gli autovalori appartengono a $F$.

::: figure fig:canf-opening {fig=a4-canf-opening width=1.0}
Una matrice e le sue tre forme. A sinistra: una matrice $A$ di interi, di dimensioni $3 \times 3$. Seconda: la forma normale di Smith di $xI - A$ su $\mathbb{Q}[x]$, con l'unico fattore invariante $(x - 1)^2(x - 2)$. Terza: la forma canonica razionale, la matrice compagna di quel fattore. A destra: la forma di Jordan, con i blocchi $J_2(1)$ e $J_1(2)$ ombreggiati.
:::

Il capitolo legge prima $V_T$ come modulo di torsione finitamente generato su $F[x]$ e dimostra che $xI - A$ lo presenta. Il teorema di struttura dà poi la forma canonica razionale, il criterio di similitudine e la forma di Jordan. I ranghi delle potenze di $A - \lambda I$ contano i blocchi di Jordan, con il ragionamento di conteggio del teorema di unicità. Il teorema di Cayley-Hamilton e il criterio per una matrice diagonalizzabile seguono dai fattori invarianti. Un dizionario mette in corrispondenza i gruppi abeliani di A3 con gli operatori di A2. Il capitolo finisce con le classi di similitudine delle matrici $2 \times 2$ su un campo finito. Un pacchetto Go calcola la forma razionale e la forma di Jordan di una matrice razionale con la forma normale di Smith del Capitolo 9.

## Obiettivi

Dopo questo capitolo saprai:

- leggere un operatore $T$ su uno spazio vettoriale come modulo di torsione finitamente generato $V_T$ su $F[x]$, e i suoi sottospazi invarianti come sottomoduli;
- dimostrare che $xI - A$ è una matrice di presentazione di $V_A$ su ogni campo;
- ricavare la forma canonica razionale di una matrice dalla forma normale di Smith di $xI - A$, e dimostrarne esistenza e unicità dal teorema di struttura;
- stabilire se due matrici sono simili, e dimostrare che la similitudine non dipende dal campo;
- ricavare la forma di Jordan dai divisori elementari, e contare i blocchi di Jordan dai ranghi delle potenze di $A - \lambda I$;
- dimostrare di nuovo il teorema di Cayley-Hamilton, trovare il polinomio minimo dai fattori invarianti e stabilire se una matrice è diagonalizzabile;
- tradurre un enunciato sui gruppi abeliani finiti in uno sugli operatori, e viceversa;
- contare le classi di similitudine delle matrici $2 \times 2$ su un campo finito, e le classi di coniugio di $\mathrm{GL}_2$ su di esso.

## Prerequisiti

Dal Capitolo 4 serve che $F[x]$ sia un [[euclidean-domain|dominio euclideo]], quindi un [[principal-ideal-domain|dominio a ideali principali]], e che un polinomio irriducibile generi un [[maximal-ideal|ideale massimale]]. Dal Capitolo 8 servono i [[module|moduli]], i [[submodule|sottomoduli]], i [[cyclic-module|moduli ciclici]], le [[module-direct-sum|somme dirette]], le [[module-presentation|matrici di presentazione]] e gli annullatori. Dal Capitolo 9 servono la [[smith-normal-form|forma normale di Smith]], il [[structure-theorem-pid|teorema di struttura]], i [[module-invariant-factors|fattori invarianti]] e i [[module-elementary-divisors|divisori elementari]] di un modulo, e la dimostrazione del @thm:snf-uniqueness. Da A2 servono il [[module-of-operator|modulo di un operatore]], i [[cyclic-subspace|sottospazi ciclici]], le [[companion-matrix|matrici compagne]], il [[minimal-polynomial|polinomio minimo]], i [[jordan-block|blocchi di Jordan]], la [[jordan-form|forma di Jordan]] e la [[rational-canonical-form|forma canonica razionale]]. Da A3 servono le [[conjugacy-class|classi di coniugio]], i [[centralizer|centralizzatori]] e il [[general-linear-group|gruppo lineare generale]].
