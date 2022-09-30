# Reconnaissance des panneaux de signalisation routière

[traffic-sign-detector](https://github.com/isabelleysseric/traffic-sign-detector) (GitHub)
&nbsp; • &nbsp;[traffic-sign-detector](https://github.com/isabelleysseric/traffic-sign-detector/wiki) (Wiki)
&nbsp; • &nbsp;[isabelleysseric.com](https://isabelleysseric.com) (Portfolio)
&nbsp; • &nbsp;[isabelle-eysseric](https://www.linkedin.com/in/isabelle-eysseric/) (Linkedin)
&nbsp; • &nbsp;[isabelleysseric](https://hub.docker.com/u/isabelleysseric) (Docker)
<br/>
<br/>
<br/>
<br/>


## Problématique
<ul>
   <li>Développement de la conduite autonome</li>
   <li>Distinction des panneaux routiers du Québec</li>
</ul>
<p><b>But du projet</b>: Déterminer si les données disponibles dans le domaine public sont fiables pour 
réaliser un modèle de reconnaissance des panneaux routiers québécois?</p><br/>
<br/>


## Approche proposée

<ul>
   <li>Collecte des données</li>
   <li>Choix des modèles</li>
   <li>Entrainement, test et validation</li>
   <li>Évaluation du système de classification</li>
</ul>
<br/>


## Méthodologie

<p><b>Base de données</b></p>
<ul>
   <li>Pour l’entraînement du réseau à convolution</li><br/>
   <p>
      <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-base-donnees-training.png" />
   </p>
   <li>Pour l’apprentissage par transfert</li><br/>
   <p>
      <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-base-donnees-transfert.png" />
   </p>
</ul>
<br/>

<p><b>Environnements</b></p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-environnement.png" />
</p>
<br/>

<p><b>Exploration du jeu de données</b></p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-donnees.png" />
</p>
<br/>

<p><b>Prétraitement</b></p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-pretraitement.png" />
</p>
<br/>

<p><b>Entrainement préliminaire</b></p>
<ul>
   <li>Classifieur CNN pour la reconnaissance d'objets</li>
   <li>Paramètres</li>
   <li>Entraînement sur 5 epochs</li>
   <ul>
      <li>Training par batch de 32</li>
      <li>Validation par batch de 32</li>
      <li>Comparaison des modèles</li>
   </ul>
   <li>Sauvegarde du meilleur modèle</li>
</ul>
<br/>


## Résultats

<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-resultats1.png" />
</p>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-resultats2.png" />
</p>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-resultats3.png" />
</p>
<br/>


## Conclusion
<p></p><br/>
<p></p><br/>
<br/>
