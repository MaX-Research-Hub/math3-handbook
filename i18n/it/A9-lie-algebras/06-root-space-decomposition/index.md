---
title: Sottoalgebre di Cartan e decomposizione in spazi delle radici
source: content/A9-lie-algebras/06-root-space-decomposition/index.md
source_hash: "ef06d4ae"
translator: agent
reviewed_by: ""
---

In $\mathfrak{sl}_3$ la parentesi con una matrice diagonale moltiplica ogni unità matriciale $E_{ij}$ per un numero. Per $i \neq j$ questi numeri sono sei funzioni lineari della matrice diagonale. Rappresentate come vettori, sono i vertici di un esagono regolare (@fig:rtsp-opening).

::: figure fig:rtsp-opening {fig=a9-rtsp-opening width=0.75}
Le sei funzioni $\varepsilon_i - \varepsilon_j$ per $\mathfrak{sl}_3$ come vettori nel piano. Ogni vertice porta l'unità matriciale $E_{ij}$ sulla quale $\operatorname{diag}(h_1, h_2, h_3)$ agisce come $h_i - h_j$. Il punto $0$ al centro rappresenta le matrici diagonali.
:::

Questo capitolo trova un quadro analogo in ogni algebra di Lie semisemplice $L$ su $\mathbb{C}$. Una sottoalgebra $H$ prende il posto delle matrici diagonali, e un insieme finito di funzioni lineari su $H$, le radici, prende il posto dei sei vertici. Ogni radice porta con sé una propria copia di $\mathfrak{sl}_2$ dentro $L$. I moduli di queste copie, che conosciamo dal Capitolo 2, impongono condizioni forti sulle radici. Alla fine le radici sono vettori in uno spazio reale con un prodotto scalare, e le calcoliamo per le algebre classiche.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se una sottoalgebra è torale, e decomporre un modulo nei suoi spazi di peso;
- dimostrare che una sottoalgebra torale massimale è il proprio centralizzatore, e stabilire se una sottoalgebra è o non è una sottoalgebra di Cartan;
- calcolare le radici, gli spazi delle radici e le coradici di un'algebra di Lie di matrici;
- trovare la copia di $\mathfrak{sl}_2$ che appartiene a una radice, e usarla per dimostrare che gli spazi delle radici hanno dimensione $1$;
- calcolare stringhe di radici, e leggere l'intero $\beta(h_\alpha)$ da una stringa;
- dimostrare che la forma di Killing definisce un prodotto scalare sul sottospazio reale generato dalle radici;
- scrivere le radici di $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$, e contarle.

## Prerequisiti

Dal Capitolo 1 servono i [[lie-module|moduli]], le algebre classiche e le loro forme a blocchi (@ex:lalg-block-shapes). Dal Capitolo 2 servono i moduli irriducibili $V(m)$ di $\mathfrak{sl}_2$ (@thm:sltw-classification) e la completa riducibilità per $\mathfrak{sl}_2$. Dal Capitolo 3 servono le [[nilpotent-lie-algebra|algebre nilpotenti]], il teorema di Engel e la forma triangolare di un'algebra risolubile. Dal Capitolo 4 serve la [[killing-form|forma di Killing]]: è invariante, è non degenere su un'algebra semisemplice, e la conosciamo per le algebre classiche. Dal Capitolo 5 serve la [[abstract-jordan-decomposition|decomposizione di Jordan astratta]]. Da «Algebra lineare avanzata» servono lo spazio duale (Capitolo 3), gli operatori diagonalizzabili che commutano (Capitolo 4) e le forme bilineari (Capitolo 10). Da «Algebra lineare» servono le matrici definite positive (Capitolo 12).

## Convenzioni

Il campo è $\mathbb{C}$, e tutte le algebre di Lie e i moduli hanno dimensione finita. Salvo indicazioni contrarie, $L$ è un'algebra di Lie semisemplice su $\mathbb{C}$ e $\kappa$ è la sua forma di Killing. In questo libro l'algebra $0$ non è semisemplice. Avrebbe $H = 0$ e nessuna radice, e non ci sarebbe nulla da dimostrare.

Nel Capitolo 2 la lettera $h$ era un elemento di $\mathfrak{sl}_2$. Qui $H$ è una sottoalgebra di $L$, e $h$ è un elemento qualsiasi di $H$. L'elemento di $\mathfrak{sl}_2$ riappare come $h_\alpha$, con una radice $\alpha$ come indice. Scriviamo $H^*$ per lo spazio duale di $H$ (@def:dual-space). I suoi elementi sono le funzioni lineari $H \to \mathbb{C}$. Sulle matrici diagonali, $\varepsilon_i$ è la funzione che restituisce l'elemento diagonale nella posizione $i$.
