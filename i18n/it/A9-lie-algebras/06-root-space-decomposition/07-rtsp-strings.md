---
title: Stringhe di radici
source: content/A9-lie-algebras/06-root-space-decomposition/07-rtsp-strings.md
source_hash: "eb9edc76"
translator: agent
reviewed_by: ""
---

L'ultima dimostrazione ha usato i multipli di una radice $\alpha$. Ora prendiamo una seconda radice $\beta$ e camminiamo da essa a passi di $\alpha$.

## La stringa attraverso una radice

::: definition def:rtsp-string (Stringhe di radici)
Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$. La **stringa di radici** di $\beta$ lungo $\alpha$ è l'insieme delle radici della forma $\beta + i\alpha$ con $i \in \mathbb{Z}$.
:::

::: lean def:rtsp-string
:::

Per il @thm:rtsp-dim-one nessun $\beta + i\alpha$ è $0$, poiché $\beta$ non è un multiplo di $\alpha$.

::: proposition prop:rtsp-string (Le stringhe non hanno buchi)
Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$.

1. Esistono interi $r, q \geq 0$ tali che $\beta + i\alpha$ è una radice esattamente per $-r \leq i \leq q$.
2. $\beta(h_\alpha) = r - q$. In particolare $\beta(h_\alpha)$ è un intero.
3. $[L_\alpha, L_\beta] = L_{\alpha + \beta}$ quando $\alpha + \beta$ è una radice.
:::

::: proof
Sia $K$ la somma degli spazi $L_{\beta + i\alpha}$ con $i \in \mathbb{Z}$. Per la @prop:rtsp-additive è un modulo di $S_\alpha$ rispetto a $\operatorname{ad}$. Su $L_{\beta + i\alpha}$ l'elemento $h_\alpha$ agisce come $(\beta + i\alpha)(h_\alpha) = \beta(h_\alpha) + 2i$. Nessuna delle funzioni $\beta + i\alpha$ è $0$. Quindi ogni addendo non nullo è uno spazio delle radici, e ha dimensione $1$ (@thm:rtsp-dim-one). Gli autovalori di $h_\alpha$ su $K$ hanno quindi molteplicità $1$. Sono interi della stessa parità. Quindi al più uno tra i numeri $0$ e $1$ è un autovalore. Per il @cor:sltw-count la somma delle molteplicità di $0$ e $1$ è il numero degli addendi irriducibili di $K$, quindi questo numero è al più $1$. Poiché $K \neq 0$, $K$ è irriducibile, e $K \cong V(m)$ per un certo $m \geq 0$.

1. Gli autovalori di $h_\alpha$ su $V(m)$ sono tutti i numeri $m, m - 2, \dots, -m$. Quindi gli $i$ per cui $\beta + i\alpha$ è una radice formano un intervallo $-r \leq i \leq q$ senza buchi. Contiene $i = 0$, quindi $r, q \geq 0$.

2. L'autovalore massimo è $\beta(h_\alpha) + 2q = m$, e il minimo è $\beta(h_\alpha) - 2r = -m$. La somma delle due equazioni è $2\beta(h_\alpha) + 2q - 2r = 0$.

3. Prendiamo un autovalore di $h$ su $V(m)$ diverso da $m$. Per l'@eq:sltw-action l'elemento $e$ manda il suo autospazio sull'autospazio dell'autovalore successivo maggiore, poiché lì il fattore non è $0$. Se $\alpha + \beta$ è una radice, allora l'autovalore di $L_\beta$ non è il massimo. Quindi $\operatorname{ad} e_\alpha$ manda $L_\beta$ su tutta $L_{\alpha + \beta}$.
:::

::: lean prop:rtsp-string
:::

Il numero delle radici nella stringa è $r + q + 1 = m + 1$. Per $\mathfrak{sl}_3$ con $\alpha = \varepsilon_1 - \varepsilon_2$ e $\beta = \varepsilon_2 - \varepsilon_3$, la stringa è $\beta, \alpha + \beta$. Quindi $r = 0$, $q = 1$ e $\beta(h_\alpha) = -1$, che è il valore di $h_2 - h_3$ in $\operatorname{diag}(1, -1, 0)$.

La @fig:rtsp-string mostra una stringa più lunga. Compare in un'algebra di Lie di dimensione $14$, chiamata $G_2$. Nel suo diagramma di radici ci sono due radici $\alpha_1$ e $\alpha_2$ tali che la stringa di $\alpha_2$ lungo $\alpha_1$ ha quattro radici.

::: figure fig:rtsp-string {fig=a9-rtsp-string width=0.85}
La stringa di $\alpha_2$ lungo $\alpha_1$ in $G_2$, come modulo $V(3)$. Sotto ogni radice è scritto il suo valore in $h_{\alpha_1}$. Le frecce superiori sono $\operatorname{ad} e_{\alpha_1}$ e le frecce inferiori sono $\operatorname{ad} f_{\alpha_1}$.
:::

::: corollary cor:rtsp-reflection-closed (Interi e radici riflesse)
Siano $\alpha, \beta \in \Phi$. Allora $\beta(h_\alpha) \in \mathbb{Z}$, e $\beta - \beta(h_\alpha)\alpha \in \Phi$.
:::

::: proof
Per $\beta = \pm\alpha$ il numero è $\pm2$, e $\beta - \beta(h_\alpha)\alpha = -\beta$ è una radice. Per $\beta \neq \pm\alpha$ il numero è $r - q$, e $\beta - (r - q)\alpha$ sta nella stringa, poiché $-r \leq q - r \leq q$.
:::

::: lean cor:rtsp-reflection-closed
:::

Nella stringa la radice $\beta + i\alpha$ va in $\beta + (q - r - i)\alpha$. Quindi l'applicazione $\gamma \mapsto \gamma - \gamma(h_\alpha)\alpha$ inverte ogni stringa. In $V(m)$ questa è la simmetria tra gli autovalori $k$ e $-k$.

## Le stringhe di una radice in $G_2$

Le radici di $G_2$ sono le $12$ funzioni $\pm\alpha_1$, $\pm\alpha_2$, $\pm(\alpha_1 + \alpha_2)$, $\pm(2\alpha_1 + \alpha_2)$, $\pm(3\alpha_1 + \alpha_2)$, $\pm(3\alpha_1 + 2\alpha_2)$. Il Capitolo 9 costruisce l'algebra. Qui usiamo l'elenco come dato per un calcolo, e il programma di questa sezione calcola le stringhe. Le stringhe lungo $\alpha_1$ sono le righe della @fig:rtsp-g2-strings. Le loro lunghezze sono $1, 4, 4, 1$, e con le due radici $\pm\alpha_1$ si ottiene $10 + 2 = 12$.

::: figure fig:rtsp-g2-strings {fig=a9-rtsp-g2-strings width=0.7}
Le $12$ radici di $G_2$ in righe parallele ad $\alpha_1$. Quattro righe sono stringhe lungo $\alpha_1$, con $1, 4, 4, 1$ radici. La riga centrale contiene $-\alpha_1, 0, \alpha_1$. Non è una stringa di radici, poiché $0$ non è una radice.
:::

La riga centrale è il motivo della condizione $\beta \neq \pm\alpha$ nella definizione. Il suo modulo è $H \oplus L_\alpha \oplus L_{-\alpha}$, dove il peso $0$ ha molteplicità $\dim H$. Questo modulo era l'oggetto della sezione precedente.

::: algorithm alg:rtsp-strings (Stringhe di radici)
Ingressi: un insieme finito $\Phi$ di radici, e $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$. Uscita: $r$ e $q$.

1. Poni $r = 0$. Finché $\beta - (r + 1)\alpha \in \Phi$, aumenta $r$ di $1$.
2. Poni $q = 0$. Finché $\beta + (q + 1)\alpha \in \Phi$, aumenta $q$ di $1$.
3. Restituisci $r$ e $q$.
:::

I cicli si fermano poiché $\Phi$ è finito, e trovano l'intera stringa poiché essa non ha buchi. L'uscita dà $\beta(h_\alpha) = r - q$ senza alcuna matrice. Nel codice `phi` è l'insieme delle radici, e `plus(alpha, s)` aggiunge $s\alpha$.

```go file=examples/A9/roots/roots.go region=string
for phi[beta.plus(alpha, -(r+1)).key()] {
    r++
}
for phi[beta.plus(alpha, q+1).key()] {
    q++
}
return r, q
```

::: example ex:rtsp-string-matrix (Interi dalle stringhe)
In $\mathfrak{sl}_4$ sia $\alpha = \varepsilon_2 - \varepsilon_3$. Per $\beta = \varepsilon_1 - \varepsilon_2$, la funzione $\beta + \alpha = \varepsilon_1 - \varepsilon_3$ è una radice, mentre $\beta + 2\alpha$ e $\beta - \alpha$ non lo sono. Quindi $r = 0$, $q = 1$ e $\beta(h_\alpha) = -1$. Per $\beta = \varepsilon_1 - \varepsilon_4$, né $\beta + \alpha$ né $\beta - \alpha$ è una radice, quindi $\beta(h_\alpha) = 0$. Entrambi sono coerenti con $h_\alpha = \operatorname{diag}(0, 1, -1, 0)$.
:::

::: check chk:rtsp-strings
1. Una stringa ha i numeri $r = 2$ e $q = 1$. Di quale modulo $V(m)$ si tratta, e quali sono i valori in $h_\alpha$ delle sue radici?
2. Siano $\alpha, \beta \in \Phi$ con $\beta \neq \pm\alpha$ e $\beta(h_\alpha) < 0$. Dimostra che $\alpha + \beta$ è una radice.
3. In $G_2$, trova la stringa di $\alpha_1$ lungo $\alpha_2$ dall'elenco delle radici, e il numero intero $\alpha_1(h_{\alpha_2})$.
:::
