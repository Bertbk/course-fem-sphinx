
Application Interactive pour calculer une Formulation Faible
============================================================


.. Les conditions de Dirichlet et de Neumann sont imposées différemment : la condition de Neumann apparait naturellement dans la formulation faible, en remplaçant simplement :math:`\dn u` par sa valeur, c'est pourquoi on parle de *condition naturelle*. À l'inverse, la condition de Dirichlet est dite *condition essentielle* et est imposée à la solution ou plutôt, à l'espace fonctionnel contenant la solution.


.. raw:: html

  <div id="app-weak-formulation" class="app-container">
  <p>Même si nous n'avons pas encore parcouru toutes les conditions aux limites possibles, l'application ci-dessous (hautement inspiré des apps développées par <a href="http://minapecheux.com/wp/">Mina Pêcheux</a>), permet de comprendre l’influence des conditions aux limites et des autres paramètres sur la "forme" de la formulation faible :</p>
  <iframe id="iframe-weak-formulation" class="app-content" src='../../../_static/app/weak-formulation/index.html' scrolling="no"></iframe>
  </div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/iframe-resizer/4.3.1/iframeResizer.min.js" integrity="sha512-ngVIPTfUxNHrVs52hA0CaOVwC3/do2W4jUEJIufgZQicmY27iAJAind8BPtK2LoyIGiAFcOkjO18r5dTUNLFAw==" crossorigin="anonymous"></script>
  <script>
  iFrameResize({}, '#iframe-weak-formulation')
  </script>