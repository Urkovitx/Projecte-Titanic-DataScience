# Projecte: Predicció de la Supervivència al Titanic

## 1. Resum del Projecte

L'objectiu d'aquest projecte és analitzar les dades dels passatgers del Titanic per construir un model de machine learning capaç de predir si un passatger hauria sobreviscut o no al naufragi. A través d'una anàlisi exploratòria detallada i l'enginyeria de característiques, es busca identificar els factors clau que van determinar la supervivència.

2. Anàlisi Exploratòria de Dades (EDA)
El procés d'anàlisi va seguir una exploració seqüencial per entendre les relacions entre les diferents variables i la taxa de supervivència.

2.1. Càrrega i Inspecció Inicial
El primer pas va ser carregar el dataset (train.csv) i realitzar una inspecció inicial amb .head() i .info() per verificar la correcta càrrega de les dades, els tipus de variables i la presència de valors nuls.

2.2. Anàlisi de Variables Demogràfiques Clau
Es va aprofundir en les característiques principals dels passatgers per trobar patrons inicials:

Classe Social (Pclass): Es va analitzar la distribució de passatgers per classe social. La majoria dels passatgers viatjaven en tercera classe, la qual cosa suggereix una forta segmentació socioeconòmica a bord.

Sexe (Sex): L'anàlisi va mostrar un nombre superior de passatgers homes que dones. Aquesta variable va resultar ser un predictor fonamental, com es va confirmar més endavant.

Relació Sexe-Classe: Es va creuar la informació de sexe i classe, observant la distribució d'homes i dones en cadascuna de les tres classes.

2.3. Anàlisi de la Supervivència
L'anàlisi es va centrar en la variable objectiu (Survived) per entendre els factors més determinants:

Taxa de Supervivència General: Es va calcular el nombre total de supervivents i morts per establir una línia base.

Supervivència per Sexe i Classe: Mitjançant taules dinàmiques (pivot_table) i tabulacions creuades (crosstab), es va confirmar la hipòtesi de "dones i nens primer". Les dones de primera i segona classe van tenir les taxes de supervivència més altes, mentre que els homes de tercera classe van tenir les més baixes.

2.4. Anàlisi Detallada de Característiques (Feature Drills)
Es va realitzar una investigació profunda de variables específiques per extreure més informació:

Edat (Age): Es va analitzar la distribució d'edat dels passatgers. Es van gestionar els valors nuls i es va estudiar com l'edat, especialment ser un nen, influïa en la supervivència.

Cabina (Cabin) i Coberta (Deck): Tot i la gran quantitat de valors nuls, es va extreure la lletra de la coberta a partir de la cabina. Aquesta nova característica va ajudar a correlacionar la ubicació física al vaixell amb la supervivència.

Port d'Embarcament (Embarked): Es va analitzar la distribució de passatgers segons el seu port d'origen.

Viatjar Sol (Alone): Es va crear una nova variable booleana per identificar els passatgers que viatjaven sols, combinant les columnes de germans/esposes (SibSp) i pares/fills (Parch).

3. Enginyeria de Característiques i Modelatge
A partir de les conclusions de l'EDA, es va preparar el dataset per al modelatge:

Gestió de Nuls: Es van imputar els valors nuls restants en columnes com Age i Embarked.

Transformació de Categòriques: Les variables com Sex, Embarked i Deck van ser convertides a format numèric mitjançant One-Hot Encoding.

Model Seleccionat: (Aquí expliques el model que vas triar, per exemple: "Es va optar per un RandomForestClassifier per la seva robustesa...")

4. Resultats i Conclusions
El model final va aconseguir una precisió (accuracy) del 80% en el conjunt de dades de test.

Factors Clau de Supervivència: L'anàlisi i el model confirmen que el sexe, la classe social i l'edat van ser els factors més determinants per sobreviure al naufragi.

Conclusions: Aquest projecte demostra com, a través d'un procés estructurat d'anàlisi de dades i enginyeria de característiques, és possible construir un model predictiu funcional i extreure conclusions històricament rellevants.

5. Com Executar el Projecte
Clona aquest repositori: git clone [URL_DEL_TEU_REPOSITORI]

Instal·la les dependències: pip install -r requirements.txt


Executa el Jupyter Notebook: Titanic_Project_EDA.ipynb
