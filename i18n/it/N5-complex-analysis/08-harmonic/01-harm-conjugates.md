---
title: I coniugati armonici
source: content/N5-complex-analysis/08-harmonic/01-harm-conjugates.md
source_hash: "26f81fab"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^2$ una funzione $u$ di classe $C^2$ su un insieme aperto $U \subseteq \mathbb{R}^2$ è armonica quando $\Delta u = u_{xx} + u_{yy} = 0$ (@def:harmonic). Identifichiamo $\mathbb{R}^2$ con $\mathbb{C}$ e scriviamo $u(z) = u(x, y)$ per $z = x + iy$. In questo capitolo le funzioni armoniche sono a valori reali.

Il Capitolo 1 ha trovato le funzioni armoniche tra le parti delle funzioni olomorfe (@cor:hol-harmonic-parts). Ora rovesciamo la domanda: quali funzioni armoniche sono parti reali?

## Le parti reali sono armoniche

::: definition def:harm-conjugate (Coniugato armonico)
Sia $u$ armonica su un insieme aperto $U$. Una funzione armonica $v$ su $U$ è un **coniugato armonico** di $u$ quando $u + iv$ è olomorfa su $U$.
:::

::: lean def:harm-conjugate
:::

Per le equazioni di Cauchy-Riemann, $v$ è un coniugato armonico di $u$ esattamente quando $u_x = v_y$ e $u_y = -v_x$ su $U$.

::: theorem thm:harm-real-part (Parti reale e immaginaria)
Sia $f = u + iv$ olomorfa su un insieme aperto $U$. Allora $u$ e $v$ sono armoniche su $U$, $v$ è un coniugato armonico di $u$ e $-u$ è un coniugato armonico di $v$.
:::

::: proof
Per il @thm:cif-analytic, $f$ ha derivate di ogni ordine, quindi $u$ e $v$ sono di classe $C^\infty$. Allora il @cor:hol-harmonic-parts mostra che sono armoniche. La funzione $-if = v - iu$ è olomorfa, quindi $-u$ è un coniugato armonico di $v$.
:::

::: lean thm:harm-real-part
:::

Un coniugato armonico su una regione è unico a meno di una costante additiva. Se $v_1$ e $v_2$ sono coniugati armonici di $u$, allora $(u + iv_1) - (u + iv_2) = i(v_1 - v_2)$ è olomorfa con parte reale $0$, quindi è costante per la @prop:hol-modulus-constant.

Le curve di livello della parte reale e della parte immaginaria di una funzione olomorfa si incontrano ad angolo retto. Le equazioni di Cauchy-Riemann danno $\nabla u \cdot \nabla v = u_x v_x + u_y v_y = -u_x u_y + u_y u_x = 0$. Quindi dove $f' \ne 0$, le curve di livello di $u$ attraversano ad angolo retto quelle di $v$.

## L'esistenza su regioni semplicemente connesse

::: theorem thm:harm-conjugate-exists (Esistenza di un coniugato armonico)
Sia $U$ una regione semplicemente connessa e $u$ armonica su $U$. Allora $u$ ha un coniugato armonico su $U$. Quindi $u = \operatorname{Re} f$ per una funzione olomorfa $f$ su $U$, e $f$ è unica a meno di una costante immaginaria additiva.
:::

::: proof
Poni $g = u_x - i u_y$. La sua parte reale $u_x$ e la sua parte immaginaria $-u_y$ hanno derivate parziali continue e soddisfano le equazioni di Cauchy-Riemann:
$$ (u_x)_x = u_{xx} = -u_{yy} = (-u_y)_y , \qquad (u_x)_y = u_{xy} = u_{yx} = -(-u_y)_x . $$
Per il @thm:hol-cr-sufficient, $g$ è olomorfa su $U$. Per il @thm:cint-simply-connected, $g$ ha una primitiva $F = U_1 + iV_1$ su $U$. Le equazioni di Cauchy-Riemann per $F$ danno $F' = \partial_x U_1 - i \, \partial_y U_1$. Da $F' = g$ si ottiene $\nabla U_1 = \nabla u$, quindi $U_1 - u$ è una costante $c$ sulla regione $U$. Allora $f = F - c$ è olomorfa con $\operatorname{Re} f = u$, e $v = \operatorname{Im} f$ è un coniugato armonico.
:::

::: lean thm:harm-conjugate-exists
:::

La dimostrazione è una ricetta. La derivata della $f$ cercata è $u_x - iu_y$, e $f$ è una sua primitiva. Nell'@ex:hol-find-conjugate abbiamo trovato la stessa primitiva integrando in $x$ e in $y$.

Un disco è stellato, quindi il teorema si applica su ogni disco. Ogni funzione armonica è quindi la parte reale di una funzione olomorfa vicino a ogni punto. Con il @thm:cif-analytic questo dà un fatto che la definizione non lascia vedere: ogni funzione armonica è di classe $C^\infty$.

::: example ex:harm-conjugate-polynomial (Un polinomio di terzo grado)
Sia $u = x^3 - 3xy^2$, quindi $\Delta u = 6x - 6x = 0$. Allora $g = u_x - iu_y = 3x^2 - 3y^2 + 6ixy = 3z^2$, una primitiva è $z^3$, e $v = 3x^2 y - y^3$. Infatti $z^3 = (x^3 - 3xy^2) + i(3x^2 y - y^3)$.
:::

## Il logaritmo del modulo

L'ipotesi su $U$ è necessaria. La funzione $u = \log |z| = \frac{1}{2} \log(x^2 + y^2)$ è armonica su $\mathbb{C} \setminus \{0\}$. È la parte reale del logaritmo principale sul piano tagliato (@def:cps-principal-log). Ma non ha un coniugato armonico sull'intero piano privato dell'origine.

::: example ex:harm-log-modulus (Nessun coniugato per $\log |z|$)
Supponi che $v$ sia un coniugato armonico di $\log |z|$ su $\mathbb{C} \setminus \{0\}$ e poni $f = \log |z| + iv$. Come nella dimostrazione precedente,
$$ f'(z) = u_x - iu_y = \frac{x - iy}{x^2 + y^2} = \frac{\bar z}{|z|^2} = \frac{1}{z} . $$
Quindi $f$ è una primitiva di $1/z$ sul piano privato dell'origine, e $\oint_{|z| = 1} dz/z = 0$. Ma questo integrale vale $2\pi i$ per la @prop:cint-circle-powers. Quindi un $v$ di questo tipo non esiste.
:::

Su ogni piano tagliato la funzione $\arg z$, con una scelta continua dell'argomento, è un coniugato armonico di $\log |z|$. Attorno all'origine $\arg z$ cresce di $2\pi$, e nessuna scelta continua esiste sull'intero piano privato dell'origine. La @fig:harm-conjugate mostra le curve di livello di entrambe le funzioni.

::: figure fig:harm-conjugate {fig=n5-harm-conjugate width=0.45}
Le curve di livello di $\log |z|$, le circonferenze $|z| = 0.5, 1, 1.5, 2$, e di $\arg z$, le semirette con angoli $k\pi/6$. Si incontrano ad angolo retto. Sul piano tagliato senza l'asse reale negativo, disegnato tratteggiato, $\operatorname{Arg} z$ è un coniugato armonico di $\log |z|$. Attraverso il taglio salta di $2\pi$.
:::

Un coniugato può esistere su una regione non semplicemente connessa. Su $\mathbb{C} \setminus \{0\}$ la funzione $u = x/(x^2 + y^2) = \operatorname{Re}(1/z)$ ha il coniugato $-y/(x^2 + y^2)$. Il teorema dà una condizione sufficiente, non necessaria.

::: check chk:harm-conjugates
1. Trova un coniugato armonico di $u = e^x \cos y$ su $\mathbb{C}$.
2. È $u = x^2 + y^2$ la parte reale di una funzione olomorfa su un disco?
3. Dimostra che $\log |z - 1| - \log |z + 1|$ ha un coniugato armonico sul piano privato del segmento $[-1, 1]$ dell'asse reale. Suggerimento: dove $(z - 1)/(z + 1)$ prende valori in $(-\infty, 0]$?
:::
