* **EDA**
  - Find out which distribution fits the data at hand
    - This is be used to decide, for statistical methods, which type of methods - parameteric, non-param can be used

* **Modeling**
  - Most likely have to build an ensemble method
  - Try and combine Stats model with ML model ?
    - For Parametric Modelling
      - what ever theoretical distribution is fitting
      - maximum-likelihood estimation (MLE) method [Lee and Wang 2003] can be used to estimate the parameters for these models. 
  - A lot of censored data therefore we would need methods which can handle that scenario 
    - Apparently Machine Learning Models are not feasible when large number of censored records



* **Schedule**
     - EDA
     - Feature Engineering
        - Feature reduction/ PCA / Clustering
     - Model Selection
        - Based on EDA and Feature engineering will see which models are most relevant
      - Idea will be to combine multiple models to create an ensemble method
        - Maybe combine statistical models with ML models
        - Goal is to have high accuracy in Kaggle leader board on the test data
     - Post Hackathon Submission
        - Evaluate External Data feasibility
        - Rethink model built already and see if we can improve or replace it