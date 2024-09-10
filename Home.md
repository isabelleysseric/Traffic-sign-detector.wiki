<h1 align="center">
  Recognition of Quebec traffic signs<br>
  <i>Convolutional neural network with transfer learning</i></h1>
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
<br>

## Team
- [Isabelle Eysseric](https://github.com/isabelleysseric)
- [Damien LaRocque](https://github.com/IamPhytan)
- [Benoit Verret](https://github.com/KerberosMorphy)
- [Jade Clouâtre](https://github.com/Jadoclou)
<br>
<br>


## Introduction

<p align="justify">As ​​part of the introductory course to machine learning, our project focuses on recognizing road signs. Our team is made up of Jade Clouâtre, Isabelle Eysseric, Damien LaRocque and Benoît Verret.</p>
<br>


## Problem

<p align="justify">As ​​long as roads are used by vehicles driven by humans, most of the information available on the state of the road or on the directions to follow to reach your destination is given by road signs placed near the roadway. In the near future, when autonomous driving will tend to become more widespread, autonomous cars will therefore need to be able to distinguish between road signs in order to obey the highway code.</p>

<p align="justify">Until now, most of the studies on the subject in Canada have been conducted in Ontario[1]-[4]. Given that road signs and road networks are under provincial jurisdiction, these studies are not adapted to the Quebec context, especially since Quebec is the only Canadian province to have unilingual signs in French. The goal of this project is therefore to determine whether the data available in the public domain are reliable enough to produce a model for recognizing Quebec road signs, or whether it will be necessary to establish a database of Quebec road signs for the subsequent development of models adapted to Quebec.</p>
<br>


## Methodology

<p align="justify">Given that road sign recognition is based on images taken with cameras, it will be necessary to adopt a method that has proven itself in the field of computer vision. Two methods can be considered for this purpose: deep learning and the Viola-Jones method[5]. Although the Viola-Jones method is the least excessive, it addresses problems of localizing objects on an image rather than recognition problems. In doing so, it proves to be useless, because the data it requires must contain location coordinates of the signs on the images, which may be superfluous for our project.</p>

<p align="justify">This is why we are considering opting for deep learning, especially since we have a large mass of data available worldwide and we will have to sort the data according to several classes. The library will be used to implement the algorithm.</p>

<p align="justify">The training will be done with images from different datasets, prioritizing images of signs in a road environment. Indeed, we want to avoid having a model that is not able to detect a sign in a busy environment, as would be the case if we were training with images on a white background.</p>

<p align="justify">Similarly, for the purposes of simplification and speed of training, we will use a transfer learning approach[6]. This approach will first consist of training a convolutional neural network with the largest datasets even if they do not contain Quebec data[7].</p>

<p align="justify">With large databases similar to our target, those of the different countries, we will do deep learning of the different layers of our neural network by initializing the weights randomly. Then we will re-train the last layer of our model with our small dataset from Canada. Finally, we will use backpropagation to refine the weights of the other layers by initializing the weights, this time, with those obtained in training on the large dataset.</p>
<br>


## Datasets

<p align="justify">Given the method considered and the number of classes to be taken into account, it is essential to have enough data to train the model efficiently. Since road signs are standardized internationally by the Vienna Convention on Road Signs and Signals[8], it is possible to rely on several datasets from different countries for the project. A census of databases in the field was carried out. Table 1 lists the datasets that were identified during this census.
</p>
<p align="center">
<img src="https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_tableau.png?raw=true" />
Table 1 – List of datasets available for classifying road signs
</p>
<br>


## Conclusion

<p align="justify">And finally, this project aimed to determine whether the data available in the public domain are reliable enough to create a model that can recognize Quebec road signs.</p>

<p align="justify">The models that were developed and the analyses that were conducted for this purpose showed that the transfer learning performance on a pre-trained model is not satisfactory, particularly given the limited Quebec data that is readily available. It is therefore appropriate to describe a data set based on images taken in the field in order to train a new model. Similarly, before implementing a model of this type in an autonomous vehicle, it would be appropriate to add corresponding classes to the panels that were ignored for this project.</p>
<br/>
<br/>
<br/>

[![Traffic Sign Recognition](https://github.com/isabelleysseric/Traffic-sign-detector/blob/master/images/traffic_page_intro_play.png)](https://www.youtube.com/watch?v=7cT3BF6YfMQ)
<br/>
<br/>



## References

<p align="justify">[1] S. Zabihi, "<i>Detection and Recognition of Traffic Signs Inside the Attentional Detection and Recognition of Traffic Signs Inside the Attentional Visual Field of Drivers Visual Field of Drive</i>", Master's thesis, University of Western Ontario, 2017.</p>

<p align="justify">[2] J. Feng, "<i>Traffic Sign Detection and Recognition System for Intelligent Vehicles</i>", 2014.</p>

<p align="justify">[3] A. Mammeri, A. Boukerche, J. Feng and R. Wang, "<i>North-American speed limit sign detection and recognition for smart cars<i>", in the 38th Annual IEEE Conference on Local Computer Networks - Workshops, 2013, p. 154-161.</p>

<p align="justify">[4] R. Mukhometzianov and Y. Wang, "<i>Review. Machine learning techniques for traffic sign detection</i>", CoRR, t. abs/1712.04391, 2017.</p>

<p align="justify">[5] P. Viola and M. Jones, "<i>Rapid object detection using a boosted cascade of simple features</i>", in Proceedings of the 2001 IEEE Computer Society Conference on Computer Vision and Pattern Recognition. CVPR 2001, vol. 1, 2001, p. I-I.</p>


<p align="justify">[6] S. Chilamkurthy. (2017). "<i>Transfer Learning for Computer Vision Tutorial</i>", available at <a href="https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html"></a> (visited on 10/19/2020).</p>

<p align="justify">[7] E. Stevens, L. Antiga and T. Viehmann, "<i>Deep Learning with PyTorch</i>". Manning Publications, 2020.</p>

<p align="justify">[8] United Nations (1968). "<i>Convention de Vienne sur la signalisation routière</i>", available at <a href="https://treaties.un.org/doc/Treaties/1978/06/19780606\%2000-35\%20AM/CTC-xi-b20-searchable.pdf"></a> (visited on 10/19/2020).</p>

<p align="justify">[9] Ruhr-Universität Bochum — Institut für Neuroinformatik (INI). (2019). "<i>German Traffic Sign Detection Benchmark</i>", disponible à l'<a href="http://benchmark.ini.rub.de/?section=gtsdb&subsection=dataset"></a> (visited on 10/19/2020).</p>

<p align="justify">[10] ——, (2019). "<i>German Traffic Sign Recognition Benchmark</i>", available at <a href="http://benchmark.ini.rub.de/?section=gtsrb&subsection=dataset"></a> (visited on 10/19/2020).</p>

<p align="justify">[11] S. Houben, J. Stallkamp, J. Salmen, M. Schlipsing and C. Igel, "<i>Detection of traffic signs in realworld images: The German traffic sign detection benchmark</i>", in the 2013 International Joint Conference on Neural Networks (IJCNN), IEEE, August 2013.</p>

<p align="justify">[12] R. Timofte. (2014). "<i>BelgiumTS Dataset</i>", available at <a href="https://btsd.ethz.ch/shareddata/"></a> (visited on 10/19/2020).</p>

<p align="justify">[13] M. Mathias, R. Timofte, R. Benenson and L. Van Gool, "<i>Traffic sign recognition — How far are we from the solution?</i>" in the 2013 International Joint Conference on Neural Networks (IJCNN), IEEE, 2013, p. 1-8.</p>

<p align="justify">[14] R. Timofte, K. Zimmermann and L. V. Gool, "<i>Multi-view traffic sign detection, recognition, and 3D localisation</i>", Machine Vision and Applications, t. 25, no 3, p. 633-647, in 2011.</p>

<p align="justify">[15] Laboratory for Intelligent and Safe Automobiles - CVRR - UCSD. (2012). "<i>LISA Traffic Sign Dataset</i>", available at <a href="http://cvrr.ucsd.edu/LISA/lisa-traffic-sign-dataset.html"></a> (visited on 10/19/2020).</p>

<p align="justify">[16] A. Mogelmose, M. M. Trivedi and T. B. Moeslund, "<i>Vision-Based Traffic Sign Detection and Analysis for Intelligent Driver Assistance Systems: Perspectives and Survey</i>", IEEE Transactions on Intelligent Transportation Systems, t. 13, no 4, p. 1484-1497, 2012.</p>

<p align="justify">[17] Google Open Source. (2020). "<i>Open Images Dataset V6</i>", available at <a href="https://g.co/dataset/open-images"></a> (visited on 10/19/2020).</p>

<p align="justify">[18] A. Kuznetsova, H. Rom, N. Alldrin, J. Uijlings, I. Krasin, J. Pont-Tuset, S. Kamali, S. Popov, M. Malloci, A. Kolesnikov, T. Duerig and V. Ferrari, "<i>The Open Images Dataset V4: Unified image classification, object detection, and visual relationship detection at scale</i>", IJCV, 2020.</p>

<p align="justify">[19] L. Huang. (2014). "<i>Chinese Traffic Sign Database</i>", available at <a href="http://www.nlpr.ia.ac.cn/pal/trafficdata/index.html"></a> (visited on 10/19/2020).</p>

<p align="justify">[20] J. Liu, L. Huang and B. Niu, "<i>Road sign text detection from natural scenes</i>", in 2014 International Conference on Information Science, Electronics and Electrical Engineering, vol. 3, 2014, pp. 1547-1551.</p>

<p align="justify">[21] Y. Zhang, Z. Wang, Y. Qi, J. Liu and J. Yang, "<i>CTSD: A Dataset for Traffic Sign Recognition in Complex Real-World Images</i>", in IEEE Visual Communications and Image Processing (VCIP), 2018, pp. 1-4.</p>

<p align="justify">[22] GéoInformations - Espace interministériel de l’information géographique. (2013). "<i>Panneaux routiers au format SVG et PNG par Bertrand BOUTEILLES</i>", available at <a href="http://www.geoinformations.developpement-durable.gouv.fr/panneaux-routiers-au-format-svg-et-png-par-a2688.html"></a> (visited on 10/19/2020).</p>

<p align="justify">[23] Ville de Montréal. (2019). "<i>Signalisation routière (excluant le stationnement)</i>", available at <a href="http://donnees.ville.montreal.qc.ca/dataset/panneaux-de-signalisation"></a> (visited on 10/19/2020).</p>

<p align="justify">[24] Ministère des Transports du Québec. (2013). "<i>Répertoire des dispositifs de signalisation routière du
Québec</i>", available at <a href="http://www.rsr.transports.gouv.qc.ca/Dispositifs/Accueil.aspx"></a> (visited on 10/19/2020).</p>

<p align="justify">[25] Mapillary. (2020). "<i>Mapillary Vistas Dataset</i>", available at <a href="https://www.mapillary.com/dataset/vistas"></a> (visited on 10/19/2020).</p>

