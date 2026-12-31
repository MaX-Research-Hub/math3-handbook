---
title: Il prodotto di due rotazioni
source: content/G12-lie-groups/02-exponential-map/01-gexp-opening.md
source_hash: "f840d4e2"
translator: agent
reviewed_by: ""
---

Per un vettore $\mathbf{a} \in \mathbb{R}^3$ sia $\hat{\mathbf{a}} \in \mathfrak{so}(3)$ la matrice dell'applicazione $\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$. Per la [[rodrigues-formula|formula di Rodrigues]] (@prop:lgp-rodrigues), $\exp \hat{\mathbf{a}}$ è la rotazione di angolo $|\mathbf{a}|$ attorno all'asse $\mathbf{a}$. Chiamiamo $\mathbf{a}$ vettore rotazione di questa rotazione. Una rotazione di angolo minore di $\pi$ ha esattamente un vettore rotazione di lunghezza minore di $\pi$.

Sia $\mathbf{a} = (\frac{\pi}{2}, 0, 0)$ e $\mathbf{b} = (0, \frac{\pi}{2}, 0)$. Il prodotto $\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$ ruota prima attorno all'asse $y$ e poi attorno all'asse $x$. La prima rotazione manda $\mathbf{e}_1$ in $-\mathbf{e}_3$, e la seconda manda $-\mathbf{e}_3$ in $\mathbf{e}_2$. Inoltre $\mathbf{e}_2$ va in $\mathbf{e}_3$, e $\mathbf{e}_3$ in $\mathbf{e}_1$. Questa è la rotazione di $120^\circ$ attorno a $(1, 1, 1)$. Il suo vettore rotazione $\mathbf{c} = \frac{2\pi}{3\sqrt{3}} (1, 1, 1)$ è $(1.2092, 1.2092, 1.2092)$. La somma $\mathbf{a} + \mathbf{b} = (1.5708, 1.5708, 0)$ ha lunghezza $\pi/\sqrt{2}$, cioè $127.28^\circ$. L'altro ordine delle rotazioni cambia il segno della terza coordinata di $\mathbf{c}$, mentre la somma non risente affatto dell'ordine.

## I quaternioni unitari forniscono il vettore

Esiste una formula chiusa per le rotazioni. Un quaternione unitario $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$ fornisce la rotazione di angolo $\theta$ attorno al vettore unitario $\mathbf{n}$, e i prodotti si trasformano in prodotti (@thm:lgp-su2-so3). Per $\mathbf{a} = (\alpha, 0, 0)$ e $\mathbf{b} = (0, \beta, 0)$ il prodotto è
$$ \big( \cos\tfrac{\alpha}{2} + i \sin\tfrac{\alpha}{2} \big) \big( \cos\tfrac{\beta}{2} + j \sin\tfrac{\beta}{2} \big) = \cos\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + i \sin\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + j \cos\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} + k \sin\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} . $$ {#eq:gexp-quaternion}
Quindi l'angolo $\theta$ del prodotto soddisfa $\cos\frac{\theta}{2} = \cos\frac{\alpha}{2} \cos\frac{\beta}{2}$, e l'asse è la direzione degli altri tre termini. Due rotazioni di $90^\circ$ danno $\cos\frac{\theta}{2} = \frac{1}{2}$, cioè di nuovo $\theta = 120^\circ$.

::: example ex:gexp-small-turns (Due rotazioni più piccole)
Sia $\mathbf{a} = (0.3, 0, 0)$ e $\mathbf{b} = (0, 0.4, 0)$. Per l'@eq:gexp-quaternion il prodotto ha vettore rotazione
$$ \mathbf{c} = (0.29598, 0.39698, 0.06000) . $$
La somma $(0.3, 0.4, 0)$ la scarta di $0.0602$. La parte principale dell'errore è la terza coordinata $0.06000$, che è metà di $\mathbf{a} \times \mathbf{b} = (0, 0, 0.12)$. Per la @prop:lgp-so3-cross il prodotto vettoriale è l'incrocio di $\mathfrak{so}(3)$. La somma $\mathbf{a} + \mathbf{b} + \frac{1}{2} \, \mathbf{a} \times \mathbf{b}$ scarta $\mathbf{c}$ di appena $0.00503$.
:::

Il resto dell'errore è di nuovo costituito da commutatori. Due commutatori di tre fattori sono $\frac{1}{12} \, \mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = (0, -0.003, 0)$ e $\frac{1}{12} \, \mathbf{b} \times (\mathbf{b} \times \mathbf{a}) = (-0.004, 0, 0)$. Con essi la somma è $(0.296, 0.397, 0.06)$ e l'errore è $0.0000307$. Un quaternione appartiene alle rotazioni, ma un commutatore esiste in ogni algebra di Lie. Quindi poni tre domande per un gruppo di Lie $G$ con algebra di Lie $\mathfrak{g}$.

1. Per quali $X$ e $Y$ vale $\exp X \exp Y = \exp(X + Y)$, e che cosa ciò dice sui gruppi abeliani?
2. Come varia $\exp X$ quando $X$ si allontana da $0$? G4 ha trovato la derivata solo in $X = 0$.
3. Esiste una formula per $\log(\exp X \exp Y)$ che usi solo l'incrocio di $\mathfrak{g}$? Se esiste, l'algebra di Lie conosce tutto il prodotto del gruppo vicino a $e$.

::: check chk:gexp-opening
1. Ruota prima di $90^\circ$ attorno all'asse $x$ e poi di $90^\circ$ attorno all'asse $y$. Dove vanno $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$, e qual è l'asse?
2. Due rotazioni di $180^\circ$ attorno agli assi $x$ e $y$ si susseguono. Trova l'angolo e l'asse del prodotto dall'@eq:gexp-quaternion.
3. Per quali vettori $\mathbf{b}$ le matrici $\exp\hat{\mathbf{a}}$ e $\exp\hat{\mathbf{b}}$ danno $\exp(\hat{\mathbf{a}} + \hat{\mathbf{b}})$ per un vettore piccolo $\mathbf{a} \ne \mathbf{0}$? Indovina dalle formule qui sopra.
:::
