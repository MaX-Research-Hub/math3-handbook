---
title: Applicazioni conformi ed equiareali
source: content/G3-curves-and-surfaces/04-first-fundamental-form/05-ffm-conformal.md
source_hash: "7ee26042"
translator: agent
reviewed_by: ""
---

Una carta della Terra su un foglio piano non può conservare tutte le lunghezze, come dimostra il Capitolo 7. Può conservare gli angoli, e allora le forme delle piccole figure sono giuste. Può conservare le aree, e allora le dimensioni dei paesi sono giuste. Questa sezione studia tutti e due i tipi di applicazioni e mostra che un'applicazione con tutte e due le proprietà conserva le lunghezze.

## Applicazioni conformi

::: definition def:ffm-conformal (Applicazione conforme)
Sia $V \subseteq S$ aperto. Un diffeomorfismo locale $\boldsymbol{\varphi} \colon V \to \bar S$ è **conforme** se esiste una funzione liscia $\lambda > 0$ su $V$ tale che
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \lambda(\mathbf{p})^2 \, \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-conformal}
per ogni $\mathbf{p} \in V$ e $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$. Il numero $\lambda(\mathbf{p})$ è il [fattore di scala]{.idx} in $\mathbf{p}$.
:::

::: lean def:ffm-conformal
:::

In ogni punto un'applicazione conforme dilata tutti i vettori tangenti dello stesso fattore $\lambda$. Il fattore $\lambda^2$ si semplifica nell'@eq:ffm-angle, quindi un'applicazione conforme conserva gli angoli delle curve. Viceversa, un'applicazione lineare tra piani che conserva tutti gli angoli è un multiplo di un'isometria lineare (@exr:ffm-angle-linear). Quindi le applicazioni conformi sono i diffeomorfismi locali che conservano gli angoli. Un'isometria locale è conforme con $\lambda = 1$.

::: theorem thm:ffm-conformal-criterion (Applicazioni conformi in carte)
Siano $\mathbf{x} \colon U \to S$ e $\bar{\mathbf{x}} \colon U \to \bar S$ parametrizzazioni, e sia $\mu > 0$ una funzione liscia su $U$ tale che
$$ \bar E = \mu^2 E , \qquad \bar F = \mu^2 F , \qquad \bar G = \mu^2 G . $$
Allora $\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ è conforme con $\lambda = \mu \circ \mathbf{x}^{-1}$.
:::

::: proof
La dimostrazione del @thm:ffm-isometry-criterion dà $\lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = \mu^2 \lVert \mathbf{w} \rVert^2$ per $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$. L'identità di polarizzazione la trasforma nell'@eq:ffm-conformal.
:::

## Proiezioni stereografica e di Mercatore

::: proposition prop:ffm-stereographic-conformal (La proiezione stereografica è conforme)
La proiezione stereografica $\pi_{\mathbf{n}}$ dell'@eq:rsf-stereo è un'applicazione conforme di $S^2 \setminus \{ \mathbf{n} \}$ sul piano $z = 0$, con fattore di scala $\lambda(x, y, z) = 1/(1 - z)$.
:::

::: proof
Prendiamo la carta stereografica $\mathbf{x}$ dell'@eq:rsf-stereo-inverse e la carta $\bar{\mathbf{x}}(u, v) = (u, v, 0)$ del piano, tutte e due su $U = \mathbb{R}^2$. Allora $\bar{\mathbf{x}} \circ \mathbf{x}^{-1} = \pi_{\mathbf{n}}$. Con $r^2 = u^2 + v^2$, l'@eq:rsf-stereo-metric dà $E = G = 4/(1 + r^2)^2$ e $F = 0$, e $\bar E = \bar G = 1$, $\bar F = 0$. Quindi possiamo applicare il @thm:ffm-conformal-criterion con $\mu = (1 + r^2)/2$. Nel punto $\mathbf{x}(u, v)$ vale $1 - z = 2/(1 + r^2)$, quindi $\mu = 1/(1 - z)$.
:::

Il fattore di scala è $\frac12$ al polo sud e cresce indefinitamente vicino a $\mathbf{n}$. La proiezione stereografica trasforma anche le circonferenze sulla sfera in circonferenze o rette (@exr:ffm-stereo-circles). La @fig:ffm-stereographic-circles ne mostra alcune.

::: figure fig:ffm-stereographic-circles {fig=g3-ffm-stereographic-circles width=1.0}
A sinistra: tre circonferenze sulla sfera unitaria, una delle quali passa per il polo nord $\mathbf{n}$. A destra: le loro immagini con $\pi_{\mathbf{n}}$, due circonferenze e una retta, con l'equatore come circonferenza unitaria tratteggiata.
:::

L'altezza $\psi(\varphi) = \ln\tan(\pi/4 + \varphi/2)$ della @prop:ffm-loxodrome è un diffeomorfismo crescente di $(-\pi/2, \pi/2)$ su $\mathbb{R}$, con $\psi' = 1/\cos\varphi$. La **proiezione di Mercatore** è l'applicazione
$$ \mathbf{x}(\theta, \varphi) \mapsto (\theta, \ \psi(\varphi)) $$ {#eq:ffm-mercator}
della sfera meno il semimeridiano $C$ dell'@eq:rsf-spherical sulla striscia $0 < \theta < 2\pi$ del piano. I meridiani vanno in rette verticali e i paralleli in rette orizzontali. La @fig:ffm-opening mostra la griglia di meridiani e paralleli in tutte e due le immagini.

::: proposition prop:ffm-mercator (La proiezione di Mercatore è conforme)
La proiezione di Mercatore è conforme con fattore di scala $\lambda = 1/\cos\varphi$, e trasforma ogni lossodromia in una retta.
:::

::: proof
La carta $\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \psi(\varphi), 0)$ della striscia ha $\bar{\mathbf{x}}_\theta = \mathbf{e}_1$ e $\bar{\mathbf{x}}_\varphi = \mathbf{e}_2/\cos\varphi$. Quindi $\bar E = 1$, $\bar F = 0$ e $\bar G = 1/\cos^2\varphi$. Per l'@eq:ffm-sphere questi sono $\mu^2 E$, $\mu^2 F$ e $\mu^2 G$ con $\mu = 1/\cos\varphi$, e possiamo applicare il @thm:ffm-conformal-criterion. Per l'@eq:ffm-loxodrome una lossodromia soddisfa $\theta = \theta_0 \pm \tan\beta\,\psi(\varphi)$, quindi la sua immagine è un pezzo della retta $X = \theta_0 \pm Y\tan\beta$ nelle coordinate $(X, Y)$ del piano.
:::

Un navigante che traccia una retta sulla carta di Mercatore dal porto alla destinazione e ne legge l'angolo con la verticale ottiene la rotta da seguire con la bussola. Per questo la carta del 1569 divenne la carta dei navigatori. Il prezzo è il fattore di scala $1/\cos\varphi$: alla latitudine $60^\circ$ le lunghezze sono raddoppiate e le aree moltiplicate per $4$. L'@exr:ffm-mercator-formulas calcola altri valori di questi numeri.

## Applicazioni equiareali

::: definition def:ffm-equiareal (Applicazione equiareale)
Sia $V \subseteq S$ aperto. Un diffeomorfismo locale $\boldsymbol{\varphi} \colon V \to \bar S$ è **equiareale** se $A(\boldsymbol{\varphi}(R)) = A(R)$ per ogni regione $R$ come nella @def:ffm-area che è contenuta in un insieme aperto su cui $\boldsymbol{\varphi}$ è iniettiva.
:::

::: lean def:ffm-equiareal
:::

Con le carte $\mathbf{x}$ e $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$, l'applicazione è equiareale esattamente quando
$$ \bar E \bar G - \bar F^2 = EG - F^2 \quad \text{su } U . $$ {#eq:ffm-equiareal}
Se questo vale, l'@eq:ffm-area dà la stessa area per $R = \mathbf{x}(Q)$ e per $\boldsymbol{\varphi}(R) = \bar{\mathbf{x}}(Q)$. Se non vale in un punto, le due funzioni integrande, che sono continue, sono diverse su un quadratino $Q$ intorno al punto, e quindi sono diverse anche le aree.

::: theorem thm:ffm-archimedes (La proiezione di Archimede conserva l'area)
Sia $Z = \{ x^2 + y^2 = 1, \ \lvert z \rvert < 1 \}$ il cilindro aperto attorno alla sfera unitaria. L'applicazione
$$ \boldsymbol{\varphi}(x, y, z) = \Big( \frac{x}{\sqrt{x^2 + y^2}}, \ \frac{y}{\sqrt{x^2 + y^2}}, \ z \Big) $$
della sfera meno i due poli su $Z$ è equiareale. Non è conforme.
:::

::: proof
L'applicazione sposta ogni punto orizzontalmente allontanandosi dall'asse $z$ fino a $Z$. Con la carta dell'@eq:rsf-spherical, $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ è $\bar{\mathbf{x}}(\theta, \varphi) = (\cos\theta, \sin\theta, \sin\varphi)$. Le sue derivate sono $(-\sin\theta, \cos\theta, 0)$ e $(0, 0, \cos\varphi)$, quindi $\bar E = 1$, $\bar F = 0$ e $\bar G = \cos^2\varphi$. Per l'@eq:ffm-sphere tutte e due le carte hanno $EG - F^2 = \cos^2\varphi$, e l'@eq:ffm-equiareal vale. Una seconda carta dello stesso tipo copre il semimeridiano $C$. L'applicazione non è conforme, poiché $\bar E / E = 1/\cos^2\varphi$ e $\bar G / G = \cos^2\varphi$ sono diversi fuori dall'equatore.
:::

I paralleli si allungano del fattore $1/\cos\varphi$ e i meridiani si accorciano del fattore $\cos\varphi$, e i due effetti si compensano. La @fig:ffm-archimedes mostra una zona della sfera e la sua immagine. La zona compresa tra le altezze $z_0 < z_1$ va in una striscia del cilindro di altezza $z_1 - z_0$ e area $2\pi (z_1 - z_0)$. Questo dimostra la regola dell'@ex:ffm-cap, e con $z_0 = -1$ e $z_1 = 1$ dà $4\pi$ per l'intera sfera. Archimede dimostrò tutti e due i fatti in *Sulla sfera e il cilindro*. Srotolata sul piano con la @sec:ffm-isometries, l'applicazione diventa la carta equiareale del mondo di Lambert (@exr:ffm-lambert).

::: figure fig:ffm-archimedes {fig=g3-ffm-archimedes width=0.7}
La sfera unitaria inscritta nel cilindro $Z$. Ogni punto si sposta orizzontalmente allontanandosi dall'asse fino al cilindro. La zona ombreggiata della sfera e la striscia del cilindro alla stessa altezza hanno la stessa area.
:::

## Tutte e due insieme

::: theorem thm:ffm-conformal-equiareal (Applicazioni conformi ed equiareali)
Un'applicazione conforme ed equiareale è un'isometria locale.
:::

::: proof
Prendiamo le carte $\mathbf{x}$ e $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$. Per l'@eq:ffm-push e l'@eq:ffm-conformal, $\bar E = \mu^2 E$, $\bar F = \mu^2 F$ e $\bar G = \mu^2 G$ con $\mu = \lambda \circ \mathbf{x}$. Quindi $\bar E \bar G - \bar F^2 = \mu^4 (EG - F^2)$. Per l'@eq:ffm-equiareal questa è uguale a $EG - F^2$, che è positiva. Quindi $\mu^4 = 1$ e $\mu = 1$, e la tesi segue dal @thm:ffm-isometry-criterion.
:::

Quindi nessuna applicazione di un pezzo di sfera nel piano è insieme conforme ed equiareale, perché la sfera non è localmente isometrica al piano. Ogni carta della Terra sceglie a che cosa rinunciare.

::: check chk:ffm-conformal
1. Dimostra che l'applicazione $(u, v) \mapsto (2u, 2v)$ del piano è conforme ma non equiareale.
2. Calcola il fattore di scala della proiezione di Mercatore alla latitudine $45^\circ$ e il fattore con cui moltiplica le aree in quel punto.
:::
