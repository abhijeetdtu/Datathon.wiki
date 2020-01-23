https://arxiv.org/pdf/1708.04649.pdf

![image](https://user-images.githubusercontent.com/6872080/72944626-71d55480-3d47-11ea-95ba-8e25a9b74216.png)

![image](https://user-images.githubusercontent.com/6872080/72944968-8bc36700-3d48-11ea-923d-b15690112674.png)

* It should be noted that when
the time to event of interest follows a specific distribution, nonparametric methods are
less efficient compared to the parametric methods.
    - **Parameteric**
        - The commonly used distributions in parametric censored regression models are: normal, exponential,weibull, logistic, log-logistic and log-normal. 
        - ![image](https://user-images.githubusercontent.com/6872080/72946277-8405c180-3d4c-11ea-82a9-0c733792e062.png)
        - **Weibull Distribution**: The Weibull model, which is characterized by two parameters λ > 0 and k > 0, is the most widely used parametric distribution for survival
problem 
    - **Non-Parameteric**

**For stats methods**
* Kaplan-Meier (KM) method, 
* Nelson-Aalen estimator (NA) 
* Life-Table (LT) method
    - subjects in the data are grouped into some interval periods according to the time, or if the number of subjects is very large, or when the study is for
a large population, the Life Table (LT) analysis [Cutler and Ederer 1958] will be a
more convenient method.

* cox hazard
    - OSCAR-Cox
* log rank
* bayesian model


For **ML methods** to be used

* survival trees, 
    - recursively partition the data based on a particular splitting criterion, and the objects that are
similar to each other based on the event of interest will be placed in the same node.

* Bayesian methods, 
* neural networks and
* support vector machines,

* active learning, 
* transfer learning and 
    - Useful when less data
    - regularized Cox PH model
* multi-task learning

* random Survival Forests

* Deep Surv
* Evolutionary Algorithms
    -https://www.sciencedirect.com/science/article/pii/S0303264706000463