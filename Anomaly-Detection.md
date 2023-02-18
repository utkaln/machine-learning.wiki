* This algorithm follows principle of **Normal Distribution** aka **Gaussian Distribution**
* The algorithm identifies data elements that is outside the boundary of high probability thus detecting anomalies
* Useful to detect any new type of defect without seeing the faulty sample data
* It is important to carefully choose features as it is unsupervised, hence choose features to be Gaussian distribution type
* Simple way to remember is to choose the threshold to 5% and consider `p(x) > 5%` as good and `p(x) < 5%` is anomaly

## Gaussian Distribution (Normal Distribution)

<img width="375" alt="Screen Shot 2023-02-17 at 9 51 48 PM" src="https://user-images.githubusercontent.com/30515738/219827980-e0911649-6241-45ec-a45e-ac4ec9e9cf0f.png">

<img width="425" alt="Screen Shot 2023-02-17 at 9 52 29 PM" src="https://user-images.githubusercontent.com/30515738/219828011-1edd3a36-285e-4ae3-83b5-63007fcfbc92.png">

Where

<img width="337" alt="Screen Shot 2023-02-17 at 9 53 39 PM" src="https://user-images.githubusercontent.com/30515738/219828070-277fe5d3-d604-49e7-a527-073d59e77902.png">




### Feature Selection Criteria
* Draw a histogram to find if the feature follows Gaussian Distribution
* If the feature does not appear Gaussian, try to transform to make it Gaussian. Example - try `log(x)` or `log(x+c)` or `sqrt(x)`
* Python way of drawing quick histogram `plt.hist(np.log(x+0.001), bins=50, color=red)`
* If still any data is found under normal distribution but the actual value is anomaly, then try looking for a different feature that can put this dataset outside the normal distribution

