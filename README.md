# -Data-201-Final-Project

## Spam or Non-Spam: Protecting Your Emails

This is the repository on the final project for Data 201.  

Data Source link: https://archive.ics.uci.edu/dataset/94/spambase

Using data provided by the UCI Machine Learning Repository, this project classifies emails as spam or not spam. Using neural networks, all accuracy metrics exceed 90%, with recall scores around 90%. The baseline model, which is a logistic regression model, performs slightly worse than the final model but uses less GPU. Therefore, the most practical model is the baseline (logistic regression) model. Before deploying this in the real world, it is imperative to train this model on a modern sample. 

| Model    | Accuracy | Recall |
|----------|:--------:|:------:|
| Baseline |  0.9261  | 0.8989 |
| Final    |  0.9370  | 0.9081 |

