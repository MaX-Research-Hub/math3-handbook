---
title: Il lemma di Schwarz
source: content/N5-complex-analysis/09-conformal/05-conf-schwarz.md
source_hash: "9bb693a0"
translator: agent
reviewed_by: ""
---

Il principio del modulo massimo maggiora una funzione all'interno di una regione con i suoi valori sul bordo. Per le applicazioni del disco in sé che fissano $0$, la stima prende una forma precisa. La dimostrazione è breve, e il risultato si usa spesso.

::: theorem thm:conf-schwarz-lemma (Lemma di Schwarz)
Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa con $f(0) = 0$. Allora
$$ |f(z)| \le |z| \quad \text{per } z \in \mathbb{D} , \qquad |f'(0)| \le 1 . $$ {#eq:conf-schwarz}
Se $|f(z_0)| = |z_0|$ per un $z_0 \ne 0$, oppure se $|f'(0)| = 1$, allora $f(z) = e^{i\theta} z$ per un $\theta$ reale.
:::

::: proof
Per il @thm:cif-analytic, $f(z) = \sum_{n \ge 1} c_n z^n$ su $\mathbb{D}$, senza termine costante poiché $f(0) = 0$. Dunque $g(z) = \sum_{n \ge 1} c_n z^{n-1}$ è olomorfa su $\mathbb{D}$, con $g(z) = \frac{f(z)}{z}$ per $z \ne 0$ e $g(0) = c_1 = f'(0)$. Sia $0 < r < 1$. Sulla circonferenza $|z| = r$ si ha $|g(z)| < \frac{1}{r}$, poiché $|f| < 1$. Per il @cor:cif-maximum-boundary la stessa stima vale sul disco chiuso $|z| \le r$. Fissa $z$ e fai tendere $r$ a $1$: si ottiene $|g(z)| \le 1$, che è l'@eq:conf-schwarz.

Se $|f(z_0)| = |z_0|$ con $z_0 \ne 0$, oppure $|f'(0)| = 1$, allora $|g|$ raggiunge il suo valore massimo $1$ in un punto di $\mathbb{D}$. Per il principio del modulo massimo (@thm:cif-maximum-modulus) $g$ è una costante di modulo $1$, quindi $g = e^{i\theta}$ e $f(z) = e^{i\theta} z$.
:::

::: lean thm:conf-schwarz-lemma
:::

Chiamiamo il @thm:conf-schwarz-lemma **lemma di Schwarz**. La @fig:conf-schwarz lo illustra per un'applicazione del disco in sé: ogni circonferenza $|z| = r$ viene mandata in una curva interna alla stessa circonferenza.

::: figure fig:conf-schwarz {fig=n5-conf-schwarz width=0.45}
Le circonferenze $|z| = 0.3, 0.6, 0.9$ (tratteggiate) e le loro immagini mediante $f(z) = z \frac{z + 0.5}{1 + 0.5 z}$, che manda $\mathbb{D}$ in $\mathbb{D}$ con $f(0) = 0$. I valori massimi di $|f|$ sulle tre circonferenze sono $0.209$, $0.508$ e $0.869$, nei punti $r > 0$. Qui $f'(0) = 0.5$.
:::

## Gli automorfismi del disco

::: theorem thm:conf-disc-automorphisms (Gli automorfismi del disco) {lean="none: needs the lemma of Schwarz for a map and for its inverse and the case of equality; the proof is long"}
Gli automorfismi di $\mathbb{D}$ sono le applicazioni
$$ f(z) = e^{i\theta} \frac{z - a}{1 - \bar a z} , \qquad a \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:conf-disc-automorphisms}
In particolare ogni automorfismo di $\mathbb{D}$ è una trasformazione di Möbius, e un automorfismo che fissa $0$ è una rotazione.
:::

::: proof
Queste applicazioni sono automorfismi per la @prop:conf-phi. Sia $f$ un automorfismo di $\mathbb{D}$ e sia $a = f^{-1}(0)$. Allora $g = f \circ \varphi_{-a}$ è un automorfismo con $g(0) = f(a) = 0$. Il lemma di Schwarz applicato a $g$ e a $g^{-1}$ dà $|g(z)| \le |z|$ e $|z| = |g^{-1}(g(z))| \le |g(z)|$. Dunque $|g(z)| = |z|$ per ogni $z$, e $g(z) = e^{i\theta} z$ nel caso di uguaglianza. Allora $f = g \circ \varphi_a = e^{i\theta} \varphi_a$.
:::

La dimostrazione mostra come si usa il lemma in generale: prima si porta un punto in $0$ con un'applicazione $\varphi_a$, poi si applica il lemma. Gli stessi passi danno una versione del lemma senza punto fisso.

## Il lemma di Schwarz-Pick

::: theorem thm:conf-schwarz-pick (Lemma di Schwarz-Pick)
Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa. Per ogni $z, w \in \mathbb{D}$,
$$ \left| \frac{f(z) - f(w)}{1 - \overline{f(w)} f(z)} \right| \le \left| \frac{z - w}{1 - \bar w z} \right| , \qquad \frac{|f'(z)|}{1 - |f(z)|^2} \le \frac{1}{1 - |z|^2} . $$ {#eq:conf-schwarz-pick}
Se vale l'uguaglianza nella prima disuguaglianza per una coppia $z \ne w$, o nella seconda per uno $z$, allora $f$ è un automorfismo di $\mathbb{D}$ e l'uguaglianza vale ovunque.
:::

::: proof
Fissa $w$ e poni $g = \varphi_{f(w)} \circ f \circ \varphi_{-w}$. Manda $\mathbb{D}$ in $\mathbb{D}$, e $g(0) = \varphi_{f(w)}(f(w)) = 0$. Per il lemma di Schwarz, $|g(\zeta)| \le |\zeta|$. Poni $\zeta = \varphi_w(z)$. Allora $g(\zeta) = \varphi_{f(w)}(f(z))$, e la disuguaglianza diventa $|\varphi_{f(w)}(f(z))| \le |\varphi_w(z)|$, che è la prima parte dell'@eq:conf-schwarz-pick. Per la seconda parte usa $|g'(0)| \le 1$ e la regola della catena con l'@eq:conf-phi-derivative:
$$ g'(0) = \varphi_{f(w)}'(f(w)) \, f'(w) \, \varphi_{-w}'(0) = \frac{f'(w) (1 - |w|^2)}{1 - |f(w)|^2} . $$
Nel caso di uguaglianza $g$ è una rotazione per il lemma di Schwarz, quindi $f = \varphi_{-f(w)} \circ g \circ \varphi_w$ è un automorfismo.
:::

::: lean thm:conf-schwarz-pick
:::

Il **lemma di Schwarz-Pick** afferma che la quantità $\rho(z, w) = \big| \frac{z - w}{1 - \bar w z} \big|$ non cresce per le applicazioni olomorfe del disco in sé, e che gli automorfismi la conservano. La seconda forma misura lunghezze: una curva piccola in $z$ di lunghezza euclidea $\ell$ ha la «lunghezza» $\frac{2 \ell}{1 - |z|^2}$, e le applicazioni olomorfe non la aumentano. Il fattore $2$ è una convenzione che rende la curvatura della geometria pari a $-1$.

## La distanza iperbolica

::: definition def:conf-hyperbolic-distance (Distanza iperbolica)
La **distanza iperbolica** su $\mathbb{D}$ è
$$ d(z, w) = \log \frac{1 + \rho(z, w)}{1 - \rho(z, w)} = 2 \operatorname{artanh} \rho(z, w) , \qquad \rho(z, w) = \left| \frac{z - w}{1 - \bar w z} \right| . $$ {#eq:conf-hyperbolic-distance}
:::

::: lean def:conf-hyperbolic-distance
:::

Per $0 \le r < 1$ si ottiene $d(0, r) = \log \frac{1 + r}{1 - r}$, che tende a $\infty$ per $r \to 1$. Quindi la circonferenza unitaria è infinitamente lontana da ogni punto del disco. Lo stesso numero è l'integrale $\int_0^r \frac{2 \, dt}{1 - t^2}$, la lunghezza iperbolica del segmento $[0, r]$. Si può dimostrare che $d(z, w)$ è la minima lunghezza iperbolica $\int_\gamma \frac{2 |dz|}{1 - |z|^2}$ tra le curve da $z$ a $w$, e che $d$ è una [[metric|metrica]] su $\mathbb{D}$. Usiamo questi fatti senza dimostrazione.

::: corollary cor:conf-hyperbolic-contraction (Le applicazioni olomorfe non aumentano le distanze)
Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa. Allora $d(f(z), f(w)) \le d(z, w)$ per ogni $z, w \in \mathbb{D}$. Gli automorfismi di $\mathbb{D}$ conservano $d$, quindi sono isometrie di $(\mathbb{D}, d)$.
:::

::: proof
La funzione $t \mapsto 2 \operatorname{artanh} t$ cresce su $[0, 1)$, quindi la prima affermazione è il @thm:conf-schwarz-pick. Né un automorfismo $f$ né la sua inversa aumentano $d$, quindi $f$ conserva $d$.
:::

::: lean cor:conf-hyperbolic-contraction
:::

Con questa distanza il disco diventa un modello del piano iperbolico della geometria non euclidea. Le geodetiche sono i diametri e gli archi di circonferenza che incontrano la circonferenza unitaria ad angolo retto, come le immagini dei raggi nella @fig:conf-disc-automorphism. G2 tratta questa geometria, e qui usiamo solo la distanza.

::: check chk:conf-schwarz
1. Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa con $f(0) = 0$ e $f(\frac12) = \frac12$. Trova $f$.
2. Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa con $f(0) = \frac12$. Quanto può essere grande $|f'(0)|$?
3. Calcola $d(0, \frac12)$ e $d(\frac12, -\frac12)$.
:::
