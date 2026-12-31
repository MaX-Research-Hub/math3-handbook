---
title: Sei pronto?
source: content/G4-manifolds/00-front/02-g4-are-you-ready.md
source_hash: "10aa7b90"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da G1, *Topologia*, A2, *Algebra lineare avanzata* e N2, *Analisi in più variabili*. Contiene 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone impiega circa 60 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:g4-answers, e ogni risposta indica la sezione di G1, A2 o N2 che insegna la competenza corrispondente.

Se rispondi bene a 12 domande o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 4 servono per i Capitoli 1 e 4. Le domande da 5 a 8 servono per i Capitoli 2, 7 e 8. Le domande 9 e 10 servono per i Capitoli 2 e 3, e le domande da 11 a 15 per i Capitoli da 8 a 10.

## Topologia

1. Incolla due copie della retta reale in ogni punto tranne 0: su $\mathbb{R} \times \{0, 1\}$, identifica $(x, 0)$ con $(x, 1)$ per ogni $x \ne 0$. Dimostra che ogni punto dello spazio quoziente ha un intorno aperto omeomorfo a $\mathbb{R}$, ma che lo spazio quoziente non è di Hausdorff.
2. Dimostra che un sottoinsieme compatto $K$ di uno spazio di Hausdorff $X$ è chiuso in $X$. Poi trova un sottoinsieme compatto dello spazio della domanda 1 che non è chiuso.
3. Copri $\mathbb{R}$ con gli insiemi aperti $U_1 = (-\infty, 1)$ e $U_2 = (-1, \infty)$. Trova funzioni continue $\psi_1, \psi_2 \colon \mathbb{R} \to [0, 1]$ con $\psi_1 + \psi_2 = 1$, con il supporto di $\psi_1$ in $U_1$ e il supporto di $\psi_2$ in $U_2$.
4. Dimostra che $\mathbb{R}^n$ è a base numerabile: trova una base numerabile della sua topologia.

## Algebra multilineare

5. Trova la base duale della base $\mathbf{v}_1 = (1, 0)$, $\mathbf{v}_2 = (1, 1)$ di $\mathbb{R}^2$. Scrivi ogni funzionale della base duale nella forma $(x, y) \mapsto ax + by$.
6. Qual è la dimensione di $\Lambda^2(\mathbb{R}^4)$? Scrivine una base.
7. Su $\mathbb{R}^2$, siano $\alpha = dx + 2\, dy$ e $\beta = 3\, dx - dy$. Calcola $\alpha \wedge \beta$ come multiplo di $dx \wedge dy$, e confronta il fattore con un determinante.
8. Sia $\omega$ una forma bilineare su $\mathbb{R}^2$ tale che $\omega(\mathbf{u}, \mathbf{u}) = 0$ per ogni $\mathbf{u}$. Dimostra che $\omega(\mathbf{u}, \mathbf{v}) = \omega(\mathbf{e}_1, \mathbf{e}_2)\det[\mathbf{u}\ \mathbf{v}]$, dove $[\mathbf{u}\ \mathbf{v}]$ è la matrice con colonne $\mathbf{u}$ e $\mathbf{v}$.

## Derivate

9. Sia $F(x, y) = (x^2 - y^2, 2xy)$. In quali punti di $\mathbb{R}^2$ il teorema della funzione inversa fornisce un'inversa locale di $F$? $F$ è iniettiva su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$?
10. Dimostra che 6 è un valore regolare di $f(x, y, z) = x^2 + 2y^2 + 3z^2$. Trova il piano tangente all'insieme di livello $f = 6$ nel punto $(1, 1, 1)$.

## Integrali e forme

11. Calcola $\iint_D e^{-(x^2 + y^2)} \, dA$, dove $D$ è il disco unitario, usando coordinate polari.
12. Sia $C$ la circonferenza di raggio $r$ centrata nell'origine, percorsa una volta in senso antiorario. Calcola $\oint_C (x \, dy - y \, dx)$, e spiega come il risultato è legato all'area del disco.
13. Sia $f$ una funzione di classe $C^2$ su $\mathbb{R}^3$. Dimostra che $\operatorname{curl} \nabla f = \mathbf{0}$. Quale teorema del calcolo viene usato nella dimostrazione?
14. Sia $\omega = y \, dx + z \, dy + x \, dz$ su $\mathbb{R}^3$. Calcola $d\omega$, e confrontalo con il rotore del campo vettoriale $(y, z, x)$.
15. Sia $S$ l'emisfero superiore della sfera unitaria, con la normale rivolta verso l'alto, e sia $\mathbf{F} = (-y, x, 0)$. Calcola il flusso di $\operatorname{curl} \mathbf{F}$ attraverso $S$ e l'integrale di linea di $\mathbf{F}$ lungo il bordo di $S$, e verifica che coincidono.
