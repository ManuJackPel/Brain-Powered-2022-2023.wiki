## Background Terminology

In the context of Brain-Computer Interfaces (BCI), the process of transforming raw brain signals into meaningful commands involves several key steps: preprocessing, feature extraction, and classification. Preprocessing involves enhancing the quality of raw brain signals. Brain signals, especially EEG, will be extremely noisy. This noise can stem from muscle activity, eye movements or surrounding electronics. The goal is to improve the signal-to-noise ratio and ensure that subsequent stages work with the highest quality data. Feature extraction occurs after preprocessing, the purpose being to extract the relevant information from the processed signals. Brain signals contain a lot of data, but not all of it is useful for the task at hand. Feature extraction aims to identify and exttract the most important characteristics. In the context of EEG data this can include filtering for a specific band(alpha, gamma, mu activity) or transforming the data to a different domain, for example when using a fast fourier transform. Lastly, classification aims to take the extracted features and turn them into useful commands. Classification involves using models to categorize the extracted features into distinct classes or output, in our case the models are trained on labeled data. For instance, different patterns of brain activity could be classified as "move left," "move right," or "stay still."

## Pipeline Used

The pipeline used in the academic year of 2022-2023 was relatively simple. Participants were tasked with opening and closing their left and right hand. The mu band activity of these actions were taken. A common spatial pattern(CSP) was trained and the logarithmic variance was taken. The two CSP features with the highest variance were taken. We then made use of several classifiers including Support Vector Machines(SVM), Linear Discriminant Analysis(LDA) and K-Nearest Neighbhours(KNN). 

This pipeline was adapted from Dr. Marijn van Vliet. We recommend consulting his videos and source code for a better explanation. We will only indicate the main differences between his setup and ours. Notably, we use motor movements as opposed to motor imagery but this does not make much of a difference in the pipeline.

A link to the source code can be found [here](https://github.com/wmvanvliet/neuroscience_tutorials/blob/master/eeg-bci/3.%20Imagined%20movement.ipynb). And a link to the video lectures can be found below.

[![Dr. van Vliet's tutorial](https://img.youtube.com/vi/EAQcu6DLAS0/hqdefault.jpg)](https://www.youtube.com/watch?v=EAQcu6DLAS0)
