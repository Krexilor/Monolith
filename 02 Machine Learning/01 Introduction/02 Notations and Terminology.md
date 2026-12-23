## Symbols

| Symbol | Meaning |
|---|---|
| $x$ | Input variable, also called a **feature** |
| $y$ | **Target**: the true output (the label) |
| $\hat{y}$ | **Prediction**: the model's estimate of $y$ ("y hat") |
| $m$ | Number of training examples |
| $n$ | Number of features |
| $(x^{(i)}, y^{(i)})$ | The $i$-th training example |
| $x_j^{(i)}$ | Feature $j$ of the $i$-th training example |
| $w$, $b$ | **Parameters**: weight (or weights) and bias |
| $f_{w,b}(x)$ | The model: takes $x$, returns the prediction $\hat{y}$ |
| $J(w,b)$ | **Cost function**: how wrong the model is over the whole training set |
| $\alpha$ | Learning rate (used in gradient descent) |
| $\lambda$ | Regularization parameter |

Conventions:

- Lowercase letters are scalars (single numbers) or vectors. Vectors are written bold, $\mathbf{w}$ and $\mathbf{x}$, once there is more than one feature.
- The superscript in parentheses is an **index into the training set**, not an exponent. $x^{(2)}$ is the second example, while $x^2$ is $x$ squared.
- The subscript picks a **feature** within one example.

## A worked example

Predicting house price (in thousands of dollars) from size in square feet. The numbers are made up.

| $i$ | Size $x^{(i)}$ | Price $y^{(i)}$ |
| --- | -------------- | --------------- |
| 1   | 1000           | 200             |
| 2   | 1500           | 280             |
| 3   | 2000           | 400             |

- $m = 3$ and $n = 1$.
- $x^{(2)} = 1500$ and $y^{(2)} = 280$.
- A simple linear model: $f_{w,b}(x) = wx + b$. For $w = 0.2$ and $b = 0$, the prediction for the first house is $\hat{y}^{(1)} = 0.2 \cdot 1000 + 0 = 200$.

With several features the model becomes $f_{\mathbf{w},b}(\mathbf{x}) = \mathbf{w} \cdot \mathbf{x} + b$, where $\cdot$ is the dot product.

## Notation versus Python

| Math | NumPy |
|---|---|
| Training set of $m$ examples and $n$ features | `X` with shape `(m, n)` |
| $m$ | `X.shape[0]` |
| $n$ | `X.shape[1]` |
| $\mathbf{w} \cdot \mathbf{x} + b$ | `np.dot(w, x) + b` |
| $x^{(1)}$, the first example | `X[0]` |

> [!WARNING]
> Math notation counts from **1**, Python counts from **0**. $x^{(1)}$ is `X[0]`. Off-by-one mistakes between a formula and its code are very common.

## Vocabulary

| Term | Meaning |
|---|---|
| Feature | An input variable used to make a prediction |
| Target / label | The correct output the model should predict |
| Training set | The examples the model learns from |
| Model | A function with adjustable parameters that maps inputs to predictions |
| Parameters | Values the algorithm **learns** during training ($w$, $b$) |
| Hyperparameters | Values **you choose** before training ($\alpha$, $\lambda$, number of layers) |
| Loss | The error on a **single** example |
| Cost | The loss averaged over the **whole** training set |
| Training | Fitting the parameters to the data |
| Inference | Using the trained model to predict |

> [!NOTE]
> "Loss" and "cost" are used loosely in the wild, and some sources swap them. In these notes, loss is per example and cost is the average over the training set.