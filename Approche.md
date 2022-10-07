<p align='center'>
  <a href="https://github.com/isabelleysseric/Traffic-sign-detector">Traffic-sign-detector</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Traffic-sign-detector/wiki">Traffic-sign-detector</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
<br/>


## Étapes

### Données

<p align="justify">La première étape consiste à la collecte de données avec le choix d'une base de données dans le domaine public. On a besoin d'une grosse base de données de panneaux de signalisation internationaux et une petite base de données de panneaux de signalisation du Québec.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_gtsrb_classes.png?raw=true" />
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_gtsrb_images.png?raw=true" /><br/>
  Figure 1: Base de données allemande<br/>
</p>
<br/>
<br/>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_quebec_classes.png?raw=true" />
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_quebec_images.png?raw=true" /><br/>
  Figure 2: Base de données québécoise<br/>
</p>
<br/>


### Modèle

<p align="justify">Pour le choix des deux modèles on s'est arrêtés sur un réseau à convolution pour traiter les images puis terminer avec l'apprentissage par transferts.</p>
<br/>


### Entrainement
<p align="justify">On va donc faire un entraînement préalable du réseau à convolution avec la grosse base de données de panneaux internationaux puis terminer l'entraînement avec l'apprentissage par transfert avec la petite base de données de panneaux québécois. Pour évaluer le système de classification, on a le taux classification puis la matrice de confusion.</p>
<br/> 



