# Reconnaissance des panneaux de signalisation routière

[traffic-sign-detector](https://github.com/isabelleysseric/traffic-sign-detector) (GitHub)&nbsp; • &nbsp;[Wiki traffic-sign-detector](https://github.com/isabelleysseric/traffic-sign-detector/wiki) (Wiki) 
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

<p>Base de données</p><br/>
<ul>
   <li>Pour l’entraînement du réseau à convolution</li>
   <p>
      <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-base-donnees-training.png" />
   </p>
   <li>Pour l’apprentissage par transfert</li>
   <p>
      <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-base-donnees-transfert.png" />
   </p>
</ul>
<br/>

<p>Environnements</p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-environnement.png" />
</p>
<br/>

<p>Exploration du jeu de données</p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-donnees.png" />
</p>
<br/>

<p>Prétraitement</p><br/>
<p>
  <img src="https://github.com/isabelleysseric/traffic-sign-detector/blob/master/images/traffic-pretraitement.png" />
</p>
<br/>

<p>Entrainement préliminaire</p><br/>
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

<p>Prétraitement</p><br/>
<ul>
   <li>Uniformisation</li>
   <li>Normalisation de l'image</li>
   <li>Réduction de données</li></li>
   <li>Transformations</li>
</ul>
<br/>

<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe0.png" />
</p>
<br/>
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
