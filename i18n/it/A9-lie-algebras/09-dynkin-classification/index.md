---
title: Diagrammi di Dynkin e classificazione
source: content/A9-lie-algebras/09-dynkin-classification/index.md
source_hash: "108846c8"
translator: agent
reviewed_by: ""
---

Quante algebre di Lie semplici esistono? Infinite, ma l'elenco è breve. Comprende quattro serie infinite, che già conosciamo: matrici di traccia $0$ e matrici che conservano una forma simmetrica o alternante. Oltre a queste esistono esattamente altre cinque algebre. Ogni algebra dell'elenco è descritta da un piccolo grafo, e la @fig:dynk-opening mostra tutti i grafi.

::: figure fig:dynk-opening {fig=a9-dynk-opening width=1}
I diagrammi di Dynkin connessi: quattro serie a sinistra e cinque diagrammi singoli a destra. I vertici sono numerati come in Bourbaki. Una freccia punta verso la radice più corta.
:::

Questo capitolo dimostra che l'elenco è completo. Prima una base di un sistema di radici diventa una matrice di interi, e la matrice diventa un grafo. Poi la geometria euclidea elementare e una disuguaglianza lasciano solo nove tipi di grafi. Infine torniamo dai grafi alle algebre. Per questo passaggio serve un teorema di Serre, che enunciamo senza dimostrazione. Il risultato è il traguardo di questo volume.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere la matrice di Cartan e il diagramma di Dynkin di una base, e ricavare l'uno dall'altra;
- dimostrare che la matrice di Cartan determina il sistema di radici;
- dimostrare che ogni diagramma di Dynkin connesso è di uno dei tipi $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ e $G_2$;
- costruire in coordinate i sistemi di radici $F_4$, $E_8$, $E_7$ ed $E_6$, e trovare le radici massime;
- scrivere le relazioni di Serre di una matrice di Cartan, e dire che cosa afferma il teorema di Serre;
- enunciare la classificazione delle algebre di Lie semplici, e indicare quali passaggi della sua dimostrazione questo libro omette;
- spiegare gli isomorfismi tra algebre classiche di rango piccolo;
- riconoscere i diagrammi dei tipi A, D ed E in un problema sui quiver.

## Prerequisiti

Dal Capitolo 7 servono i [[root-system|sistemi di radici]], le [[root-system-base|basi]], le stringhe di radici (@prop:rsys-strings), la costruzione delle radici positive (@prop:rsys-add-simple), i [[irreducible-root-system|sistemi di radici irriducibili]] e gli esempi classici (@prop:rsys-classical). Dal Capitolo 6 servono gli spazi delle radici, le copie di $\mathfrak{sl}_2$ in essi e il teorema sulle [[cartan-subalgebra|sottoalgebre di Cartan]] (@thm:rtsp-conjugacy). La Sezione 9.7 usa l'algebra di Lie libera (@def:pbw-free) del Capitolo 10, che non dipende da questo capitolo. Da «Algebra lineare» servono le matrici [[positive-definite|definite positive]] (Capitolo 12). La Sezione 9.9 menziona i [[quiver|quiver]] da «Moduli» (Capitolo 1).

## Convenzioni

Come nel Capitolo 7, $\Phi$ è un sistema di radici in uno spazio euclideo $E$, e $\langle v, \alpha \rangle = 2(v, \alpha)/(\alpha, \alpha)$ è lineare in $v$. Una base $\Delta$ ha un ordine $\alpha_1, \dots, \alpha_n$ dei suoi elementi, e $n$ è il rango. Tutte le algebre di Lie hanno dimensione finita, salvo diversa indicazione nel testo. Numeriamo le radici semplici di ogni tipo come fa Bourbaki [@bourbaki1968]. In $B_n$, $C_n$, $D_n$ si tratta dell'ordine della @prop:rsys-classical, e in $G_2$ la radice $\alpha_1$ è corta.
