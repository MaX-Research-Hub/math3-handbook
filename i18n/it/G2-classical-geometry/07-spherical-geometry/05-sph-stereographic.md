---
title: Proiezione stereografica
source: content/G2-classical-geometry/07-spherical-geometry/05-sph-stereographic.md
source_hash: "8699b0f0"
translator: agent
reviewed_by: ""
---

La proiezione stereografica manda la sfera sul piano. Conserva gli angoli e manda le circonferenze in circonferenze. Identifichiamo il piano $x_3 = 0$ di $\mathbb{R}^3$ con $\mathbb{R}^2$ e scriviamo $N = (0, 0, 1)$ per il polo nord.

::: definition def:sph-stereographic (Proiezione stereografica)
La **proiezione stereografica** della sfera da $N$ è l'applicazione $s : S^2 \setminus \{ N \} \to \mathbb{R}^2$ che manda $x$ nel punto in cui la retta per $N$ e $x$ incontra il piano $x_3 = 0$:
$$s(x) = \frac{(x_1, x_2)}{1 - x_3}.$$
:::

::: lean def:sph-stereographic
:::

Il punto $N + t(x - N)$ della retta ha terza coordinata $0$ per $t = 1/(1 - x_3)$, il che dà la formula. Sia $r^2 = u^2 + v^2$. L'applicazione inversa è
$$s^{-1}(u, v) = \frac{(2u, \, 2v, \, r^2 - 1)}{r^2 + 1}.$$
Per verificarlo, osserva che il vettore a destra ha lunghezza $1$, poiché $4r^2 + (r^2 - 1)^2 = (r^2 + 1)^2$. La sua terza coordinata dà $1 - x_3 = 2/(r^2 + 1)$, quindi $s$ lo manda in $(u, v)$. Quindi $s$ è una biiezione da $S^2 \setminus \{ N \}$ al piano. Fissa l'equatore e manda l'emisfero australe nel disco unitario. La @fig:sph-stereographic mostra l'applicazione.

::: figure fig:sph-stereographic {fig=g2-sph-stereographic width=1}
(a) Una sezione per $N$: la retta da $N$ per $x$ incontra il piano $x_3 = 0$ in $s(x)$. (b) La circonferenza $C_1$ per $N$ va su una retta, e la circonferenza $C_2$ va su una circonferenza. Il programma della figura controlla entrambe le immagini.
:::

## Le circonferenze vanno in circonferenze

Una circonferenza sulla sfera è l'intersezione di $S^2$ con un piano $\alpha x_1 + \beta x_2 + \gamma x_3 = h$, dove $\alpha^2 + \beta^2 + \gamma^2 = 1$ e $|h| < 1$. È una circonferenza massima quando $h = 0$. Passa per $N$ esattamente quando $\gamma = h$.

::: theorem thm:sph-stereographic-circles (Proiezione stereografica e circonferenze) {lean="none: Mathlib has stereographic projection, but not its action on circles"}
Sia $C$ la circonferenza di $S^2$ nel piano $\alpha x_1 + \beta x_2 + \gamma x_3 = h$, come sopra.

1. Se $C$ passa per $N$, allora $s$ manda $C \setminus \{ N \}$ sulla retta $\alpha u + \beta v = h$.
2. Se $C$ non passa per $N$, allora $s$ manda $C$ sulla circonferenza di centro $(\alpha, \beta)/(h - \gamma)$ e raggio $\sqrt{1 - h^2} / |\gamma - h|$.
:::

::: proof
Un punto $(u, v)$ del piano è l'immagine di un punto di $C$ esattamente quando $s^{-1}(u, v)$ soddisfa l'equazione del piano. Moltiplichiamo quell'equazione per $r^2 + 1$:
$$2\alpha u + 2\beta v + \gamma (r^2 - 1) = h (r^2 + 1), \quad \text{cioè} \quad (\gamma - h) r^2 + 2\alpha u + 2\beta v - (\gamma + h) = 0.$$
(1) Se $\gamma = h$, l'equazione è $\alpha u + \beta v = h$. È una retta, poiché $\alpha^2 + \beta^2 = 1 - h^2 > 0$.

(2) Se $\gamma \ne h$, dividiamo per $\gamma - h$ e completiamo i quadrati:
$$\Bigl( u + \frac{\alpha}{\gamma - h} \Bigr)^2 + \Bigl( v + \frac{\beta}{\gamma - h} \Bigr)^2 = \frac{(\gamma + h)(\gamma - h) + \alpha^2 + \beta^2}{(\gamma - h)^2} = \frac{1 - h^2}{(\gamma - h)^2}.$$
Il membro di destra è positivo, quindi questa è la circonferenza dell'enunciato.
:::

L'immagine di una circonferenza massima è una retta per $0$ oppure una circonferenza che incontra la circonferenza unitaria in due punti antipodali (@exr:sph-stereo-angles). I passi della dimostrazione si possono invertire, quindi ogni retta e ogni circonferenza del piano è l'immagine di una circonferenza della sfera.

## Gli angoli sono conservati

L'angolo tra due curve in un punto comune è l'angolo tra i loro vettori tangenti. Un'applicazione è conforme quando conserva questi angoli.

::: theorem thm:sph-stereographic-conformal (La proiezione stereografica conserva gli angoli) {lean="none: Mathlib has stereographic projection, but not the fact that it keeps angles"}
Se due curve su $S^2 \setminus \{ N \}$ si incontrano con angolo $\theta$, le loro immagini mediante $s$ si incontrano con angolo $\theta$.
:::

::: proof
Basta dimostrare la stessa affermazione per $F = s^{-1}$, poiché allora vale per le curve $s \circ \gamma$. Sia $D = r^2 + 1$. Derivando la formula di $F$ si ottiene
$$\frac{\partial F}{\partial u} = \frac{2}{D^2} \bigl( 1 + v^2 - u^2, \, -2uv, \, 2u \bigr), \qquad \frac{\partial F}{\partial v} = \frac{2}{D^2} \bigl( -2uv, \, 1 + u^2 - v^2, \, 2v \bigr).$$
Con $p = 1 + v^2$ e $q = u^2$, il quadrato del primo vettore, senza il suo fattore, è $(p - q)^2 + 4u^2 v^2 + 4u^2 = (p - q)^2 + 4pq = (p + q)^2 = D^2$. Quindi entrambi i vettori hanno lunghezza $2/D$. Il loro prodotto scalare è
$$\frac{4}{D^4} \bigl( -2uv(1 + v^2 - u^2) - 2uv(1 + u^2 - v^2) + 4uv \bigr) = 0.$$
Quindi la derivata di $F$ in $(u, v)$ è $2/D$ volte un'applicazione lineare che conserva lunghezze e angoli. Per la regola della catena, questa applicazione manda i vettori tangenti di due curve in un punto comune in quelli delle loro immagini, quindi l'angolo resta lo stesso.
:::

Il fattore $2/(r^2 + 1)$ vale $1$ sulla circonferenza unitaria e tende a $0$ lontano dall'origine, quindi la proiezione non conserva le lunghezze.

## L'applicazione antipodale nel piano

Scriviamo i punti del piano come numeri complessi $z = u + iv$, così che $s(x) = (x_1 + i x_2)/(1 - x_3)$. Allora $|s(x)|^2 = (1 - x_3^2)/(1 - x_3)^2 = (1 + x_3)/(1 - x_3)$ e un breve calcolo dà
$$s(-x) = -\frac{x_1 + i x_2}{1 + x_3} = -\frac{1}{\overline{s(x)}}.$$
Allo stesso modo, la riflessione rispetto all'equatore, $(x_1, x_2, x_3) \mapsto (x_1, x_2, -x_3)$, diventa l'applicazione $z \mapsto 1/\bar{z}$, l'inversione rispetto alla circonferenza unitaria. Il Capitolo 11 usa queste applicazioni come moti del piano iperbolico.

::: check chk:sph-stereographic
1. Calcola $s(1, 0, 0)$, $s(0, 0, -1)$ e $s(0, 3/5, 4/5)$.
2. Qual è l'immagine dell'equatore? Di un meridiano?
3. Calcola $s^{-1}(1, 1)$.
:::
