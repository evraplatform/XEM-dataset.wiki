**Welcome to the XEM-dataset wiki!**

DOI: [**10.48545/xem-dataset**](https://doi.org/10.48545/xem-dataset)

# Introduction #
The XSens Expressive Motion (XEM) dataset is a dataset for detecting basic emotions from body movements while performing a set of predefined actions.

The predefined actions are:
1. dancing,
2. moving hands up,
3. waving hands,
4. stopping,
5. pointing.


![The 5 basic gestures.](https://github.com/evraplatform/XEM-dataset/blob/main/5_basic_gestures.png?raw=true)

For each category of movement, we captured motions with **neutral** emotion, as well as motions performed with 3 basic emotions: **anger**, **happiness**, **sadness**.

# XEM dataset building #

## Data capture ##
The 17 XSens MVN Awinda wireless motion trackers (orange) applied on the body (see figure) create the data on which the XEM dataset is constituted. They are attached to the feet, lower legs, upper legs, pelvis, sternum, shoulders, head, upper arms, fore arms and hands. "Xsens MVN tracks the motion of the human body defined with a biomechanical model consisting of 23 segments, being the pelvis, L5(o), L3(o), T12(o), T8, neck(o), head, shoulders, upper arms, lower arms, hands, upper legs, lower legs, feet and toes(o). The segments indicated with a (o) do not have a sensor attached, and their movement is estimated by combining the information of connected segments and the biomechanical model." (see [[1](https://github.com/evraplatform/XEM-dataset/blob/main/MVN_Whitepaper.pdf)])

![17 XSens MVN wireless sensors (orange) on the body](https://github.com/evraplatform/XEM-dataset/blob/main/Xsens.png?raw=true)
![23 segments on the body](https://github.com/evraplatform/XEM-dataset/blob/main/xsens_mvn_segments_trackers.png)

## Experimental protocol ##
**10 participants**, Masters and PhD students from University of Evry have contributed to the building of this dataset.
Each participant was wearing 1**7 XSens MVN wireless sensors** on the body as it is shown in the figure above, and was asked to repeat each of the **5 basic gestures 5 times**, with a specific basic emotion among **neutrality, happiness, sadness and anger**.
To help the participants to express well their emotions, different musics corresponding to each situation were played, and different scenarios presenting emotional situations were proposed to the participant. Each participant was asked to read the proposed scenario, take the time to feel the situation, and perform the action 5 times.

## XEM dataset content ##

In the [**XEM dataset**](https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/GZQCOY) [[2](https://hal.archives-ouvertes.fr/IBISC/hal-01971017)], you will find a  5 X 10 X 20 'XEM Data Over Time' sequences, for each of the 10 participants, where:
* 5 = the number of actions (a),
* 10 = the number of participants(p), 
* 20 = the number of repetition(e)

The 20 repetitions may be divided into 5 repetitions for one of the 4 basic emotions:
* The first 5 examples are related to Anger emotion,
* the second 5 examples are related to Neutrality emotion,
* the third 5 repetitions are related to Happiness,
* and the last 5 examples are related to Sadness.
This means that there are 100 = 5(steps of the motion) X 4(basic emotions) X 5(repetition) XEM Data Over Time sequences for each participant.

## XEM dataset content of a 'XEM Data Over Time sequence' ##

The information of each 'XEM Data Over Time sequence' can be indexed by {a,p,e}.
Each 'XEM Data Over Time sequence' is a matrix **M<sub>{a,p,e}</sub>** where **each column** is decomposed as follows
* the first column shows the time,
* columns 2 to 70 for show the three-dimensional coordinates of each joint of the body,
* the next 69 columns show the three-dimensional linear velocity of the joint,
* the third 69 columns show the three-dimensional angular velocity of the joint,
* the fourth 66 columns for the show the three-dimensional Euler angles,
* and the last three columns show the center of mass of each movement.

**Each line** _**j**_ of the matrix **M<sub>{a,p,e}</sub>** represents a frame of the 'XEM Data Over Time sequence' taken at time j. Then length of M<sub>{a,p,e}</sub>(**_j_**) is 4X69+1=277.

![Small video indexed by {a,p,e}](https://github.com/evraplatform/XEM-dataset/blob/main/XEM_Data_Over_Time_sequence_gr.jpg)

# Download #

* The XEM dataset may be downloaded at [**recherche.data.gouv.fr at DOI: 10.57745/GZQCOY**](https://doi.org/10.57745/GZQCOY).
* MATLAB Tool to view a 'XEM Data Over Time sequence' indexed by {a,p,e} may be downloaded [**here**](https://entrepot.ibisc.univ-evry.fr/f/12239d397e094bb29969/).
* [Example of a video made by the MATLAB tool](https://youtu.be/FonITGDpJZg)

# References #
[[1](https://www.researchgate.net/publication/324007368_Xsens_MVN_Consistent_Tracking_of_Human_Motion_Using_Inertial_Sensing?enrichId=rgreq-afa6cea2cd1f7559e72a4f029168a82b-XXX&enrichSource=Y292ZXJQYWdlOzMyNDAwNzM2ODtBUzo2MDgzNjQyNjIzNDI2NTdAMTUyMjA1Njc1MTU4Mw%3D%3D&el=1_x_3&_esc=publicationCoverPdf)] Martin Schepers, Matteo Giuberti, and Giovanni Bellusci **Xsens MVN: Consistent Tracking of Human Motion Using Inertial Sensing** Technical report, 2018. DOI: [**10.13140/RG.2.2.22099.07205**](https://doi.org/10.13140/RG.2.2.22099.07205)

[[2](https://hal.archives-ouvertes.fr/IBISC/hal-01971017)] Insaf Ajili, Zahra Ramezanpanah, Malik Mallem, Jean-Yves Didier **Expressive motions recognition and analysis with learning and statistical methods** Multimedia Tools and Applications 78(12):16575--16600, June 2019. DOI: [**10.1007/s11042-018-6893-5**](https://doi.org/10.1007/s11042-018-6893-5)

[[3](https://github.com/evraplatform/XEM-dataset/blob/main/1Jourlin-Roussel.pdf)] Alice Jourlin, [**Interactions Homme-NAO à travers
des gestes emprunts d’émotions (in French)**](https://github.com/evraplatform/XEM-dataset/blob/main/1Jourlin-Roussel.pdf) Mémoire de stage RVSI 2018.


