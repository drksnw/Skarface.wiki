# Introduction
Dans le cadre du cours de 3ème année “Traitement d’image”, il a été demandé de réaliser une application en rapport avec le traitement d’image. De ce fait nous avons décidé de créer le projet Skarface.

# Cahier des charges

Le but du projet est de pouvoir ajouter des effets, comme des images de masques ou de lunettes par exemple, sur des visages en temps réel. Ceci se fera à travers une application réalisée en Python utilisant le flux de la caméra de l'ordinateur.

Pour ce faire, il va falloir récupérer l'image provenant de la webcam, analyser cette dernière et récupérer les coordonnées où se trouvent les différents visages et leurs yeux. Ensuite il va falloir adapter l'image de notre masque par rapport aux données relatives aux visages puis la positionner par-dessus. 

L'application va permettre à l'utilisateur de choisir parmi plusieurs effets via un panel situé à côté du retour de la webcam. En appuyant sur une touche spécifique, il va pouvoir sauvegarder le rendu !

Exemple de l'analyse de la webcam :
![image](https://cloud.githubusercontent.com/assets/14583100/23750220/37369af2-04cc-11e7-8566-732cc09ad32f.png)

### Démarche à suivre :
* Utiliser une image de base et réaliser l'analyse en étant de face.
* Faire des tests avec le visage qui est à un angle de 45°.
* Adapter la taille des effets avec le visage et afficher l'image.
* Utiliser la webcam
* Réaliser l'interface

# Pseudo-Haar
## Caractéristiques pseudo-Haar

La détection du visage et de ses composants est basée sur des caractéristiques pseudo-Haar. C'est une méthode très efficace proposée par Paul Viola et Michael Jones en 2001. C'est donc une technologie qui a déjà une quinzaine d'années.

> Les Haar-like features sont des caractéristiques utilisées en vision par ordinateur pour la détection d'objets dans des images numériques.

Elles ont l'avantage d'être __simples et rapides à calculer__.

_voir [Wikipedia](https://fr.wikipedia.org/wiki/Caract%C3%A9ristiques_pseudo-Haar)_

## La détection d'objets avec les _Haar-like features_

_repris, traduit et adapté de [docs.opencv.org](http://docs.opencv.org/trunk/d7/d8b/tutorial_py_face_detection.html)_

Dans le contexte, nous souhaitons reconnaître des visages (_face detection_). Initialement, il a fallu nourrir l'algorithme avec un grand nombre d'images _positives_, c'est-à-dire des images qui contiennent l'objet que l'on souhaite reconnaître (ici des visages) en plus d'images négatives. Ceci dans le but d'entraîner le classificateur.

Il a fallu ensuite en extraire les caractéristiques. Les caractéristiques de Haar utilisées sont les suivantes, pouvant être considéré comme des noyaux de convolution.

![](http://docs.opencv.org/trunk/haar_features.jpg)

Toutes les caractéristiques sont représentées par une valeur unique obtenue en soustrayant une somme de pixels sous un rectangle blanc et sous un rectangle noir.

## Reconnaître les zones d'intérêt

Les caractéristiques précédemment définies permettent lorsque l'on analyse une image de détecter des zones d'intérêt. En prenant une image contenant un visage, il est possible de reconnaître a zone contenant les yeux.

![](http://docs.opencv.org/trunk/haar.png)

Sur cette image, on voit que les caractéristiques de Haar se concentre sur la propriété que la région des yeux est plus sombre que la région du nez et des joues.

# Autres techniques

# Comment fonctionne le code


# Résultats obtenus

## Problèmes
L'application dépend de beaucoup d'aspects pour fonctionner correctement, notamment :
* Illumination de la pièce ainsi que du visage. Si le visage est trop éclairé, on ne pourra pas forcément reconnaître certains aspects de ce dernier. De même si il est trop sombre.
* S'il y a une présence ou une absence de caractéristiques particulières comme par exemples : Une coupte de cheveux spécial, une moustache, de la barbe ou des lunettes.
* Si l'expression faciale déforme trop le visage (grimaces)
* Si d'autres objets interviennent dans le champ de vision de la caméra.
* Si l'orientation du visage n'est pas assez de face avec la caméra.

# Conclusion