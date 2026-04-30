---
aliases: f8d63ea9-571c-4fe7-8dd2-4ac5f097a626
modified: 2026-02-09 20:58:24
---
# Data loading
```python
pandas.read_csv()
```

# Pre-processing
## Numerical Data
Numerical data such as continues (float) and integer can be processed as is

## Ordinal Data
Ordinal data is data that has a scale but isn't not numerical
**Examples:** ("severe", "mild", "early-stage") or ("very satisfied", "satisfied", "neutral", "dissatisfied", "very dissatisfied")

## Nominal Data
"HTTP", "HTTPs", "DNS", "SMTP"  -->  One-hot encoding
**Function to preform** this `pandas.dummy_....`
```python
from sklearn import preprocessing

label_encoder = preprocessing.LabelEncoder()
iris_data['Species'] = label_encoder.fit_transform(iris_data['Species'])
```
### Logic

| Protocol (5th) | HTTP | HTTPs | DNS | SMTP |     |
| -------------- | ---- | ----- | --- | ---- | --- |
| HTTP           | 1    | 0     | 0   | 0    |     |
| HTTPS          | 0    | 1     | 0   | 0    |     |
| DNS            | 0    | 0     | 1   | 0    |     |
| SMTP           | 0    | 0     | 0   | 1    |     |
| DNS            | 0    | 0     | 1   | 0    |     |
| HTTPS          | 0    | 1     | 0   | 0    |     |
| SMTP           | 0    | 0     | 0   | 1    |     |

### Correlation
> <mark style="background: #FF5582A6;">Since data correlations tend to create false associations in reality we only require n-1 columns where n it the number of nominal data labels. Because a row of zeros might just mean it is none of the encoded options leaving only a singular option.
> Additional, if there is association such as X  |   Y   |  Z=X+2Y then we only we need to include 2 of the three variables into our data.</mark>

### Degrees of Freedom
x + y + z = 10

x and y
y and z
x and z

# NumPy Conversion
Convert data to a NumPy Array cuz its the optimal array for model training.
```python
#Convert input to numpy array
np_iris = iris_data.to_numpy()


#Separate feature and target variables. X data and Y data

# This is for Standardisation
X_data = np_iris[:,0:4]
Y_data=np_iris[:,4]
```

# Separate into Features and Target variables
Essentially separate the data into inputs and outputs
```python
#Separate feature and target variables. X data and Y data

X_data = np_iris[:,0:4]
Y_data=np_iris[:,4]
```

# Standardisation
Numerical data in each column will be using a different scale. Standardisation allows the model to better comprehend those differences in scale.
Data must be standardised for all feature columns
```python
#Create a scaler model that is fit on the input data.

# This is for Standardisation
scaler = StandardScaler().fit(X_data)

#Scale the numeric feature variables
X_data = scaler.transform(X_data)
```

> [!Question] Should outputs / targets be standardised
> Should Y be standardised?

## One Hot Encoding Where applicable for output data if catagorical
```python
Y_data = tf.keras.utils.to_categorical(Y_data,3)
```

# Split Data into Training and Testing
Your data (X,y) is just NumPy arrays at the end:
         X: input features (2D float)  --> rows: samples / columns: features
         y: class labels (1D int)  --> for N class, {0,1,2,...,N-1}

Split your data:  (X,y) --> (X_train, y_train), (X_test, y_test)

**Two ways to split data:**
- 80:10:10 training, validation, testing
- 90:10 training: testing where the model handles the validation within the data
```python
#Split training and test data

X_train,X_test,Y_train,Y_test = train_test_split( X_data, Y_data, test_size=0.10)
  
print("\nTrain Test Dimensions:\n------------------------------------")
print(X_train.shape, Y_train.shape, X_test.shape, Y_test.shape)
```
# Model Architecture
## Declare Model
```python
#Create a sequencial model in Keras

model = tf.keras.models.Sequential()
```
## Determine Layer Parameters
### Number of classes in target variables
```python
#Number of classes in the target variable

NB_CLASSES=3
```
## Layers
### Determine layer features
These are parameters such as  layer name, activation function, number of nodes, number of input variables
#### Input Layer
This is the first layer, it is viable for keras but it isn't always the case for every library.
```python
#Add the first hidden layer

model.add(keras.layers.Dense(128,                    #Number of nodes
                             input_shape=(4,),       #Number of input variables
                              name='Hidden-Layer-1', #Logical name
                              activation='relu'))    #activation function
```
#### Hidden Layers
These are the intermediary layers before the output. This have their own activation function when receiving data from nodes from the previous layer.
Hidden (intermediate) Layers: 2 layer
```python
#Add a second hidden layer

model.add(keras.layers.Dense(128,
                              name='Hidden-Layer-2',
                              activation='relu'))
```
#### Output Layer
nodes in output layer:
- Categorical (multi-class) clf: 2+ class  -->   N_cls = N_nodes
- Binary clf: 2 class                      -->   1 node

```python
#Add an output layer with softmax activation

model.add(keras.layers.Dense(NB_CLASSES,
                             name='Output-Layer',
                             activation='softmax'))
```
## Model Compilation
```python
#Compile the model with loss & metrics

model.compile(loss='categorical_crossentropy',
              metrics=['accuracy'])

#Print the model meta-data
model.summary()
```

# Training
## Hyper Parameters

### Verbosity
See progress
### Batch Size
How many samples are used in a single iteration
### EPOCHS
The total number of times the data is ran through the ANN
### Learning Rate
> Think about it as the step size.
> Smaller steps are better. Learning rate should be at most 0.1 and at least 0.001

### Optimiser
#### Variables
step size: 0.001
beta1 = 0.9
beta1 = 0.99

beta1 and beta2 are based on extensive research.

### Validation Split 
if validation split is 20%, that means 20% of the data will be used for validation after each epoch. With big data sets, this should generally be 10%


# Evaluation Criteria

Train your model on pair (X_train, y_train)
Evaluate/test your odel on "X_test" to get "y_test_pred"
Compare "y_test" and "y_test_pred" to find some scores ("accuracy", "recall", "precision", "F1-score") --> Confusion
## Acurracy
Accuracy:  
$(TP+TN)/(TP+TN+FP+FN)$
## Recall
Recall (sensitivity) (measure performance over the actual positive cases) 
$(TP)/(TP+FN)$
## Precision
Precision (measure performance over your alarm cases): 
$TP/(TP+FP)$
## F1 score
> F1 score is considered an accuracy alternative. It is close to accuracy if data is balanced. F1 is more conservative / pessmistic while accuracy is over optimistic. F1 score is important for critical situation where a wrong/ arlarming ready being misinterpreted could be costly.

For Balanced Data F1 score is relatively close to accuracy

F1-Score (special avg. of Recall and Precision): (2*Recall*Precision)/(Recall+Precision)
F1-Score: handles class imbalance problem

F1-score (micro) vs F1.score (macro)
# Training and Test process outline
   -> For each fold:
      -> Train your model on pair (X_train, y_train)
      -> Evaluate/test your odel on "X_test" to get "y_test_pred"
      -> Compare "y_test" and "y_test_pred" to find some scores ("accuracy", "recall", "precision", "F1-score") --> Confusion
      -> Accuracy:  (TP+TN)/(TP+TN+FP+FN)
      -> Recall (sensitivity) (measure performance over the actual positive cases):    (TP)/(TP+FN)
      -> Precision (measure performance over your alarm cases): TP/(TP+FP)
      -> F1-Score (special avg. of Recall and Precision): (2*Recall*Precision)/(Recall+Precision)
      -> F1-Score: handles class imbalance problem

For each epoch e from 1 to 100
	for each i-th batch from 1 to 10
		y_train_pred <-- apply_forward_prop(X_Train)
		Error (computed by loss function) <-- diff(y_train, y_train_pred)
		apply_backprop() // backpropagation of Error!  --> weights are updates

## Confusion table
> Confusion table is best for binary classification

How to implement comfusiontables:
For ML _> full data set in one go
for DL -> Good at processing in batches

Modifies edge weights and biases




# Things I've yet to properly add
Grand True Positive

80 -> 64 -> 32 -> 10


LR
Epoch: 100

640 -> 64*10

Batchsize: 32, 64
L2-regularizaiton (optional)



For each epoch e from 1 to 100
	for each i-th batch from 1 to 10
		y_train_pred <-- apply_forward_prop(X_Train)
		Error (computed by loss function) <-- diff(y_train, y_train_pred)
		apply_backprop() // backpropagation of Error!  --> weights are updates
