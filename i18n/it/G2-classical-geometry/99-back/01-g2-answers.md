---
title: Risposte alla prova
source: content/G2-classical-geometry/99-back/01-g2-answers.md
source_hash: "be73e3ba"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:g2-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi riprovaci.

1. $R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$: le sue colonne sono le immagini di $\mathbf{e}_1$ e $\mathbf{e}_2$. Il prodotto $R_\alpha R_\beta$ ha l'elemento $\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$ nell'angolo in alto a sinistra e $\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$ sotto a questo, e la seconda colonna segue nello stesso modo. Quindi $R_\alpha R_\beta = R_{\alpha + \beta}$. (A1, Sezioni 3.1 e 3.2.)
2. $S\mathbf{u} = 2\mathbf{u}(\mathbf{u}^{\mathsf{T}}\mathbf{u}) - \mathbf{u} = \mathbf{u}$, perché $\mathbf{u}^{\mathsf{T}}\mathbf{u} = 1$. Per $\mathbf{w} = (-4/5, 3/5)$ si ha $\mathbf{u}^{\mathsf{T}}\mathbf{w} = 0$, quindi $S\mathbf{w} = -\mathbf{w}$. Quindi $S$ è la riflessione rispetto alla retta per $\mathbf{u}$. $S = \frac{1}{25}\begin{bmatrix} -7 & 24 \\ 24 & 7 \end{bmatrix}$, $S^{\mathsf{T}} S = I$ e $\det S = (-49 - 576)/625 = -1$. (A1, Sezione 10.6.)
3. $(1, 2, 3) \times (0, 1, 1) = (2 \cdot 1 - 3 \cdot 1, 3 \cdot 0 - 1 \cdot 1, 1 \cdot 1 - 2 \cdot 0) = (-1, -1, 1)$. I suoi prodotti scalari con i due vettori sono $-1 - 2 + 3 = 0$ e $-1 + 1 = 0$. (A1, Sezione 1.6.)
4. Con i cofattori lungo la prima riga: $1(1 \cdot 0 - 3 \cdot 1) - 2(0 \cdot 0 - 3 \cdot 2) + 1(0 \cdot 1 - 1 \cdot 2) = -3 + 12 - 2 = 7$. (A1, Sezione 7.5.)
5. Il polinomio caratteristico è $(3 - \lambda)^2 - 1$, con radici 4 e 2. Gli autovettori unitari sono $(1, 1)/\sqrt{2}$ per 4 e $(1, -1)/\sqrt{2}$ per 2, e sono ortogonali. (A1, Sezioni 12.1 e 12.2.)
6. $\lVert Q\mathbf{x} \rVert^2 = (Q\mathbf{x})^{\mathsf{T}} Q\mathbf{x} = \mathbf{x}^{\mathsf{T}} Q^{\mathsf{T}} Q \mathbf{x} = \mathbf{x}^{\mathsf{T}}\mathbf{x} = \lVert \mathbf{x} \rVert^2$. Inoltre $1 = \det I = \det(Q^{\mathsf{T}})\det Q = (\det Q)^2$, quindi $\det Q = \pm 1$. (A1, Sezione 10.6.)
7. La traslazione è $\begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$. La rotazione attorno a $(1, 0)$ è la traslazione di $(1, 0)$ dopo la rotazione attorno all'origine dopo la traslazione di $(-1, 0)$, quindi la sua matrice è $\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}$. Fissa $(1, 0, 1)$, come deve essere. (A1, Sezione 6.7.)
8. Completiamo il quadrato: $q = (x + y)^2 + y^2 - z^2$. Con le nuove coordinate $u = x + y$, $v = y$, $w = z$ la forma è $u^2 + v^2 - w^2$, quindi la segnatura è due segni più e un segno meno, $(2, 1)$. Per la legge d'inerzia di Sylvester ogni altra forma diagonale di $q$ ha gli stessi segni. (A2, Sezione 10.4.)
9. $\mathbb{Z}/5\mathbb{Z}$ è un campo, perché 5 è primo. $\mathbb{Z}/4\mathbb{Z}$ non lo è: $2 \cdot 2 = 0$, quindi 2 non ha inverso. In $\mathbb{Z}/7\mathbb{Z}$, $3 \cdot 5 = 15 = 1$, quindi l'inverso di 3 è 5. (A2, Sezione 1.1.)
10. $s r s = r^{-1} = r^3$: una riflessione inverte il verso di una rotazione. Le riflessioni sono i quattro elementi $s$, $rs$, $r^2 s$ e $r^3 s$: due rispetto alle diagonali e due rispetto alle rette per i punti medi di lati opposti. (A3, Sezione 1.4.)
11. Ogni faccia può essere portata a ogni altra faccia, quindi l'orbita ha 6 elementi. Allora $|G| = 6 \cdot 4 = 24$. (A3, Sezioni 4.2 e 4.3.)
12. Sia $g(x) = ax + c$, quindi $g^{-1}(x) = (x - c)/a$. Allora $g(g^{-1}(x) + b) = x + ab$, una traslazione. Quindi ogni coniugato di una traslazione è una traslazione, e $N$ è normale. Per $g(x) = ax$, il coniugato di $x \mapsto x + b$ è $x \mapsto x + ab$. Il gruppo $G$ è il prodotto semidiretto di $N$ e del gruppo delle applicazioni $x \mapsto ax$. (A3, Sezioni 3.3 e 7.3.)
13. Sì. Le quattro rotazioni formano un sottogruppo di indice 2 in un gruppo di ordine 8. Un sottogruppo di indice 2 è normale, perché sia le classi a sinistra sia le classi a destra sono il sottogruppo stesso e il suo complemento. (A3, Sezione 3.3.)
14. Nei triangoli $ABC$ e $ACB$, i lati $AB$ e $AC$ corrispondono ad $AC$ e $AB$, che hanno le stesse lunghezze, e l'angolo in $A$ è lo stesso angolo. Per il primo criterio di congruenza i triangoli sono congruenti, con $B$ corrispondente a $C$. Quindi l'angolo in $B$ è uguale all'angolo in $C$. (S16, Sezione 2.3.)
15. L'angolo maggiore è opposto al lato 7. $\cos C = (3^2 + 5^2 - 7^2)/(2 \cdot 3 \cdot 5) = -15/30 = -1/2$, quindi $C = 120^\circ$. La somma degli angoli è $180^\circ$, quindi gli altri due angoli hanno somma $60^\circ$. (S19, Sezione 4.3; S16, Sezione 3.4.)
