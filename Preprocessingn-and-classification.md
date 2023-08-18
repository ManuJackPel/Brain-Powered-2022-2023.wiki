# Preprocessing 

In order to create an algorithm that can successfully classify motor movement and/or motor imagery, the data must first be processed in such a way that the model can identify its contents. Firstly, we create the data structure: channels x samples x trials for the two classes:

```ruby # Trial Data
# task_data = pd.read_csv('../eventide_data/manumm/BaseReport_Manu_2.csv', skiprows=8, index_col=None)
task_data = pd.read_csv('../eventide_data/manumm/BaseReport.csv', skiprows=8, index_col=None)
task_data.rename(columns={"Trial Number" : 'trial number', "Hand Condition": 'condition'}, inplace=True)
# task_data['condition'] = task_data['condition'].str.rstrip("'")
# task_data['trial number'] = task_data['trial number'].str.strip("'")

# Extract the condition list
trial_condition = np.array(task_data['condition'].apply(int))

# Read the raw data
raw_data = pd.read_csv('../eventide_data/manumm/SignalData_Manu-MM.csv', delimiter='\t', skiprows=1)
# raw_data = pd.read_csv('../eventide_data/manumm/SignalData_Manu_2.csv', delimiter='\t', skiprows=1)
raw_data.reset_index(inplace=True)
new_data_cols = raw_data.columns
raw_data.columns = ['Timestamp', 'Fp1', 'Fp2', 'F3', 'F4', 'C3', 'C4', 'P3', 'P4', 'O1', 'O2', 'F7', 'F8', 'T3', 'T4', 'T5', 'T6', 
                    'Fz', 'Cz', 'Pz', 'Hardware timestamp', 'marker', 'marker time', 'marker type', 'bs1']

# raw_data.columns = ['Timestamp', 'Fp1', 'Fp2', 'F3', 'F4', 'C3', 'C4', 'P3', 'P4', 'O1', 'O2', 'F7', 'F8', 'T3', 'T4', 'T5', 'T6', 
#                     'Fz', 'Cz', 'Pz',  'marker', 'marker time', 'marker type', 'bs1']

# Get the indices for start and finish
task_start_index = raw_data[raw_data['marker type'].isin(['trial'])].index
task_end_index = raw_data[raw_data['marker type'].isin(['Pause'])].index

trial_data ={
    'cl1' : [],
    'cl2' : [],
}

for trial, (start, end, _class) in enumerate(zip(task_start_index, task_end_index, trial_condition)):
    interval = raw_data[start:end]
    interval = interval.drop(columns=['Timestamp', 'Hardware timestamp', 'bs1', 'marker', 'marker time', 'marker type'])
    # interval = interval.drop(columns=['Timestamp',  'bs1', 'marker', 'marker time', 'marker type'])
    interval.reset_index(drop=True, inplace=True)

    if _class == 0:
        trial_data['cl1'].append(interval[0:820])
    else:
        trial_data['cl2'].append(interval[0:820])

```

``` ruby with open('../eventide_data/manu_mm_1.pickle', 'rb') as f:
    base_report_one, raw_data_one = pickle.load(f)

    task_start_index = raw_data[raw_data['marker type'].isin(['trial'])].index
    task_end_index = raw_data[raw_data['marker type'].isin(['Pause'])].index

with open('../eventide_data/manu_mm_2.pickle', 'rb') as f:
    base_report_two, raw_data_two = pickle.load(f)

cl1 = 'class 1'
cl2 = 'class 2'

trials_raw = {
    cl1: [],
    cl2: [],
}

trials_filt = {
    cl1: [],
    cl2: [],
}

lower_bound = 0
upper_bound = 820
```



With the structure, applies a forward-backward filter using the `scipy.sosfilt` function. this prevents artifacts. Then, a butterworth filter is used between 8 - 15 Hz (mu band activity). 

``` ruby 

def get_trials_logvar(trials):
    trials_logvar = []
    for data_df in trials:
        logvar_df = data_df.apply(lambda x: np.log(x.var()), axis=0)
        trials_logvar.append(logvar_df)
    return trials_logvar

def bandpass(trials, lo, hi, sample_rate, filter_order=2):
    from scipy.signal import butter,  sosfiltfilt

    sos = butter(filter_order, [lo, hi], btype='band', fs=sample_rate, output='sos')

    # Applying the filter to each trial
    trials_filt = []
    for data_df in trials: 
        df_filt = data_df.apply(lambda x: sosfiltfilt(sos, x), axis=0)
        trials_filt.append(df_filt)
    return trials_filt


trials_logvar = {cl1: get_trials_logvar(trials_filt[cl1]),
                 cl2: get_trials_logvar(trials_filt[cl2])}

``` 


Afterwards, the filtered data is put trough a common spatial pattern algorithm (CSP) with the class we made. A common spatial pattern minimizes and maximizes the variance between the classes. The first and last component have the most variance, but you can use more for a higher accuracy. It then plots the first and last component of your dataset. This way you can asses whether your data has too much overlap. If so, you must train the participant more frequently in order to get better data. 

```ruby from _code.feature_extraction import CSP

trials_filt_matrix = {}
trials_filt_matrix[cl1] = np.array(trials_filt[cl1]).transpose(2, 1, 0)
trials_filt_matrix[cl2] = np.array(trials_filt[cl2]).transpose(2, 1, 0)

csp = CSP(trials_filt_matrix[cl1], trials_filt_matrix[cl2])
trials_csp = {
    cl1 : csp(trials_filt_matrix[cl1]),
    cl2 : csp(trials_filt_matrix[cl2]),
    }

trials_logvar_csp = {
    cl1: np.log(np.var(trials_csp[cl1], axis=1)),
    cl2: np.log(np.var(trials_csp[cl2], axis=1))
    }
plt.figure(figsize=(12,5))
x0 = np.arange(n_channels)
x1 = np.arange(n_channels) + 0.4

y0 = np.mean(trials_logvar_csp[cl1], axis=1)
y1 = np.mean(trials_logvar_csp[cl2], axis=1)

plt.bar(x0, y0, width=0.5, color='b', label='Class 1')
plt.bar(x1, y1, width=0.4, color='r', label='Class 2')

plt.xlim(-0.5, n_channels+0.5)

# The new ticks will be placed at the mid position of the two bars
bar_names = list(trials_logvar[cl1][0].index)
xticks_positions = x0 + 0.2  
plt.xticks(xticks_positions, bar_names, rotation='vertical')

plt.gca().yaxis.grid(True)
plt.title('log-var of each channel/component')
plt.xlabel('channels/components')
plt.ylabel('log-var')
plt.legend()

``

Finally, it applies a Log-Var function (logarithm of the variance) the we made. This is a standard scaling measure to even further maximize the differences between some classes. Sometimes, the variance will produce a value of 0. This produces an error in the np.log. Add a very small value to fix this error:

``` ruby def get_trials_logvar(trials):
    trials_logvar = []
    for data_df in trials:
        logvar_df = data_df.apply(lambda x: np.log(x.var()), axis=0)
        trials_logvar.append(logvar_df)
    return trials_logvar

def bandpass(trials, lo, hi, sample_rate, filter_order=2):
    from scipy.signal import butter,  sosfiltfilt

    sos = butter(filter_order, [lo, hi], btype='band', fs=sample_rate, output='sos')

    # Applying the filter to each trial
    trials_filt = []
    for data_df in trials: 
        df_filt = data_df.apply(lambda x: sosfiltfilt(sos, x), axis=0)
        trials_filt.append(df_filt)
    return trials_filt


trials_logvar = {cl1: get_trials_logvar(trials_filt[cl1]),
                 cl2: get_trials_logvar(trials_filt[cl2])}

```

# Classification

After all the preprocessing, we can finally train an algorithm. We used different models to check which one gave the highest accuracy. We recommend you use the `sklearn` library instead of writing your own algorithms. You can find the library via this link: https://scikit-learn.org/stable/supervised_learning.html#supervised-learning. You can also use k-fold cross validation, but this was not necessary for our implementation. 

The models that we used were:

- Support vector machine (SVM)
- K-nearest neighbors (KNN). This works the better when the data points have a lot of overlap
- Linear discriminant analysis (LDA). Is slower for online classification. We do not recommend this model due to its lack of optimization. 

The online classification works the same way, but the commands are sent through the TCP link to the drone. 

``` ruby # Splitting the frequency filtered signal into a train and test set
train = {cl1: trials_filt_matrix[cl1][:,:,0::2],
         cl2: trials_filt_matrix[cl2][:,:,:]}

test = {cl1: trials_filt_matrix[cl1][:,:,70:],
        cl2: trials_filt_matrix[cl2][:,:,70:]}

# Train the CSP on the training set only
csp = CSP(train[cl1], train[cl2])

# Apply the CSP on both the training and test set
train[cl1] = csp(train[cl1])
train[cl2] = csp(train[cl2])
test[cl1] = csp(test[cl1])
test[cl2] = csp(test[cl2])

# Select only the first and last components for classification
comp = np.array([0, -1])
train[cl1] = train[cl1][comp,:,:]
train[cl2] = train[cl2][comp,:,:]
test[cl1] = test[cl1][comp,:,:]
test[cl2] = test[cl2][comp,:,:]

# Calculate the log-var
train[cl1] = np.log(np.var(train[cl1], axis=1))
train[cl2] = np.log(np.var(train[cl2], axis=1))
test[cl1] = np.log(np.var(test[cl1], axis=1))
test[cl2] = np.log(np.var(test[cl2], axis=1))

```

```ruby from sklearn.svm import SVC
from sklearn.model_selection import cross_val_score
from sklearn.metrics import accuracy_score
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.neighbors import KNeighborsClassifier
# Concatenate the data for each class
train_data = np.concatenate((train[cl1], train[cl2]), axis=1)
test_data = np.concatenate((test[cl1], test[cl2]), axis=1)

# Reshape the data for SVM input
train_data = np.transpose(train_data)  # (trials, features)
test_data = np.transpose(test_data)  # (trials, features)

# Create target labels
train_labels = np.concatenate((np.ones(train[cl1].shape[1]), np.zeros(train[cl2].shape[1])))
test_labels = np.concatenate((np.ones(test[cl1].shape[1]), np.zeros(test[cl2].shape[1])))

# Train the SVM model using k-fold cross-validation
svm = SVC(kernel='linear')
lda = LinearDiscriminantAnalysis()
knn = KNeighborsClassifier(n_neighbors=3)
# scores = cross_val_score(svm, train_data, train_labels, cv=5, scoring='accuracy')  # Perform 5-fold cross-validation

# Fit the SVM model on the entire training data
svm.fit(train_data, train_labels)
lda.fit(train_data, train_labels)
knn.fit(train_data, train_labels)

# Predict labels for test and train data
svm_test_predictions = svm.predict(test_data)
lda_test_predictions = lda.predict(test_data)
knn_test_predictions = knn.predict(test_data)

svm_train_predictions = svm.predict(train_data)
lda_train_predictions = lda.predict(train_data)
knn_train_predictions = knn.predict(train_data)

# # Calculate accuracy score
svm_test_accuracy = accuracy_score(test_labels, svm_test_predictions)
lda_test_accuracy = accuracy_score(test_labels, lda_test_predictions)
knn_test_accuracy = accuracy_score(test_labels, knn_test_predictions)

svm_train_accuracy = accuracy_score(train_labels, svm_train_predictions)
lda_train_accuracy = accuracy_score(train_labels, lda_train_predictions)
knn_train_accuracy = accuracy_score(train_labels, knn_train_predictions)

print("SVM Accuracy (Test Data):", svm_test_accuracy)
print("LDA Accuracy (Test Data):", lda_test_accuracy)
print("KNN Accuracy (Test Data):", knn_test_accuracy)

# print("SVM Accuracy (Train Data):", svm_train_accuracy)
# print("LDA Accuracy (Train Data):", lda_train_accuracy)
# print("KNN Accuracy (Train Data):", knn_train_accuracy)

```


### Classifying without a valid command

Sometimes, a command can be given that does not correspond to the given movement. This is due to the accuracy of the model not being 100% accurate. When this happens, we visually inspect the data and set a threshold with an if-statement. The values far outside the reasonable rangers will still be classified this way. 
Hypothetically speaking, you could make a classifier for motor-movements and non-motor-movements, but we did not have time for this. 



