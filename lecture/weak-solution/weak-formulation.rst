
Formulation Faible
==================

Domaine Physique
----------------


.. figure:: /img/normal/normal.*
  :figwidth: 100%
  :width: 100%
  :alt: Exemple de domaine de calcul avec sa normal unitaire sortante
  :align: center

  Exemple de domaine de calcul avec sa normal unitaire sortante

Dans ce cours, nous considérons un ouvert polygonal :math:`\Omega` de :math:`\Rb^2`. Nous restons en dimension 2 pour plus de facilité mais l'extension à la dimension 3 est relativement directe et tous les résultats énoncés sont aussi valable en dimension 3. Sur chaque segment du bord :math:`\Gamma := \partial\Omega` du domaine, on définit le vecteur unitaire normale :math:`\nn` sortant à :math:`\Omega`. Nous noterons que ce vecteur n'existe pas aux intersections entre les segments. Le domaine :math:`\Omega` est supposé ne pas comporter de fissure ni de point de rebroussement. Son bord est divisé en deux parties distinctes: :math:`\GammaD` et :math:`\GammaN`, potentiellement non connexe mais d'intersection vide: :math:`\Gamma = \overline{\GammaD}\cup\overline{\GammaN}` et :math:`\GammaD\cap\GammaN=\emptyset`. Selon la partie du bord, une condition sera imposée à la solution :


* Sur :math:`\GammaD` : *condition de Dirichlet*, c'est à dire que la valeur de la solution y est imposée (\eg :math:`u = 0`). En mécanique on dirait que le déplacement est imposée.
* Sur :math:`\GammaN` : *condition de Neumann*, c'est à dire que le flux de la solution y est imposée (\eg :math:`\dn u = 0`).  En mécanique, on dirait que la force normale est imposée.

.. prf:remark::

  En général, on préfère travailler avec des ouverts *réguliers*, de classe au moins :math:`\Ccal^1`. Un tel ouvert présente l'avantage de pouvoir clairement définir le vecteur unitaire normale :math:`\nn` sortante à :math:`\Omega`. Cependant, après maillage, on se retrouve avec... un polygone ! Alors plutôt que de travailler dans un domaine régulier pour après le casser en (petits) morceaux, nous préférons ici commencer directement avec un polygone et mettre l'accent sur les algorithmes et la mise en oeuvre de la méthode que les spécificités mathématiques.


.. prf:remark::

  Un point :math:`\xx \in \Rb^2` est parfois noté  :math:`\xx = (x,y)` ou :math:`\xx = (x_1,x_2)` selon les besoins. Nous commencerons les indiçages par 1 bien qu'en informatique cela commence souvent par 0.

EDP (problème fort)
-------------------

Ce cours se concentre sur les équations aux dérivées partielles (EDP) elliptiques du second ordre, qui font appel à l'opérateur de Laplace [#]_ (ou *Laplacien*) :

.. math::   \Delta := \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} = \frac{\partial^2}{\partial x_1^2} + \frac{\partial^2}{\partial x_2^2}.

Nous considérons le problème générique suivant, appelé aussi problème de réaction-diffusion :

.. math::
  :label: eq-pbmodel

  \left\{\begin{array}{r c l l}
    -\Delta u + u  & = & f & (\Omega),\\
    \dn u & = & 0 & (\Gamma), 
  \end{array}\right.

où nous avons défini :

- le terme :math:`\dn u` désigne la *dérivée normale* de :math:`u` sur le bord, c'est à dire la dérivée de :math:`u` dans la direction :math:`\nn` : :math:`\dn u = (\nabla u)\cdot\nn`, avec :math:`\nabla u = [\partial_{x_1}u, \partial_{x_2}u]^T` son vecteur gradient. Vous aurez sans doute remarqué que, entre deux arêtes, le vecteur normal :math:`\nn` n'est pas défini et donc la dérivée normale non plus. Ce "problème" n'en est pas vraiment un et pour l'instant mettez cela de côté, nous y reviendrons !
- :math:`(-\Delta u)` : Terme de diffusion (notez le signe négatif)
- :math:`\dn u=0` : **Condition de Neumann homogène**
- :math:`f` : une fonction donnée définie sur :math:`\Omega`. Elle joue le rôle de *terme source*, c'est à dire d'apport (positif ou négatif), par exemple de chaleur ou de force surfacique.

.. TODO
  \begin{figure}
    \begin{subfigure}[b]{.5\linewidth}
      \centering   \includestandalone{img/cond_dirichlet}
      \caption{Condition de Dirichlet : la valeur est imposée.}
      \label{fig:Dirichlet}
    \end{subfigure} 
    \begin{subfigure}[b]{.5\linewidth}
      \centering \includestandalone{img/cond_neumann}
      \caption{Condition de Neumann : le flux est imposé.}
      \label{fig:Neumann}
  \end{subfigure}     
  \caption{Conditions de Neumann et de Dirichlet}
  \end{figure}


Pour le moment, nous ne nous intéressons pas à la régularité de la solution ni même à l'existence et l'unicité de celle-ci : nous supposons que le problème :eq:`eq-pbmodel` est bien posé. Une fois la méthode des éléments finis apréhendée, nous nous intéresserons à ces questions. Cela va à l'encontre de l'habitude en mathématiques où l'on démontre le caractère bien posé avant de s'y attaquer. Faites moi confiance et tout s'éclairera !

.. prf:remark::

  Pour l'instant, nous imposons une condition aux bords que nous imposons, de type Neumann homogène. Plus tard nous verrons d'autres types de conditions : Dirichlet, où la valeur de solution est imposée, et Fourier, un mélange entre Dirichlet et Neumann.

Théorème de Green
-----------------

Pour une géométrie arbitraire, nous ne savons pas, en général, obtenir **la solution forte** (ou classique) du problème :eq:`eq-pbmodel`. La méthode des éléments finis se base sur l'approximation numérique de **la solution au sens faible** du problème  :eq:`eq-pbmodel`. Nous verrons qu'une solution *faible* est, en fait et en général, *forte*. Commençons par réécrire le problème d'origine sous sa formulation faible ou formulation variationnelle.


Un théorème central dans l'analyse des EDP et qui permet d'obtenir ces formulations faibles est celui de Green [#]_

.. math:: \forall u,v,\qquad  \int_{\Omega} (\Delta u)(\xx) v(\xx)\diff\xx   = - \int_{\Omega} \nabla u(\xx)  \cdot\nabla v(\xx)\diff\xx  + \int_{\Gamma} (\dn u)(\xx)  v(\xx)  \diff s(\xx).


Ce résultat est également valable en dimension 3 pour des domaines polygonaux (ouf). Le produit :math:`\nabla u \cdot\nabla v` est le produit scalaire euclidien standard. La quantité :math:`v` est ici laissé non définie, c'est normal : supposez que c'est une fonction de même régularité que :math:`u`. Pour compacter les équations, nous n'indiquerons plus les quantités d'intégrations :

.. math:: \forall u,v,\qquad  \int_{\Omega} (\Delta u) v  = - \int_{\Omega} \nabla u \cdot\nabla v + \int_{\Gamma} (\dn u) v.


.. prf:remark::

  Ce résultat est en quelque sorte une extension multi-dimensionnel de l'intégration par partie sur un segment  :math:`\Omega = [a,b]`. En effet, en dimension 1, l'opérateur :math:`\Delta` devient la dérivée seconde. La normale sortante au segment devient un scalaire valant -1 "à gauche" (en :math:`a`) et 1 "à droite" (en :math:`b`) et la dérivée normale devient :math:`\dn u = \pm u'` :
  
  .. math::  \int_{a}^b u'' v  = - \int_{a}^b u' v' +  u'(b)v(b) - u'(a)v(a) = - \int_{a}^b u' v'  + \dn u(b)v(b)+ \dn u(a)v(a).

Formulation faible
------------------

Le point de départ de notre analyse est la réécriture sous forme faible du problème :eq:`eq-pbmodel`. Pour cela, la méthode consiste à :

- **Multiplier** l'EDP par une **fonction test** :math:`v`
- **Intéger** le tout sur :math:`\Omega`
- Appliquer le **Théorème de Green**
- Appliquer les **conditions aux bords**

.. math::

  \begin{aligned}
    -\Delta u + u=f \implies & -\int_{\Omega} \Delta u v + \int_{\Omega}uv = \int_{\Omega}fv\\
    \implies &\int_{\Omega}\nabla u \cdot\nabla v - \int_{\Gamma} \underbrace{(\dn u)}_{=0} v + \int_{\Omega}uv = \int_{\Omega}fv 
  \end{aligned}

Nous obtenons alors :

.. math::
  :label: eq-faible

  -\Delta u + u=f \quad (\Omega)\implies \forall v, \quad  \int_{\Omega}\nabla u \cdot\nabla v+ \int_{\Omega}uv = \int_{\Omega}fv.


Ainsi, et toujours sans regarder la régularité de :math:`u` (ni de :math:`v`), nous avons que : si :math:`u` est solution de l'EDP :eq:`eq-pbmodel` alors :math:`u` est aussi solution de la formulation faible :

.. math::
  
  \left\{
    \begin{aligned}
      &\text{Trouver } u \text{ tel que }\\
      &\forall v, \quad \int_{\Omega}\nabla u \cdot\nabla v+ \int_{\Omega}uv = \int_{\Omega}fv.
    \end{aligned}
  \right.


À gauche du signe égal se trouve l'inconnue (:math:`u`) et à droite la donnée (:math:`f`), c'est une convention et plus tard cette équation s'écrira sous la forme d'un système linéaire :math:`AU = B` où le vecteur :math:`B` correspondra au membre de droite de :eq:`eq-faible` et la matrice :math:`A` à la partie de gauche.

.. prf:remark::

  Attention, :math:`\dn u|_{\Gamma}= 0` n'implique pas :math:`u|_{\Gamma} = 0` !

Nous pouvons maintenant définir plus proprement la quantité :math:`v`. Appelée *fonction test* elle n'a d'autre rôle que de "tester" la solution. L'idée de la formulation faible est de chercher une solution qui vérifie l'EDP, non pas point à point (au sens fort, donc) mais "en moyenne", via l'intégrale. En mécanique, :math:`v` est appelé "travaux virtuels" (avec la méthode éponyme qui est, en fait, la formulation faible) : cette quantité est arbitraire et n'est utile que pour écrire le problème faible :eq:`eq-faible`.



.. [#] Pierre-Simon Laplace (1749 -- 1827).
.. [#] George Green (1793 -- 1841). Mathématicien britannique (quasi) auto-didacte.


