                                           ***Welcome to the Warfarin_Dose_prediction wiki!***

***A. Problem Introduction:***

Warfarin is an affordable and effective blood thinner that has been used widely for many years in medical treatments. It helps prevent and treat blood clots in patients with various health issues, such as heart valve replacements, irregular heartbeats, and joint replacement surgeries. However, finding the right dosage for each patient can be difficult, as there is a small margin for error and people's needs can vary greatly.

During the first few weeks of treatment, it's common for patients to receive too much warfarin. If the dosage isn't correct, it can either fail to prevent blood clots or cause a higher risk of bleeding. As a result, doctors typically use a trial-and-error approach to find the best dosage for each patient. This process requires regular check-ups and adjustments, which can lead to increased use of healthcare services. [1]. 

In numerous studies on warfarin, researchers have previously established a correlation between the necessary warfarin dose and a few crucial variables.

In order to identify the therapeutic warfarin dose during the initiation period, we will investigate the warfarin dose-response relationship using machine learning approaches. 

[1] International Warfarin Pharmacogenetics Consortium. "Estimation of the warfarin dose with clinical and pharmacogenetic data." New England Journal of Medicine 360.8 (2009): 753-764.

***B. Dataset Access***

The dataset meets the following criteria for machine learning use in this class:

(1) the raw dataset is freely accessible online,
(2) the raw dataset requires data cleaning (i.e., missing values, a mix of categorical and numeric features),
(3) the dataset supports regression analysis, classification analysis, and clustering analysis,
(4) the related analysis & results are accessible from the online literature

The dataset comes from the literature (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2722908/), which provides the following description:

"The International Warfarin Pharmacogenetics Consortium comprises 21 research groups from 9 countries and 4 continents. The research groups contributed clinical and genetic data for a total of 5700 patients who were treated with warfarin. These data were curated (i.e., collected, formatted, and subjected to quality control) by staff at the Pharmacogenetics and Pharmacogenomics Knowledge Base (PharmGKB, [www.pharmgkb.orgLinks to an external site.](http://www.pharmgkb.org/)) and by members of the consortium."

The data can be downloaded from the official PharmGKB website: [https://www.pharmgkb.org/downloadsLinks to an external site.](https://www.pharmgkb.org/downloads), please follow steps below to derive the original data:

Step 1: direct to [https://www.pharmgkb.org/downloadsLinks to an external site.](https://www.pharmgkb.org/downloads)

Step 2: search keyword: International Warfarin Pharmacogenetics Consortium (IWPC)

Step 3: Click "IWPC Data Set" to download the data, which is excel format

C. Dataset, Feature variables and Target Output

The excel file comprises of all features and target warfarin dose label for all patients, with sample columns as follows:

In this project we will only include the following features variables in data analysis, and exclude the remaining columns in excel file:

| Variable | Column Name                                        | Description                                                          | Data Type | Unit Of Measure | Unit Of Measure Type |
|----------|----------------------------------------------------|----------------------------------------------------------------------|-----------|----------------|----------------------|
| Feature 1| Gender                                             | Male, Female or not known = -99                                      | character |                |                      |
| Feature 2| Race (Reported)                                     | Self-reported information.                                           | character |                |                      |
| Feature 3| Age                                                | Binned age reported in years (0 - 9, 10 - 19, 20 - 29, 30 - 39, 40 - 49, 50 - 59, 60 - 69, 70 - 79, 80 - 89, 90+) | number    |                |                      |
| Feature 4| Height (cm)                                        | Reported in centimeters                                               | number    | cm             | Height               |
| Feature 5| Weight (kg)                                        | Reported in kilograms                                                 | number    | kg             | Mass                 |
| Feature 6| Diabetes                                           | yes = 1, not present = 0 or not known = NA                            | character |                |                      |
| Feature 7| Simvastatin (Zocor)                                | yes = 1, not present = 0 or not known = NA                            | character |                |                      |
| Feature 8| Amiodarone (Cordarone)                             | yes = 1, not present = 0 or not known = NA                            | character |                |                      |
| Feature 9| INR on Reported Therapeutic Dose of Warfarin        | International Normalized Ratio on the Therapeutic Dose of Warfarin Reported Above | number    |                |                      |
| Feature 10| VKORC1 genotype: -1639 G>A (3673); chr16:31015190; rs9923231; C/T | A/A, A/G, G/G or NA                                                   | character |                |                      |
| Target   | Therapeutic Dose of Warfarin                        | Dose given in milligrams/week                                         | number    | mg/week        | Mass per Unit Time    |


Make sure the column 'Therapeutic Dose of Warfarin' should not be used as features when training machine learning algorithms.

***D. Regression or Classification***

The dataset supports the following machine learning problems

- ***(1) Regression:*** The raw output variable ('Therapeutic Dose of Warfarin') is numeric variable. If you directly use the variable as the output of your machine learning algorithms, you can train regression models on features for warfarin dose prediction.

- ***(2) Classification:*** as proposed in this [paperLinks to an external site.](https://www.hindawi.com/journals/cmmm/2015/560108/), the raw output variable ('Therapeutic Dose of Warfarin') can also be converted into binary classes. The first class contains patients who require doses of >30 mg/wk (high required dose (HRD)) and the second class contains the patients who need doses of ≤30 mg/wk (low required dose (LRD)).D. Regression or Classification

