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


## Étapes

### Données

<p align="justify">La première étape consiste à la collecte de données avec le choix d'une base de données dans le domaine public. On a besoin d'une grosse base de données de panneaux de signalisation internationaux et une petite base de données de panneaux de signalisation du Québec.</p>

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



