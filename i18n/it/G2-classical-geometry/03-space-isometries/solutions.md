---
title: Soluzioni
source: content/G2-classical-geometry/03-space-isometries/solutions.md
source_hash: "d42a4d23"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:isp-space
1. Prendi $P = (1, 1, 1)$ e $\mathbf{n} = (1, 1, 1)/\sqrt{3}$. Allora $\sigma(x, y, z) = (x, y, z) - \tfrac{2}{3}(x + y + z - 3)(1, 1, 1)$.
2. La sua matrice scambia due colonne di $I$, quindi il determinante è $-1$ ed è un'isometria opposta. Fissa ogni punto del piano $x = y$, quindi è la riflessione rispetto a quel piano.
3. $x \mapsto (2, 4, 6) - x$. È la rotazione di $\pi$ attorno alla retta per $C$ parallela all'asse $z$, seguita dalla riflessione rispetto al piano $z = 3$.
:::

::: answer chk:isp-rotations
1. La traccia è $1$, quindi $\cos\theta = 0$ e $\theta = \pi/2$. Il vettore della @prop:isp-trace-angle è $(0, 0, 2)$, quindi l'asse è l'asse $z$ e la rotazione è antioraria vista da $(0, 0, 1)$.
2. Allora $\cos\theta = -1$, quindi $\theta = \pi$ e la matrice è un mezzo giro. Il suo quadrato è $I$.
3. Un moto elicoidale. La sua matrice è la rotazione di $\pi/2$ attorno all'asse $z$, e la traslazione $(0, 0, 1)$ è lungo questo asse.
:::

::: answer chk:isp-platonic
1. $1/3 + 1/5 = 8/15 = 1/2 + 1/30$, quindi $E = 30$.
2. $\{3, 5\}$, l'icosaedro.
3. Con $p = 6$ la disuguaglianza $(p - 2)(q - 2) < 4$ dà $q < 3$. In termini di angoli, tre esagoni in un vertice riempiono già $2\pi$.
:::

::: answer chk:isp-solid-groups
1. $24$. Per la @prop:isp-dual-group l'ottaedro ha il gruppo di rotazioni del cubo, il gruppo ottaedrico $\mathcal{O} \cong S_4$.
2. Il suo ordine è $3$. Lo stabilizzatore di un vertice ha $12 / 4 = 3$ elementi per il @thm:act-orbit-stabilizer.
3. Un mezzo giro di $\mathcal{I}$ è una rotazione di ordine $2$, e nell'elenco della dimostrazione del @thm:isp-icosahedral ci sono solo i mezzi giri attorno agli assi per i punti medi di spigoli opposti. I $30$ spigoli danno $15$ assi di questo tipo.
:::

::: answer chk:isp-finite-subgroups
1. Il membro di sinistra è $2(1 - 1/12) = 11/6$, e quello destro è $1/2 + 2/3 + 2/3 = 11/6$.
2. Le orbite hanno $12$, $8$ e $6$ poli, quindi ce ne sono $26$.
3. $D_1$ ha l'identità e un mezzo giro. È un gruppo ciclico di ordine $2$, coniugato a $C_2$.
:::

::: answer chk:isp-finite-o3
1. $C_1 \times \{\pm I\}$.
2. Il gruppo di rotazioni del parallelepipedo è $D_2$, quindi il suo gruppo completo è $D_2 \times \{\pm I\}$, di ordine $8$.
3. Il centro di $\mathcal{I} \times \{\pm I\}$ contiene $-I$, e il centro di $S_5$ è banale.
:::

::: answer chk:isp-generate
1. La traccia è $-1$, quindi $c = -1$ e si applica il passo 3. La matrice $A + I$ è $\operatorname{diag}(0, 0, 2)$, con la colonna non nulla $(0, 0, 2)$. Quindi la rotazione è il mezzo giro attorno all'asse $z$.
2. Il gruppo ciclico $\{I, C, C^2\}$ di ordine $3$.
3. In un gruppo finito un generatore $s$ di ordine $k$ ha $s^{-1} = s^{k - 1}$, che è un prodotto di generatori.
:::

## Esercizi

::: solution exr:isp-permutation-axis
1. L'applicazione è $(x, y, z) \mapsto (y, z, x)$. La traccia è $0$, quindi $\theta = 2\pi/3$. Il vettore della @prop:isp-trace-angle è $(0 - 1, 0 - 1, 0 - 1) = (-1, -1, -1)$. Quindi l'asse è la retta per $(1, 1, 1)$, e l'applicazione è la rotazione di $2\pi/3$ attorno a $-(1, 1, 1)/\sqrt{3}$. È $C^2 = C^{-1}$.
2. Il determinante è $1$ e la traccia è $-1$, quindi l'applicazione è un mezzo giro. La matrice $A + I$ ha righe $(1, 1, 0)$, $(1, 1, 0)$, $(0, 0, 0)$, quindi l'asse è la retta per $(1, 1, 0)$.
:::

::: solution exr:isp-tetra-dual
La faccia opposta a $v_1$ ha vertici $v_2$, $v_3$, $v_4$, e il suo centro è $(v_2 + v_3 + v_4)/3 = -v_1/3$, poiché i quattro vertici hanno somma $0$. Allo stesso modo i centri sono $-v_i/3$ per $i = 1, \ldots, 4$. Quindi l'applicazione $x \mapsto -x/3$ manda il tetraedro sul nuovo: il fattore è $1/3$ e la matrice è la simmetria centrale $-I$. L'immagine di un tetraedro regolare tramite una similitudine è regolare.
:::

::: solution exr:isp-icosahedron-edges
Prendi $a = (0, 1, \varphi)$ e usa $\varphi^2 = \varphi + 1$. Le distanze al quadrato da $a$ sono $4$ verso $(0, -1, \varphi)$, $(\pm 1, \varphi, 0)$ e $(\pm\varphi, 0, 1)$; $4\varphi^2$ verso $(0, 1, -\varphi)$, $(\pm 1, -\varphi, 0)$ e $(\pm\varphi, 0, -1)$; e $4\varphi^2 + 4$ verso $(0, -1, -\varphi)$. La matrice $C$ e i cambi di segno mandano l'insieme dei vertici in sé e spostano $a$ in ogni vertice, quindi ogni vertice ha le stesse distanze. Gli spigoli uniscono i vertici a distanza $2$, quindi $E = 12 \cdot 5/2 = 30$. I cinque vicini di $a$ formano un ciclo con passi di lunghezza $2$, per esempio $(1, \varphi, 0)$ e $(\varphi, 0, 1)$, quindi cinque triangoli si incontrano in $a$. Ogni faccia è un triangolo e ogni spigolo appartiene a due facce, quindi $F = 2E/3 = 20$. Allora $V - E + F = 12 - 30 + 20 = 2$.
:::

::: solution exr:isp-two-reflections
Sia $\sigma_1(x, y, z) = (x, -y, z)$, la riflessione rispetto al piano $y = 0$, e $\sigma_2(x, y, z) = (y, x, z)$, la riflessione rispetto al piano $x = y$. I piani si incontrano lungo l'asse $z$ con angolo $\pi/4$, e $\sigma_2\sigma_1(x, y, z) = \sigma_2(x, -y, z) = (-y, x, z)$.

Siano $\sigma_3$ e $\sigma_4$ le riflessioni rispetto ai piani $z = 0$ e $z = 1$. Allora $\sigma_4\sigma_3(x, y, z) = (x, y, z + 2)$, quindi il moto elicoidale è $\sigma_4 \sigma_3 \sigma_2 \sigma_1$. Tre riflessioni danno un'isometria opposta, e il moto elicoidale è diretto. Due riflessioni danno una rotazione o una traslazione per la @prop:isp-two-reflections. Il moto elicoidale aumenta $z$ di $2$, quindi non fissa alcun punto, e non è una traslazione. Quindi quattro è il numero minimo.
:::

::: solution exr:isp-types
1. La matrice è $C$, la rotazione di $2\pi/3$ attorno a $(1, 1, 1)$, e $b = (1, 1, 1)$ è lungo l'asse. Quindi l'applicazione è un moto elicoidale con asse per $0$ e $(1, 1, 1)$, angolo $2\pi/3$ e traslazione $(1, 1, 1)$.
2. La matrice è $-I$, quindi l'applicazione è la simmetria centrale $x \mapsto 2c - x$ con $c = (1, 0, 0)$.
3. La riflessione rispetto al piano $z = 0$, seguita dalla traslazione di $(1, 0, 0)$ parallela a quel piano. È una glissoriflessione.
4. La rotazione di $\pi/2$ attorno all'asse $z$, seguita dalla riflessione rispetto al piano $z = 0$. È una rotoriflessione con centro $0$.
:::

::: solution exr:isp-prism
Metti il centro del parallelepipedo in $0$ e i suoi spigoli lunghi paralleli all'asse $z$. Una rotazione del parallelepipedo manda le due facce quadrate in sé o le scambia. Le rotazioni sono quelle di $0$, $\pi/2$, $\pi$, $3\pi/2$ attorno all'asse $z$ e quattro mezzi giri attorno a rette orizzontali. Due di queste rette passano per i centri di facce laterali opposte e due per i punti medi di spigoli verticali opposti. Questo è $D_4$ con $8$ elementi. La simmetria centrale $-I$ manda il parallelepipedo in sé, quindi il gruppo completo è $D_4 \times \{\pm I\}$ con $16$ elementi. Il primo è di tipo 1 nel @thm:isp-finite-o3 e il secondo di tipo 2.
:::

::: solution exr:isp-octahedral-classes
Per il @lem:isp-conjugate un coniugato di $R_{\mathbf{u}, \theta}$ è $R_{g\mathbf{u}, \theta}$. Il gruppo $\mathcal{O}$ manda il centro di ogni faccia, ogni vertice e ogni punto medio di spigolo in ogni altro della stessa specie, e manda $\mathbf{u}$ in $-\mathbf{u}$ in ogni caso. Quindi le classi sono $\{I\}$, i $3$ mezzi giri attorno agli assi delle facce e le $6$ rotazioni di $\pm\pi/2$ attorno agli assi delle facce. Le altre due sono le $8$ rotazioni di $\pm 2\pi/3$ attorno alle diagonali e i $6$ mezzi giri attorno agli assi degli spigoli. Un mezzo giro attorno a un asse di faccia e uno attorno a un asse di spigolo non sono coniugati, poiché $\mathcal{O}$ non manda un asse di faccia su un asse di spigolo. Sotto $\mathcal{O} \cong S_4$ queste classi sono l'identità, i $3$ prodotti di due trasposizioni, i $6$ cicli di lunghezza $4$, gli $8$ cicli di lunghezza $3$ e le $6$ trasposizioni. Per esempio, il mezzo giro attorno all'asse di spigolo per $(1, -1, 0)$ scambia le diagonali per $v_2$ e $v_3$ e fissa le altre due.
:::

::: solution exr:isp-rodrigues-111
Sia $N$ la matrice con righe $(0, -1, 1)$, $(1, 0, -1)$, $(-1, 1, 0)$, e $J$ la matrice con tutti gli elementi uguali a $1$. Allora $K = N/\sqrt{3}$ e $K^2 = \mathbf{u}\mathbf{u}^{\mathsf{T}} - I = J/3 - I$. Con $\sin\theta = \sqrt{3}/2$ e $1 - \cos\theta = 3/2$,
$$R = I + \tfrac{1}{2} N + \tfrac{3}{2}\Bigl(\tfrac{1}{3} J - I\Bigr) = \tfrac{1}{2}(J + N - I).$$
Le righe sono $(0, 0, 1)$, $(1, 0, 0)$, $(0, 1, 0)$, quindi $R = C$. La rotazione di $-2\pi/3$ è $C^{-1} = C^2 = C^{\mathsf{T}}$.
:::

::: solution exr:isp-cube-48
Una simmetria del cubo fissa il centro $0$, quindi il gruppo $G$ è un sottogruppo di $O(3)$ con $H = G \cap SO(3) = \mathcal{O}$. La simmetria centrale $-I$ manda $(\pm 1, \pm 1, \pm 1)$ in sé. Per il @thm:isp-finite-o3, $G = \mathcal{O} \cup (-\mathcal{O}) \cong \mathcal{O} \times \{\pm I\}$, con $48$ elementi. Gli elementi opposti sono $-g$ per $g$ in $\mathcal{O}$. Se $g$ è un mezzo giro, $-g$ è la riflessione rispetto al piano perpendicolare al suo asse. Questo dà $3 + 6 = 9$ riflessioni, rispetto ai piani $x = 0$, $y = 0$, $z = 0$ e $x = \pm y$, $y = \pm z$, $x = \pm z$. Gli altri $15$ elementi opposti sono rotoriflessioni: $-I$, i $6$ elementi $-g$ per i quarti di giro $g$, e gli $8$ elementi $-g$ per le rotazioni di ordine $3$.
:::

::: hint exr:isp-euler-eigen
Se $A\mathbf{z} = \lambda\mathbf{z}$ con un vettore complesso $\mathbf{z} \ne 0$, allora $|\lambda|^2\, \overline{\mathbf{z}}^{\mathsf{T}}\mathbf{z} = \overline{(A\mathbf{z})}^{\mathsf{T}} A\mathbf{z} = \overline{\mathbf{z}}^{\mathsf{T}} \mathbf{z}$, quindi $|\lambda| = 1$. Un polinomio reale di terzo grado ha una radice reale, e le radici non reali vengono a coppie $\mu$, $\overline{\mu}$. Il prodotto degli autovalori è $\det A = 1$ per il @thm:trace-det-eigenvalues. Se le radici sono $\lambda$, $\mu$, $\overline{\mu}$, allora $\lambda |\mu|^2 = \lambda = 1$. Se tutte e tre sono reali, sono $\pm 1$ con prodotto $1$, quindi almeno una è $1$.
:::

::: hint exr:isp-five-solids-unique
In un vertice $v$, i $q$ spigoli hanno lunghezza $1$, spigoli consecutivi formano l'angolo $(1 - 2/p)\pi$, e gli angoli diedri sono uguali. Dimostra che questi dati fissano i $q$ spigoli e le $q$ facce in $v$ a meno di un'isometria. Sia $f$ l'isometria che manda questa stella del primo solido sulla stella di un vertice del secondo. Se $f$ manda una faccia $F$ su una faccia, allora manda ogni faccia adiacente a $F$ su una faccia, poiché l'angolo diedro e la faccia sono fissati. Le facce sono connesse tramite gli spigoli, quindi $f$ manda ogni faccia su una faccia.
:::

::: hint exr:isp-pole-icosahedron
Sia $r$ una rotazione di ordine $5$ attorno a $p$. I punti diversi da $\pm p$ hanno orbite di dimensione $5$ sotto $\langle r \rangle$, e $12 = 1 + 1 + 5 + 5$. Quindi $-p$ è in $\Omega$, e gli altri dieci punti formano due pentagoni regolari nei piani $x \cdot p = h_1$ e $x \cdot p = h_2$. Poiché $-\Omega = \Omega$, si ha $h_2 = -h_1$. Sia $h = h_1 > 0$. Ogni punto di $\Omega$ ha le stesse distanze dagli altri, poiché $G$ lo manda in ogni altro punto. Confronta i cinque vicini più prossimi di $p$ con quelli di un punto del pentagono superiore, e dimostra che $h = 1/\sqrt{5}$ e che i due pentagoni sono ruotati di $\pi/5$ l'uno rispetto all'altro. L'icosaedro con un vertice in $p$ ha questa forma.
:::

::: hint exr:isp-trace-class
La traccia fissa l'angolo $\theta$ in $[0, \pi]$ per la @prop:isp-trace-angle. Per due rotazioni $R_{\mathbf{u}, \theta}$ e $R_{\mathbf{u}', \theta}$, scegli $g$ in $SO(3)$ con $g\mathbf{u} = \mathbf{u}'$ e usa il @lem:isp-conjugate. In $\mathcal{O}$, un mezzo giro attorno a un asse di faccia e uno attorno a un asse di spigolo hanno entrambi traccia $-1$ ma non sono coniugati. In $\mathcal{I}$ la traccia determina la classe, secondo la tabella della @sec:isp-generate.
:::

::: hint exr:isp-full-groups
`Generate` richiede solo un gruppo finito, quindi funziona anche per matrici in $O(3)$. Aggiungi $-I$, scritto con `Ints`, ai generatori della @sec:isp-generate. Un elemento opposto con traccia $1$ ha autovalori $-1$, $1$, $1$, quindi è una riflessione, e una colonna non nulla di $I - A$ è normale al suo specchio. I $15$ specchi di $\mathcal{I} \times \{\pm I\}$ sono perpendicolari ai $15$ assi dei mezzi giri.
:::

::: hint exr:isp-euler-sphere
Se $A = B$, il diametro per $A$ resta fisso. Altrimenti il piano che divide a metà la corda $AB$ e il piano che divide a metà $BC$ passano per il centro $O$. Se sono diversi, si incontrano in un diametro. Sia $P$ un estremo di esso, quindi $|PA| = |PB| = |PC|$. L'immagine di $P$ ha le distanze $|PA|$ da $B$ e $|PB|$ da $C$, come $P$. Due punti della sfera hanno queste distanze, e sono simmetrici rispetto al piano $OBC$. Un moto conserva l'orientamento del triangolo $PAB$, quindi l'immagine è $P$. Tratta a parte il caso di piani coincidenti.
:::

::: hint exr:isp-klein-vertices
Metti un vertice in $(0, 0, 1)$. I cinque vicini si trovano all'altezza $1/\sqrt{5}$, e i cinque successivi all'altezza $-1/\sqrt{5}$, ruotati di $\pi/5$. La proiezione stereografica da $(0, 0, 1)$ manda un punto all'altezza $h$ e longitudine $\alpha$ in $\sqrt{(1 + h)/(1 - h)}\, e^{i\alpha}$. I due raggi sono $\varphi$ e $1/\varphi$. Ora usa $\varepsilon + \varepsilon^4 = 2\cos(2\pi/5) = 1/\varphi$ e $\varepsilon^2 + \varepsilon^3 = 2\cos(4\pi/5) = -\varphi$.
:::

::: hint exr:isp-dihedral-angle
Prendi spigoli di lunghezza $1$. Siano $w_1, \ldots, w_q$ i vicini di un vertice $v$ in ordine ciclico. Due vicini consecutivi stanno su una faccia, alla distanza $2\cos(\pi/p)$, quindi formano un $q$-gono regolare con questo lato. Considera lo spigolo $v w_2$ e le facce per $w_1$ e $w_3$. Le perpendicolari da $w_1$ e $w_3$ alla retta $v w_2$ hanno lo stesso piede e lunghezza $\sin(2\pi/p)$, e formano l'angolo $\delta$. Quindi $|w_1 w_3| = 2\sin(2\pi/p)\sin(\delta/2)$. Una diagonale del $q$-gono dà $|w_1 w_3| = 4\cos(\pi/p)\cos(\pi/q)$. Gli angoli sono circa $70.53^\circ$, $90^\circ$, $109.47^\circ$, $116.57^\circ$ e $138.19^\circ$ per $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ e $\{3, 5\}$.
:::
