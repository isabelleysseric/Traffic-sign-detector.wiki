<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Traffic-sign-detector/">
    <img src="https://img.shields.io/badge/Repo-Traffic_sign_detector-green?style=for-the-badge&logo={Traffic-sign-detector}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Traffic-sign-detector/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Traffic_sign_detector-green?style=for-the-badge&logo={Traffic-sign-detector}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br/>
  
</h2>
<br/>


## Base de données

<p align="justify">La base de données choisie pour l'entraînement préalable du réseau à convolution provient d'allemagne et s'appelle the German Traffic Sign Recognition Benchmark (GTSRB) et elle contient quarante 43 et plus de 50 000 images.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_gtsrb_classes.png?raw=true" /><br/>
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_gtsrb_images.png?raw=true" /><br/>
  Figure 1: Base de données allemandes<br/>
</p>

<p align="justify">Pour l'apprentissage par transfert on avait besoin d'une petite base de données de panneaux québécois. Puisqu'il n'en existait pas  publiquement, on a dû créer notre propre échantillon d'images de panneaux québécois avec l'application Google Earth dans Street View. On a maintenant plus de 450 images et 25 classes comparables à celle de GTSRB.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_quebec_classes.png?raw=true" /><br/>
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_quebec_images.png?raw=true" /><br/>
  Figure 2: Base de données québécoises<br/>
</p>
<br/>


## Outils

<p align="justify">Nous avons utilisé GitHub afin de réunir tout notre matériel à une seule place c'est-à-dire la base de données, le code et le fichier de présentation. Aussi l'application Colaboratory de Google a été choisie afin de bénéficier gratuitement du GPU et de travailler sur le même document en même temps. Ça permet également de sauver notre modèle sur le Drive et de synchroniser le tout avec GitHub. Nous utilisons la librairie PyTorch pour ce projet.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_methodologie0.png?raw=true" /><br/>
  Figure 3: Les outils de développement.<br/>
</p>
<br/>


## Analyse

<p align="justify">En ouvrant les fichiers avec l'extension csv, on constate que les images n'ont pas toutes la même dimension. Aussi, le jeu de données est biaisé car la répartition des données par classe est bien trop variable. Il va donc falloir avant tout réduire le nombre de classes et uniformiser la taille des images.</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_methodologie4.png?raw=true" />
  Figure 4: Analyse des données avec de gauche à droite le fichier csv, le contenu du dossier GTSRB et le graphique avec le nombre d'images par classe des données allemandes.
</p>
<br/>


## Prétraitement
 
<p align="justify">En prétraitement, nous avons finalement uniformisé la taille des images à 64x64, normalisée en mettant les données à l'échelle en fonction de la moyenne et l'écart type. Aussi puisque nous avons trop peu de données dans certaines classes et qu'elles n'apparaissent pas dans notre jeu de données du Québec, nous avons gardé une dizaine de classes dont la limitation de vitesse, la priorité, le céder le passage, l'arrêt, le passage interdit, les écoliers, le tourner à droite ou à gauche.</p>

<p align="justify">Ensuite nous avons enchaîné plusieurs transformations dont certaines aléatoires afin de rendre notre modèle plus robuste et d'autres pour avoir le format nécessaire à notre modèle.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_methodologie_pretraitement1.png?raw=true" /><br/>
  Figure 5: Prétraitement des données.<br/>
</p>

<br/>

