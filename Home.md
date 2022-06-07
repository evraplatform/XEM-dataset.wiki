**Welcome to the XEM-dataset wiki!**

== Introduction ==
The XSens Expressive Motion (XEM) dataset is a dataset for detecting basic emotions from body movements while performing a set of predefined actions.

The predefined actions are:
1. dancing,
2. moving,
3. waving hands,
4. stopping,
5. pointing.


Each action is performed with one of the 4 different emotions:
1. Anger,
2. Neutrality,
3. Happiness,
4. Sadness.

== 
It may be downloaded [here](https://entrepot.ibisc.univ-evry.fr/f/7ad3192f97ef469faf4b/)
10 participants, Masters and PhD students from University of Evry Val d'Essonne chave contributed to the billduilg of this dataset.
Each participant were asked to repeat each of the 5 gestures 5 times with a specific basic emotion. 
This means that there are 100 = 5(steps of the motion) X 4(basic emotions) X 5(repetition) videos for each participant.

So in total we have 1000=10 X 100 small videos.

In the [**XEM dataset**](https://entrepot.ibisc.univ-evry.fr/f/7ad3192f97ef469faf4b/), you will find a  5 X 10 X 20 'short videos', where:
* 5 = the number of actions (a),
* 10 = the number of participants(p), 
* 20 = the number of repetition(e)

The 20 repetitions may be divided into 5 repetitions for one of the 4 basic emotions:
* The first 5 examples are related to Anger emotion,
* the second 5 examples are related to Neutrality emotion,
* the third 5 repetitions are related to Happiness,
* and the last 5 examples are related to Sadness.

The information of each video can be read by Data{a,p,e} in Matlab.
In each example,
* the first column shows the time,
* columns 2 to 70 for show the three-dimensional coordinates of each joint of the body,
* the next 69 columns show the three-dimensional linear velocity of the joint,
* the third 69 columns show the three-dimensional angular velocity of the joint,
* the fourth 66 columns for the show the three-dimensional Euler angles,
* and the last three columns show the center of mass of each movement.

Its environment is MATLAB.
