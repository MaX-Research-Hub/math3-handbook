---
title: Sistemi rotanti
source: content/C8-classical-mechanics/02-lagrangian-mechanics/06-lagm-rotating.md
source_hash: "b196e416"
translator: agent
reviewed_by: ""
---

Le equazioni di Newton valgono nei sistemi inerziali, e il terreno sotto i tuoi piedi ruota. Nelle equazioni di Lagrange un sistema rotante è un cambio di coordinate che dipende dal tempo. Lo inseriamo in $L$ e ricaviamo le forze [@arnold1989, §27; @landau1976, §39].

## Le forze in un sistema rotante

Sia il versore $\mathbf{n}$ l'asse della rotazione e $\Omega$ la sua velocità angolare, e sia $\boldsymbol{\Omega} = \Omega\mathbf{n}$. Sia $A(t)$ la rotazione attorno a $\mathbf{n}$ dell'angolo $\Omega t$. Un punto con coordinate $\mathbf{y}$ nel sistema rotante si trova in $\mathbf{x} = A(t)\mathbf{y}$ nel sistema inerziale. Allora $A'(t)\mathbf{y} = A(t)(\boldsymbol{\Omega} \times \mathbf{y})$, quindi
$$ \mathbf{x}' = A(t)\bigl( \mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y} \bigr) . $$ {#eq:lagm-frame-velocity}

::: proposition prop:lagm-rotating-frame (Moto in un sistema rotante)
Sia un punto di massa $m$ con energia potenziale $U(\mathbf{y})$ che non dipende da $t$ nel sistema rotante. La sua lagrangiana nelle coordinate $\mathbf{y}$ è
$$ L(\mathbf{y}, \mathbf{v}) = \tfrac12 m\lvert\mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2 - U(\mathbf{y}) , $$ {#eq:lagm-frame-l}
e le equazioni di Lagrange sono
$$ m\mathbf{y}'' = -\nabla U - 2m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) . $$ {#eq:lagm-frame-equation}
:::

::: proof
La rotazione $A(t)$ conserva le lunghezze, quindi l'@eq:lagm-frame-velocity dà $T = \frac12 m\lvert\mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2$. Per la @prop:lagm-lagrange-equations con $\mathbf{X}(\mathbf{y}, t) = A(t)\mathbf{y}$, i moti sono le soluzioni delle equazioni di Lagrange dell'@eq:lagm-frame-l. Sia $\mathbf{u} = \mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}$. Allora $\partial L/\partial\mathbf{v} = m\mathbf{u}$. Per un vettore $\mathbf{h}$, la derivata di $\frac12\lvert\mathbf{u}\rvert^2$ in $\mathbf{y}$ lungo $\mathbf{h}$ è $\mathbf{u} \cdot (\boldsymbol{\Omega} \times \mathbf{h}) = -(\boldsymbol{\Omega} \times \mathbf{u}) \cdot \mathbf{h}$, quindi $\partial L/\partial\mathbf{y} = -m\,\boldsymbol{\Omega} \times \mathbf{u} - \nabla U$. Le equazioni di Lagrange sono
$$ m(\mathbf{y}'' + \boldsymbol{\Omega} \times \mathbf{y}') = -m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \nabla U , $$
che è l'@eq:lagm-frame-equation.
:::

::: lean prop:lagm-rotating-frame
:::

Il secondo termine a destra è la **forza di Coriolis** $-2m\,\boldsymbol{\Omega} \times \mathbf{y}'$ [@coriolis1835]. Agisce solo su un punto che si muove nel sistema rotante ed è ortogonale alla velocità, quindi non compie lavoro. Il terzo termine è la forza centrifuga. Punta in fuori rispetto all'asse, ha modulo $m\Omega^2$ volte la distanza dall'asse, ed è uguale a $\nabla\bigl( \frac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 \bigr)$. La funzione energia è
$$ E = \tfrac12 m\lvert\mathbf{y}'\rvert^2 + U(\mathbf{y}) - \tfrac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 , $$ {#eq:lagm-frame-energy}
Quindi la forza centrifuga ha un potenziale, mentre la forza di Coriolis non compare in $E$.

::: pitfall pit:lagm-coriolis (La forza di Coriolis è piccola su piccola scala)
Sulla Terra $\Omega = 7.292 \times 10^{-5}$ al secondo. Una palla a $30$ m/s subisce al massimo l'accelerazione $2\Omega v = 0.0044$ m/s$^2$, circa $1/2200$ di $g$. Una tempesta, che dura giorni, viene deviata da questa forza. L'acqua in un lavandino no.
:::

## La perlina sull'anello

Nel sistema dell'anello dell'@ex:lagm-hoop-equation, sulla perlina agiscono la gravità e la forza centrifuga. L'equazione @eq:lagm-hoop è il sistema conservativo $q'' = -V'(q)$ con
$$ V(q) = -\frac{g}{R}\cos q - \frac{\Omega^2}{2}\sin^2 q . $$ {#eq:lagm-hoop-potential}

::: proposition prop:lagm-hoop (Gli equilibri della perlina)
1. Se $\Omega^2 \le g/R$, gli equilibri in $(-\pi, \pi]$ sono $0$ e $\pi$. Il punto più basso $0$ è stabile, e $\pi$ è instabile.
2. Se $\Omega^2 > g/R$, ci sono due equilibri in più $\pm q_*$ con $\cos q_* = g/(R\Omega^2)$. Sono stabili, e $0$ e $\pi$ sono instabili. Le piccole oscillazioni attorno a $\pm q_*$ hanno pulsazione $\Omega\sin q_*$.
:::

::: lean prop:lagm-hoop
:::

Lo dimostri nell'@exr:lagm-hoop. Quindi il punto più basso perde la sua stabilità quando la velocità angolare supera $\sqrt{g/R}$, e due nuovi punti stabili lo sostituiscono. Questa è la [[pitchfork-bifurcation|biforcazione a forcone]] di N4 in un sistema meccanico. La @fig:lagm-hoop mostra gli equilibri per tutte le velocità angolari.

::: figure fig:lagm-hoop {fig=c8-lagm-hoop width=1.0}
(a) La perlina sull'anello all'equilibrio $q_*$, con la gravità e la forza centrifuga. La loro somma non ha componente lungo l'anello. (b) Gli equilibri in funzione di $\Omega^2R/g$. Le linee continue sono stabili e quelle tratteggiate instabili. I rami $\pm q_*$ nascono da $0$ a $\Omega^2 = g/R$.
:::

::: example ex:lagm-hoop-numbers (Un anello di 25 centimetri)
Per $R = 0.25$ m e $g = 9.81$ m/s$^2$ la velocità angolare critica è $\sqrt{g/R} = 6.264$ al secondo, cioè $59.8$ giri al minuto. Sotto tale valore la perlina sta ferma in fondo. A $\Omega^2 = 2g/R$, ovvero $84.6$ giri al minuto, $\cos q_* = \frac12$ e la perlina sta ferma a $60$ gradi. Per ogni velocità angolare $q_* < 90$ gradi: la perlina non sta mai ferma all'altezza del centro.
:::

## Il pendolo di Foucault

Nel 1851 Foucault dimostrò la rotazione della Terra con un pendolo [@foucault1851]. Considera un pendolo con un lungo filo di lunghezza $\ell$ alla latitudine $\beta$, con oscillazioni piccole. Sia $(y_1, y_2)$ la posizione orizzontale in un sistema di riferimento solidale con il suolo, con $y_1$ verso est e $y_2$ verso nord, e sia $\nu^2 = g/\ell$. Solo la componente verticale $\Omega\sin\beta$ di $\boldsymbol{\Omega}$ conta al primo ordine, e la forza centrifuga modifica solo il valore e la direzione di $g$. Così l'@eq:lagm-frame-equation diventa
$$ y_1'' = -\nu^2y_1 + 2\Omega\sin\beta \, y_2' , \qquad y_2'' = -\nu^2y_2 - 2\Omega\sin\beta \, y_1' . $$ {#eq:lagm-foucault}
Nell'@exr:lagm-foucault risolvi queste equazioni: la pallina oscilla in un piano, e il piano ruota con velocità angolare $-\Omega\sin\beta$. Il segno meno significa senso orario visto dall'alto nell'emisfero nord. A Parigi, $\beta = 48.85$ gradi, il piano ruota di $11.3$ gradi all'ora e un giro completo richiede $31.8$ ore. All'equatore non ruota. La @fig:lagm-foucault mostra la traiettoria con una rotazione molto più rapida del reale, così che tu possa vederla.

::: figure fig:lagm-foucault {fig=c8-lagm-foucault width=0.6}
Il pendolo di Foucault visto dall'alto, per $\nu = 1$ e $\Omega\sin\beta = 0.05$. La pallina parte da ferma dal punto. Ogni oscillazione devia verso destra, e la traiettoria è una rosetta con cuspidi sulla circonferenza di ampiezza.
:::

::: check chk:lagm-rotating
1. Un punto è fermo in un sistema inerziale. Descrivi il suo moto in un sistema rotante e verifica l'@eq:lagm-frame-equation con $U = 0$.
2. Un treno corre verso nord alla latitudine $\beta > 0$. Verso quale lato lo spinge la forza di Coriolis?
3. A quale latitudine il piano del pendolo di Foucault compie un giro in $48$ ore? Considera $24$ ore per un giro della Terra.
:::
