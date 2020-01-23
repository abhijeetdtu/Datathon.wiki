
1.	Introduction (3-5 sentences)

What are you attempting to do? Why is it worth doing? 

To create a model that uses data from the first 24 hours of intensive care to predict patient survival. This data is part of a growing global effort and consortium spanning Argentina, Australia, New Zealand, Sri Lanka, Brazil, and more than 200 hospitals in the United States. The model helps the hospital in better risk assessment and provide better intensive care facility for those patients and help save more lives.



2.	Related Work (10-30 sentences)

Review of related work on the project you are trying to do. Survey at least one paper on the topic before proposing your own solution (note: your solution can be the same as explained in the related work paper)

A similar research was done on Survival Analysis with primary objective of monitoring these observations is to obtain a better estimate of the time of occurrence of a particular event of interest.One of the main challenges in such time to event data is the presence of censored data. There are various mechanisms to handle censored data before we proceed on to modelling.




A similar research was done to create a model to identify patients at high risk of death in the Emergency department. This study includes all patients admitted to the hospital via the ED during 1 year starting from October 2009. Patients remaining in the ED for more than 24 h before being discharged home and patients who died in ED were rated as hospital admissions.

Study data was collected by triage ED staff from paper medical records and was entered into a study database by research staff. Data included age, gender, time of admission, cause of admission (APACHE II diagnostic category) as established by the ED nurse, vital sign measurements etc. The choice of variables and their weight may be based on clinical experience and intuition. To make scores easier to calculate, simplified correlations between pathological vital signs and outcome are used. Several variables were transformed before inclusion in the analysis.

The model was based on a multivariable logistic regression for the probability of death during the hospital stay. Measures are reported for the final model as the average over all permutations. Bootstrapping was used as the validation method, since no external data source was available.

In comparison with patients with respiratory problems, patients admitted for cardiovascular or neurological problems or trauma had a lower risk of death and patients with gastrointestinal or non-specified problems had a higher risk of death

The model performs better than a non-systematic assessment and may facilitate more rapid identification and commencement of treatment of patients at risk of an unfavorable outcome.



3.	Project Topic and Proposed Solution (10-30 sentences)

Explain what you are going to do and how you are going to do it. Which techniques will you use? Which data set will be used? How will you measure performance? What will be the final result?

WiDS Datathon
Dataset used: https://www.kaggle.com/c/widsdatathon2020/data

The dataset provided has 91k observations and 186 features. The first task would be to go the data and understand the features and perform data cleaning/pre-processing (resolving issues with missing data/outliers). Once the relationship among variables is obtained, we proceed with Finding the correlation among variables, and coming up with an initial hypothesis. Feature selection can be used to prioritize the variables.

Different models (Logistic, RandomForest, SVM) can be run on the dataset and bootstrapping method can be used for model evaluation. ROC curves and confusion matrix can be used to find the model performance and decide on the best model. The selected model can be used on the Test dataset to make predictions.

The final result will be a set of predictions based on the model selected earlier for the test dataset.

4.	Project Timeline (fill in this table, no additional text required)
 
Provide a timeline of how you plan to accomplish your goals. The due dates for project progress report and final reports should provide guidance for organizing your work. 

	Date	Milestone achieved
1		
2		
3	Feb 20  	Project at least 50% done, project progress report due
4		
		
		
..	Apr 20	Project Complete, final report due

5.	Team Roles and Contributions (fill in the table, no additional text required)
Define clear roles and contributions for each member of the team (if applicable). Grade distribution is up to the discretion of the instructor, so try to make these as clearly defined as possible.

	Team Member Name (800 id)	Responsible For
1		
2		

6.	References (provide any background references)

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4477719/
