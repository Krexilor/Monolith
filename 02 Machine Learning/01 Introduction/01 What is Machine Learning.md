# What is Machine Learning

Machine learning (ML) is building programs that **learn their behavior from data** instead of following rules a programmer wrote by hand.

## Rules versus learning

A spam filter written with rules (`if the subject contains "free money" then spam`) breaks as soon as spammers change their wording. A learned filter is shown thousands of emails already labeled spam or not spam, and finds the patterns itself.

```mermaid
flowchart LR
	subgraph TP["Traditional programming"]
		direction LR
		A1["Data"] --> C1["Program with hand-written rules"]
		B1["Rules"] --> C1
		C1 --> D1["Answers"]
	end
	subgraph ML["Machine learning"]
		direction LR
		A2["Data"] --> C2["Learning algorithm"]
		B2["Answers (labels)"] --> C2
		C2 --> D2["Model (the learned rules)"]
	end
```

A classical formal definition (Tom Mitchell): a program learns from experience **E** on a task **T**, measured by performance **P**, if its performance on T improves as it gets more experience E. For the spam filter:

| Part          | Spam filter                             |
| ------------- | --------------------------------------- |
| Task T        | Classify an email as spam or not        |
| Experience E  | Emails labeled by users                 |
| Performance P | Fraction of emails classified correctly |

## AI, ML, and deep learning

```mermaid
flowchart TB
	subgraph AI["Artificial intelligence: machine doing tasks that need intelligence"]
		subgraph ML["Machine learning: learning from data"]
			DL["Deep learning: neural networks with many layers"]
		end
	end
```

The terms as nested, not interchangeable.

## Types of machine learning

| Type          | Training data                             | Goal                               | Example                         |
| ------------- | ----------------------------------------- | ---------------------------------- | ------------------------------- |
| Supervised    | Inputs with correct outputs (labels)      | Predict the output for new inputs  | Predict house price from size   |
| Unsupervised  | Inputs only, no labels                    | Find structure in the data         | Group customers by behavior     |
| Reinforcement | Rewards and penalties from an environment | Learn actions that maximize reward | Control a robot or a game agent |

## Supervised learning

The model learns a mapping from an input $x$ to an output $y$ using examples where the right answer is known. There are two kinds, defined by the output.

|                    | Regression                                 | Classification                                       |
| ------------------ | ------------------------------------------ | ---------------------------------------------------- |
| Output              | A number from an infinite range of values  | One of a small, fixed set of categories              |
| Example            | House price, temperature, tomorrow's sales | Spam or not, tumor benign or malignant, digit 0 to 9 |
| Typical algorithms | Linear regression                          | Logistic regression, neural networks, decision trees |

> [!TIP]
> Quick test: if the answer is a quantity you could measure with a ruler or a scale, it is regression. If it is a label you would pick from a menu, it is classification.

## Unsupervised learning

There are no correct answers in the data. The algorithm looks for structure by itself.

| Task                     | What it does                        | Example                                 |
| ------------------------ | ----------------------------------- | --------------------------------------- |
| Clustering               | Groups similar data points          | News articles grouped by topic          |
| Anomaly detection        | Finds unusual data points           | Flagging a fraudulent transaction       |
| Dimensionality reduction | Compresses many features into fewer | Visualizing high-dimensional data in 2D |

## Training and inference

| Phase     | What happens                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------- |
| Training  | The algorithm adjusts the model's parameters to fit the training data. Slow, done once or periodically. |
| Inference | The trained model makes predictions on new inputs. Fast, done constantly.                               |

The model is judged on data it has **not** seen during training, because the goal is to generalize, not to memorize.

## A typical workflow

```mermaid
flowchart LR
	A["Define the problem"] --> B["Collect and prepare data"]
	B --> C["Choose and train a model"]
	C --> D["Evaluate on unseen data"]
	D --> E["Deploy"]
	E --> F["Monitor"]
	D -.->|"not good enough"| B
	F -.->|"data changes"| B
```

Most real effort goes into the data steps, not the model.
