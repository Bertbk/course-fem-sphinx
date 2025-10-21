Espaces de Sobolev
==================

Espace :math:`\Lo`
------------------

Délimitons maintenant et avec plus de précisions les espaces fonctionnels auxquels :math:`u` et :math:`v` appartiennent. Pour pouvoir appliquer le Théorème de Lax Milgram, nous avons besoin d'espaces fonctionnels de Hilbert. D'autre part, comme :math:`u` est recherché sous la forme d'une solution faible, nous n'avons pas besoin d'imposer à :math:`u` d'être continu, ni même de posséder une valeur en chaque point de l'espace. C'est pour cela que nous travaillerons avec des fonctions de carré intégrable (au sens de Lebesgue) et l'espace :math:`\Lo` :


.. math::  \Lo = \enstq{f\colon \Omega\to\Rb}{\int_{\Omega}\abs{f}^2 < \infty}.

Rappelons que cet espace :math:`\Lo` est un espace de Hilbert lorsqu'il est muni du produit scalaire


.. math:: \PSL{f}{g} = \int_{\Omega} f(\xx)g(\xx)\diff \xx,

et de sa norme induite :

.. math:: \normL{f} = \left(\int_{\Omega} \abs{f(\xx)}^2\diff \xx\right)^{\frac{1}{2}}.

Il est important de remarquer qu'une fonction de :math:`\Lo` est définie **presque partout**. Autrement dit, deux fonctions :math:`f` et :math:`g` de :math:`\Lo` peuvent être *égales* tout en ayant des valeurs différentes sur un sous-ensemble :math:`\omega` de :math:`\Omega`, de mesure nulle. Une fonction de :math:`\Lo` désigne en réalité une *classe de fonctions*.


L'espace :math:`\Lo` est un "petit" espace de Hilbert qui contient :math:`\Cscr^1(\Omega)`. Nous nous rapprochons du but... Cependant les fonctions de :math:`\Lo` ne sont pas dérivables ! Elles ne sont donc pas utilisables en pratique dans les formulations faibles. C'est tout l'objet de la section suivante : proposer une nouvelle forme de dérivation *plus faible*, c'est-à-dire ici, qui ne requiert pas de continuité.


Dérivée faible
--------------

Introduisons l'espace :math:`\Cscr^{\infty}_c(\Omega)` des fonctions :math:`\Cscr^{\infty}` sur :math:`\Omega` à support compact dans :math:`\Omega` :

.. math:: \Cscr^{\infty}_c(\Omega) := \enstq{f\in \Cscr^{\infty}(\Omega)}{\supp(f) \text{ est compact dans } \Omega}.

.. prf:remark::

  - Ces fonctions (et toutes leurs dérivées) s'annulent nécesairement sur le bord de :math:`\Omega` (qui est ouvert)
  - Dans notre cas, :math:`\Omega\in\Rb^2` (ou même :math:`\Rb^3`), ce qui impliqué qu'un compact de :math:`\Omega` est donc un fermé borné
    - Un exemple d'une telle fonction est la fonction "blob" comme illustré par `l'article Wikipédia <https://fr.wikipedia.org/wiki/Fonction_C%E2%88%9E_%C3%A0_support_compact>`_

Nous rappelons/admettons le théorème de densité suivant.

.. _thm-densite:

.. prf:theorem:: Densité dans :math:`\Lo`

  L'ensemble :math:`\Cscr^{\infty}_c(\Omega)` est dense dans :math:`\Lo`.

Autrement dit, pour tout élément :math:`f` de :math:`\Lo`, il existe une suite :math:`(f_n)_n` de fonctions de :math:`\Cscr^{\infty}_c(\Omega)` qui converge vers :math:`f` pour la norme de :math:`\Lo`. Ce théorème est extrêmement important : pour démontrer des propriétés de :math:`\Lo`, nous utiliserons des propriétés de :math:`\Cscr^{\infty}_c(\Omega)` et passerons à la limite dans :math:`\Lo`.

.. _corollary-f-zero:

.. prf:corollary::

  Soit :math:`f` une fonction de :math:`\Lo` telle que
  
  .. math::   \forall \phi \in \Cscr^{\infty}_c(\Omega),\qquad \int_{\Omega} f(\xx)\phi(\xx) \diff\xx= \PSL{f}{\phi} = 0,

  alors :math:`f(\xx)=0` presque partout dans :math:`\Omega`.

.. prf:proof::

  D'après le théorème :numref:`{number} <thm-densite>`, il existe une suite :math:`(f_n)_n` de :math:`\Cscr^{\infty}_c(\Omega)` qui converge vers :math:`f`. Nous avons alors
  
  .. math:: 0 = \lim_{n\to \infty}\int_{\Omega} f(\xx)f_n(\xx) \diff\xx= \int_{\Omega}\abs{f(\xx)}^2\diff\xx = \normL{f}^2,

  d'où :math:`f` est nulle "au sens de" :math:`\Lo`, c'est-à-dire que :math:`f(\xx)=0` presque partout.

Nous pouvons maintenant définir la dérivée faible.

.. prf:definition:: 

  Une fonction de :math:`\Lo` est dérivable au sens faible par rapport à la direction :math:`x_i` si et seulement si il existe un élément :math:`g_i` de :math:`\Lo` tel que
  
  .. math::   \forall \phi \in \Cscr^{\infty}_c(\Omega),\quad \int_{\Omega} f(\xx) \partial_{x_i} \phi(\xx)\diff\xx =- \int_{\Omega} g_i(\xx) \phi(\xx)\diff\xx.

  Nous notons alors :math:`g_i = \partial_{x_i}f =\partial_{_i}f`, qui est unique en vertu du Corollaire :numref:`{number} <corollary-f-zero>`.


Nous noterons maintenant :math:`\partial_{x_i} f \in \Lo` ou :math:`\partial_{i} f \in \Lo` pour signifier que :math:`f` est dérivable au sens faible par rapport à :math:`x_i`. De la même manière, nous pouvons définir le gradient faible :

.. prf:definition::

  Une fonction :math:`f\in \Lo` admet un gradient faible, noté :math:`\nabla f`, si et seulement si :math:`f` est dérivable au sens faible par rapport à toutes ses variables, et nous avons alors
  
  .. math:: \nabla f = \left(\partial_{x_1}f, \partial_{x_2}f, \ldots, \partial_{x_d}f\right)^T.
  
.. prf:proposition:: Unicité de la dérivée faible

  Si la dérivée faible dans la direction :math:`x_i` d'une fonction :math:`u\in\Lo` existe alors elle est unique.

.. prf:proof::

  Soit :math:`u\in\Lo` et supposons que :math:`u` admette deux dérivées faibles dans la direction :math:`x_i` : :math:`f_i` et :math:`g_i`, toutes deux dans :math:`\Lo`. Nous avons alors, par définition, les deux relations suivantes :

  .. math:: \forall \phi \in \Cscr^{\infty}_c(\Omega), -\int_{\Omega} u(\xx) \partial_{i} \phi(\xx) = \int_{\Omega} f_i(\xx) \phi(\xx)\diff\xx = \int_{\Omega} g_i(\xx) \phi(\xx)\diff\xx.

  Autrement dit, nous avons 

  .. math:: \forall \phi \in \Cscr^{\infty}_c(\Omega), \qquad \int_{\Omega} (f_i - g_i)(\xx) \phi(\xx)\diff\xx = 0,

  et le Corollaire :numref:`{number} <corollary-f-zero>` implique que :math:`f_i=g_i`.

Le lien entre *dérivée faible* et *dérivée forte* (ou *classique*) est maintenant présenté :

.. prf:proposition::

  Soit :math:`u\in\Cscr^1(\overline{\Omega})` tel que son gradient, au sens classique, :math:`\nabla u` soit dans :math:`\Cscr^0(\overline{\Omega})`, alors :math:`u` admet un gradient au sens faible :math:`\widetilde{\nabla} u` et l'on a :math:`\nabla u = \widetilde{\nabla} u`.


.. prf:proof::

  Il suffit de montrer ce résultat pour une direction uniquement, c'est-à-dire montrer que :math:`\widetilde{\partial_{i}}u = \partial_{i} u`, si :math:`\widetilde{\partial_{i}}` est la dérivée partielle au sens faible. Par intégration par partie, nous avons :

  .. math:: \forall \phi \in \Cscr^{\infty}_c(\Omega), \qquad \int_{\Omega} \partial_{i} u(\xx) \phi(\xx) \diff\xx= -\int_{\Omega} u(\xx) \partial_{i} \phi(\xx)\diff\xx + \int_{\partial\Omega} u(\xx) \phi(\xx) n_i(\xx) \diff s(\xx),

  où :math:`n_i` est la :math:`i^{\text{ème}}` composante du vecteur normale :math:`\nn`. Comme :math:`\phi` est à support compact dans :math:`\Omega`, nous savons que :math:`\phi` s'annule sur le bord de :math:`\Omega`. Il vient donc

  .. math:: \forall \phi \in \Cscr^{\infty}_c(\Omega), \qquad \int_{\Omega} \partial_{i} u(\xx) \phi(\xx) \diff\xx= -\int_{\Omega} u(\xx) \partial_{i} \phi(\xx)\diff\xx,

  Autrement dit :math:`u` admet une dérivée faible. Celle-ci étant unique, nous avons bien :math:`\partial_{i} u = \widetilde{\partial}_{i} u`.
  


.. prf:remark::
  
  Dans la suite, puisque nous ne travaillerons qu'avec des dérivées partielles faibles, nous **omettrons le tilde**.


Espace de Sobolev :math:`\Ho`
-----------------------------

Nous disposons maintenant des outils nécessaires pour introduire l'espace de Sobolev [#]_ :math:`H^1(\Omega)` des fonctions de carré intégrable et dérivables au sens faible dans chaque direction (:math:`d=2,3` est la dimension) :

.. math:: H^1(\Omega) = \enstq{u\in \Lo}{\nabla u \in (\Lo)^d}.

Nous munissons cet espace du produit scalaire suivant (pour :math:`u` et :math:`v` dans :math:`\Ho`)

.. math::  \PSH{u}{v} = \int_{\Omega} u(\xx)v(\xx) \;\diff\xx +\int_{\Omega} \nabla u(\xx) \cdot \nabla v(\xx) \;\diff\xx,

et de la norme induite, pour :math:`u\in\Ho` :

.. math:: \normH{u} =  \left(  \int_{\Omega} |u(\xx)|^2 \;\diff\xx +  \int_{\Omega} |\nabla u(\xx)|^2\;\diff\xx   \right)^{\frac{1}{2}}.


.. prf:remark::

  Nous pouvons montrer que c'est effectivement un produit scalaire avec les arguments similaires à ceux utilisés pour montrer que la "même" application est un produit scalaire sur :math:`\Cscr^1(\Omega)`.

.. prf:remark::
  
  Pour :math:`u` de :math:`\Ho`, nous avons clairement

  .. math::  
  
    \begin{aligned}
      \normH{u}^2 & = \normL{u}^2 + \sum_{i=1}^d\normL{\partial_{i} u}^2\\
        &= \normL{u}^2 + \normLd{\nabla u}^2,
    \end{aligned}

  et donc les inégalités suivantes :

  1. :math:`\normH{u} \geq \normL{u}`
  2. :math:`\normH{u}  \geq \normLd{\nabla u} = \left(\sum_{i=1}^d\normL{\partial_i u}^2\right)^{1/2}`
  3. :math:`\normH{u}   \geq \normL{\partial_i u} \qquad \forall i=1,2,\ldots, d`




Nous montrons maintenant que :math:`\Ho` muni de cette norme est complet.

.. prf:theorem:: Complétude de :math:`\Ho`

  L'espace :math:`H^1(\Omega)` est complet pour la norme :math:`\normH{\cdot}`.

.. prf:proof::
  
  Prenons une suite de Cauchy :math:`(u_n)_n` de :math:`H^1(\Omega)` et montrons qu'elle converge dans :math:`H^1(\Omega)`. Par définition de la suite de Cauchy, nous avons

  .. math:: \forall \varepsilon > 0,\exists N>0\text{ tel que }\forall n > N, \forall p>N, \quad \normH{u_n-u_p}\leq \varepsilon.

  Par ailleurs, pour :math:`n,p` de :math:`\Nb` l'inégalité suivante est vérifiée :

  .. math::  \normL{u_n - u_p}\leq \normH{u_n - u_p},

  ce qui fait de la suite :math:`(u_n)_n` une suite de Cauchy dans :math:`\Lo`, puisque :
  
  .. math::  \forall \varepsilon > 0,\exists N>0\text{ tel que }\forall n > N, \forall p>N, \quad \normL{u_n - u_p}\leq \normH{u_n-u_p}\leq \varepsilon.

  L'espace :math:`\Lo` étant complet, la suite :math:`(u_n)_n` converge dans :math:`\Lo` vers :math:`u\in \Lo`. Nous appliquons le même raisonnement aux dérivées partielles : pour :math:`i= 1,\ldots, d`, nous avons aussi

  .. math:: \normL{\partial_i u_n - \partial_i u_p}\leq \normH{u_n -  u_p}.

  Ainsi, pour tout :math:`i`, la suite :math:`(\partial_i u_n)_n` est aussi de Cauchy dans :math:`\Lo` et converge donc vers un élément :math:`f_i\in \Lo`. Il nous faut donc montrer que :math:`u` est dérivable (au sens faible) et que :math:`f_i = \partial_i u`. Remarquons pour cela que, par définition,

  .. math:: \forall \phi\in \Cscr^{\infty}_c(\Omega),\qquad \int_{\Omega}\partial_i u_n (\xx)\phi(\xx) \diff\xx= -\int_{\Omega} u_n(\xx) \partial_i \phi(\xx)\diff\xx. 

  En passant à la limite dans :math:`\Lo` dans cette expression, il vient que : 

  .. math:: \forall \phi\in \Cscr^{\infty}_c(\Omega),\qquad \int_{\Omega} f_i (\xx)\phi(\xx) \diff\xx= -\int_{\Omega} u(\xx) \partial_i \phi(\xx)\diff\xx. 

  Autrement dit, :math:`u` est dérivable par rapport à toutes ses variables et :math:`\partial_i u = f_i`, ce qui implique que :math:`u` est bien dans :math:`H^1(\Omega)`. Nous avons donc montré que la suite :math:`(u_n)_n` converge dans :math:`\Lo` vers un élément :math:`u` de :math:`\Ho`. Il nous reste à montrer que cette convergence est toujours valable pour la norme de :math:`\Ho`. Utilisons la remarque précédente pour décomposer la norme dans :math:`\Ho` :

  .. math:: \normH{u_n - u}^2 = \normL{u_n - u}^2 + \sum_{j=1}^d \normL{\partial_{j} u_n - \partial_{j} u}^2 \to 0 (n \to +\infty).

  La suite de Cauchy :math:`(u_n)_n` est donc convergente dans :math:`H^1(\Omega)`, ce dernier est donc complet.


Nous en déduisons le corollaire suivant:

.. prf:corollary::
  
  :math:`H^1(\Omega)` est un espace de Hilbert pour le produit scalaire :math:`\PSH{\cdot}{\cdot}`.

Nous avons également le résultat de densité suivant

.. prf:proposition:: Admis
  
  L'espace :math:`\Cscr^{\infty}_c(\Omega)` est dense dans :math:`H^1(\Omega)` pour la norme :math:`\normH{\cdot}`.

En particulier, l'espace :math:`\Cscr^{1}(\Omega)`, qui contient :math:`\Cscr^{\infty}_c(\Omega)`, est dense dans :math:`H^1(\Omega)` pour la norme :math:`\normH{\cdot}`. Ce résultat nous dit que :math:`H^1(\Omega)` est le "plus petit" espace complet contenant :math:`\Cscr^{1}(\Omega)` : c'est ce que nous cherchions !


.. prf:remark::
    
  Les espaces de Sobolev sont aussi appelés espace d'énergie : les quantités qui le composent sont *d'énergie finie* et ont plus de liberté que les fonctions continues, elles peuvent par exemple (et sous conditions) être singulière en certains points, comme l'énergie.


.. prf:remark::

  Si vous n'aviez encore jamais rencontré ces espace de Sobolev, comme :math:`\Ho`, il doivent vous sembler contradictoires avec tout ce que vous avez appris jusque là, notamment par la présence de la dérivée :math:`\partial_{x_i}f \in\Lo`. Une fonction de :math:`\Lo` n'est déjà pas forcément continue ni même définie en tout point, alors comment peut-elle être dérivable ?  Prendre la restriction d'une fonction :math:`\Ho` sur :math:`\GammaD`, une partie du bord, n'a pas non plus de sens *à ce niveau de lecture du cours*. En effet, nous savons qu'un élément de :math:`\Lo` est en fait une classe de fonction et en prendre sa valeur sur un point une une ligne n'a pas de sens a priori. Nous verrons cela dans la section sur :ref:`les Conditions de Neumann <sec-neumann-heterogene>`

  Mathématiquement, nous savons maintenant que la dérivée qui apparait ici n'est pas la dérivée *au sens classique* mais *au sens faible*. Cependant, si les dérivées au sens classique et au sens faible existent, alors elles sont identiques. De plus et en pratique, toutes les fonctions que nous verrons seront (très) régulières c'est pourquoi, pour le moment et si vous n'avez pas encore bien assimilé le concept, vous pouvez faire "comme si" ce sont des dérivées classiques et accepter que les espace :math:`\Lo` et :math:`\Ho` "ressemblent" aux espaces :math:`\Cscr^0(\overline{\Omega})` et :math:`\Cscr^1(\overline{\Omega})`.



.. [#] Du nom de son découvreur, `Sergueï Sobolev (1908 -- 1989) <https://fr.wikipedia.org/wiki/Sergue%C3%AF_Sobolev>`_, mathématicien Russe.
