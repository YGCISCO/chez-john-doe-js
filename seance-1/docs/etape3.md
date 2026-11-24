Code 1

Prévision : Chez John Doe

Pourquoi : La fonction afficher() est déclarée dans le même bloc { ... } et accède à la constante restaurant grâce à la portée lexicale.

Code 2

Prévision : Erreur : total is not defined

Pourquoi : La variable total est déclarée localement à l'intérieur de la fonction calculer() et n'existe donc pas à l'extérieur de celle-ci.

Code 3

Prévision : Abidjan

Pourquoi : En JavaScript, la portée est lexicale (déterminée à l'endroit où la fonction est écrite), donc afficherVille() lit la variable ville définie dans son bloc parent ("Abidjan") et non celle de livrer().

Code 4

Prévision : Erreur : message is not defined

Pourquoi : Déclarée avec const, la variable message a une portée de bloc limitée au if et reste inaccessible après l'accolade fermante.

Code 5

Prévision : Bissap puis Garba

Pourquoi : La variable locale boisson dans commander() masque temporairement (shadowing) la variable boisson extérieure sans modifier sa valeur initiale.

Code 6

Prévision : Erreur : Cannot access 'quantite' before initialization

Pourquoi : Une variable déclarée avec let reste dans la Temporal Dead Zone (TDZ) et ne peut pas être lue avant sa ligne d'initialisation.

Code 7

Prévision : 10

Pourquoi : Par portée lexicale, la fonction imbriquée interieure() a accès au paramètre n (5) de sa fonction parente exterieure() et retourne 5 * 2.

Code 8

Prévision : var : 4 (trois fois), suivi de let : 1, let : 2, let : 3

Pourquoi : var partage une seule et même variable i qui vaut 4 à la fin de la boucle lorsque les setTimeout s'exécutent, tandis que let crée une nouvelle variable j propre à chaque tour de boucle.

