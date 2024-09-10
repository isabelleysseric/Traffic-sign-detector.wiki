<p align="center">
  <h1>Reconnaissance de panneaux de signalisation québécois<br>
  <i>Réseau neuronal convolutif avec transfert d'apprentissagee</i></h1>
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_donnees_quebec_images.png" />
</p>   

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

## Equipe
- [Isabelle Eysseric](https://github.com/isabelleysseric)
- [Damien LaRocque](https://github.com/IamPhytan)
- [Benoit Verret](https://github.com/KerberosMorphy)
- [Jade Clouâtre](https://github.com/Jadoclou)
<br/>
<br/>


## Introduction

<p align="justify">Dans le cadre du cours d'introduction à l'apprentissage automatique, notre projet porte sur  la reconnaissance de panneaux de signalisation routière. Notre équipe est constituée de Jade Clouâtre, Isabelle Eysseric, Damien LaRocque et Benoît Verret.</p>
<br/>


## Problematique

<p align="justify">Tant que les routes seront empruntées par des véhicules conduits par des humains, la majorité des informations disponibles sur l’état de la route ou sur les directions à suivre pour se rendre à destination sont données par des panneaux de signalisation routière placés près de la chaussée. Dans un avenir proche où la conduite autonome tendra à se démocratiser, il faudra donc que les voitures autonomes puissent distinguer les panneaux de signalisation pour obéir au code de la route.</p>

<p align="justify">Jusqu’à présent, la plupart des études faites sur le sujet au Canada ont été réalisées en Ontario[1]-[4]. Vu que les panneaux routiers et les réseaux routiers sont de compétence provinciale, ces études ne sont pas adaptées au contexte québécois, surtout que le Québec est la seule province canadienne à avoir des panneaux unilingues en fran¸cais. Le but de ce projet est donc de déterminer si les données disponibles dans le domaine public sont assez fiables pour réaliser un modèle de reconnaissance des panneaux routiers québécois, ou s’il faudra établir une base de données de panneaux routiers québecois pour le développement ultérieur de modèles adaptés au Québec.</p>
<br/>


## Methodologie

<p align="justify">Vu que la reconnaissance de panneaux routiers se base sur des images prises avec des caméras, il faudra adopter une méthode qui a fait ses preuves dans le domaine de la vision par ordinateur. Deux méthodes peuvent être envisagées à cet effet: l’apprentissage profond et la méthode de Viola-Jones[5]. Bien que la méthode de Viola-Jones soit la moins excessive, elle répond à des problèmes de localisation d’objets sur une image plutôt qu’à des problèmes de reconnaissance. Ce faisant, elle se révèle inutile, car les données qu’elle requiert doivent contenir des coordonn´ees de localisation des panneaux sur les images, ce qui peut être superflu pour notre projet.</p>

<p align="justify">C’est pourquoi nous envisageons d’opter pour l’apprentissage profond, d’autant plus que nous disposons d’une masse importante de données disponibles de par le monde et que nous devrons trier les données selon plusieurs classes. La librairie sera utilisée pour implémenter l’algorithme.</p>

<p align="justify">L’entraînement se fera avec des images venant de différents jeux de données, en priorisant les images de panneaux dans un environnement routier. En effet, nous voulons éviter d’avoir un modèle qui ne soit pas capable de déceler un panneau dans un environnement chargé, comme ce serait le cas si on procédait à un entraînement avec des images sur un fond blanc.</p>

<p align="justify">De même, à des fins de simplification et de rapidité de l’entraînement, nous allons utiliser une approche d’apprentissage par transfert[6]. Cette approche consistera d’abord à entraîner un réseau de neurones convolutif avec les jeux de données les plus importants même si ceux-ci ne contiennent pas de données québécoises[7].</p>

<p align="justify">Avec de grosses bases de données similaires à notre cible, celles des différents pays, nous ferons l’apprentissage en profondeur des différentes couches de notre réseau de neurones en initialisant les poids aléatoirement. Ensuite nous ré-entraînerons la dernière couche de notre modèle avec notre petit jeu de données du Canada. Enfin, nous utiliserons la rétro-propagation pour raffiner les poids des autres couches en initialisant les poids, cette fois-ci, avec ceux obtenus en entraînement sur la grosse basse de données.</p>
<br/>


## Jeux de donnees

<p align="justify">Au vu de la méthode considérée et du nombres de classes à prendre en compte, il est primordial d’avoir assez de données pour entraîner le modèle efficacement. Les panneaux de signalisation étant uniformisés à l’échelle internationale par la Convention de Vienne sur la signalisation routière[8], il est possible de se baser sur plusieurs jeux de données venant de différentes pays pour le projet. Un recensement de bases de données dans le domaine fut réalisé. Le Tableau 1 liste les jeux de donn´ees qui furent identifiés lors de ce recensement.
</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_tableau.png?raw=true" />
  Tableau 1 – Liste des jeux de données disponibles pour le classement de panneaux de signalisation routière
</p>
<br/>


## Conclusion

<p align="justify">Et pour finir, ce projet avait pour but de déterminer si les données disponibles dans le domaine public sont assez fiables pour réaliser un modèle pouvant reconnaître les panneaux routiers du Québec.</p>

<p align="justify">Les modèles qui furent développés et les analyses qui furent menées à cette fin ont montré que les performances d'apprentissage par transfert sur un modèle pré-entraîné ne sont pas satisfaisantes notamment compte tenu du peu de données québécoises facilement disponibles. Il convient donc de décrire un jeu de données à partir des images prises sur le terrain afin d'entraîner un nouveau modèle. De même, avant d'implémenter un modèle de ce type dans un véhicule autonome, il conviendrait d'ajouter des classes correspondantes aux panneaux qui furent ignorés pour ce projet.</p>
<br/>
<br/>
<br/>

[![Reconnaissance de Panneaux de Signalisation](https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_page_intro_play.png)](https://www.youtube.com/watch?v=7cT3BF6YfMQ)
<br/>
<br/>



## References

<p align="justify">[1] S. Zabihi, "<i>Detection and Recognition of Traffic Signs Inside the Attentional Detection and Recognition of Traffic Signs Inside the Attentional Visual Field of Drivers Visual Field of Drive</i>", Thèse de maîtrise, Université de Western Ontario, 2017.</p>

<p align="justify">[2] J. Feng, "<i>Traffic Sign Detection and Recognition System for Intelligent Vehicles</i>", 2014.</p>

<p align="justify">[3] A. Mammeri, A. Boukerche, J. Feng et R. Wang, "<i>North-American speed limit sign detection and recognition for smart cars<i>", dans la 38e conférence annuelle de l'IEEE sur les réseaux informatiques locaux - Ateliers, 2013, p. 154-161.</p>

<p align="justify">[4] R. Mukhometzianov et Y. Wang, "<i>Review. Machine learning techniques for traffic sign detection</i>", CoRR, t. abs/1712.04391, 2017.</p>

<p align="justify">[5] P. Viola et M. Jones, "<i>Rapid object detection using a boosted cascade of simple features</i>", dans les Actes de la conférence IEEE Computer Society Conference sur la vision par ordinateur et la reconnaissance de formes de 2001. CVPR 2001, t. 1, 2001, p. I-I.</p>


<p align="justify">[6] S. Chilamkurthy. (2017). "<i>Transfer Learning for Computer Vision Tutorial</i>", disponible à l'<a href="https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[7] E. Stevens, L. Antiga et T. Viehmann, "<i>Deep Learning with PyTorch</i>". Manning Publications, 2020.</p>

<p align="justify">[8] Organisation des Nations Unies. (1968). "<i>Convention de Vienne sur la signalisation routière</i>", disponible à cette <a href="https://treaties.un.org/doc/Treaties/1978/06/19780606\%2000-35\%20AM/CTC-xi-b20-searchable.pdf">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[9] Ruhr-Universität Bochum — Institut für Neuroinformatik (INI). (2019). "<i>German Traffic Sign Detection Benchmark</i>", disponible à l'<a href="http://benchmark.ini.rub.de/?section=gtsdb&subsection=dataset">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[10] ——, (2019). "<i>German Traffic Sign Recognition Benchmark</i>", disponible à l'<a href="http://benchmark.ini.rub.de/?section=gtsrb&subsection=dataset">adresse</a>  (visité le 19/10/2020).</p>

<p align="justify">[11] S. Houben, J. Stallkamp, J. Salmen, M. Schlipsing et C. Igel, "<i>Detection of traffic signs in realworld images: The German traffic sign detection benchmark</i>", dans la Conférence conjointe internationale 2013 sur les réseaux de neurones (IJCNN), IEEE, août 2013.</p>

<p align="justify">[12] R. Timofte. (2014). "<i>BelgiumTS Dataset</i>", disponible à l'<a href="https://btsd.ethz.ch/shareddata/">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[13] M. Mathias, R. Timofte, R. Benenson et L. Van Gool, "<i>Traffic sign recognition — How far are we from the solution?</i>" dans la Conférence conjointe internationale de 2013 sur les réseaux de neurones (IJCNN), 2013, p. 1-8.</p>

<p align="justify">[14] R. Timofte, K. Zimmermann et L. V. Gool, "<i>Multi-view traffic sign detection, recognition, and 3D localisation</i>", Machine Vision and Applications, t. 25, no 3, p. 633-647, décembre 2011.</p>

<p align="justify">[15] Laboratory for Intelligent and Safe Automobiles - CVRR - UCSD. (2012). "<i>LISA Traffic Sign Dataset</i>", disponible à l'<a href="http://cvrr.ucsd.edu/LISA/lisa-traffic-sign-dataset.html">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[16] A. Mogelmose, M. M. Trivedi et T. B. Moeslund, "<i>Vision-Based Traffic Sign Detection and Analysis for Intelligent Driver Assistance Systems: Perspectives and Survey</i>", IEEE Transactions on Intelligent Transportation Systems, t. 13, no 4, p. 1484-1497, 2012.</p>

<p align="justify">[17] Google Open Source. (2020). "<i>Open Images Dataset V6</i>", disponible à l'<a href="https://g.co/dataset/open-images">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[18] A. Kuznetsova, H. Rom, N. Alldrin, J. Uijlings, I. Krasin, J. Pont-Tuset, S. Kamali, S. Popov, M. Malloci, A. Kolesnikov, T. Duerig et V. Ferrari, "<i>The Open Images Dataset V4: Unified image classification, object detection, and visual relationship detection at scale</i>", IJCV, 2020.</p>

<p align="justify">[19] L. Huang. (2014). "<i>Chinese Traffic Sign Database</i>", disponible à l'<a href="http://www.nlpr.ia.ac.cn/pal/trafficdata/index.html">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[20] J. Liu, L. Huang et B. Niu, "<i>Road sign text detection from natural scenes</i>", dans la conférence internationale de 2014 sur les sciences de l'information, l'électronique et le génie électrique, t. 3, 2014, p. 1547-1551.</p>

<p align="justify">[21] Y. Zhang, Z. Wang, Y. Qi, J. Liu et J. Yang, "<i>CTSD: A Dataset for Traffic Sign Recognition in Complex Real-World Images</i>", dans IEEE Communications visuelles et traitement d'images (VCIP), 2018, p. 1-4.</p>

<p align="justify">[22] GéoInformations - Espace interministériel de l’information géographique. (2013). "<i>Panneaux routiers au format SVG et PNG par Bertrand BOUTEILLES</i>", disponible à l'<a href="http://www.geoinformations.developpement-durable.gouv.fr/panneaux-routiers-au-format-svg-et-png-par-a2688.html">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[23] Ville de Montréal. (2019). "<i>Signalisation routière (excluant le stationnement)</i>", disponible à cette <a href="http://donnees.ville.montreal.qc.ca/dataset/panneaux-de-signalisation">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[24] Ministère des Transports du Québec. (2013). "<i>Répertoire des dispositifs de signalisation routière du
Québec</i>", disponible à cette <a href="http://www.rsr.transports.gouv.qc.ca/Dispositifs/Accueil.aspx">adresse</a> (visité le 19/10/2020).</p>

<p align="justify">[25] Mapillary. (2020). "<i>Mapillary Vistas Dataset</i>", disponible à l’<a href="https://www.mapillary.com/dataset/vistas">adresse</a> (visité le 19/10/2020).</p>

