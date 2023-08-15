# Motor Imagery paradigm
(To train the motor imagery declassifier)
The experimental design was based on ''. The participant was instructed to clench either the right or left fist while resting their arms on the tabel in front of them. The following visual cues determined whether a right or left clench was to be performed: The appearance of either an 'L' or an 'R', or a randomly moving rhomboid with either its left or right corner filled, as can be seen in fig 1. The latter was to make  the algorithm more robust against artifacts such as eye-movements and blinking. 

A total of 70 trials per condition ('L', 'R' or rhomboid) were given per task. Each trial had a duration of 'x' seconds. After each trial, a pause was given with a duration between 0.75 and 2.5 seconds. This was to prevent the habituation of when the trials would appear. The entire task has a duration of 20 minutes. It was found that if one participant performed the task 4 times, a accuracy of 87% between left and right hand movement could be achieved with the KNN algorithm. 

'Nog hier een figuur van het experiment' 

# EventIDE
We use ja

# PsychoPy
To make a training GUI, we first resorted to PsychoPy, which is a well designed piece of software meant to create a psychological task without any major programming. It is based on Python, and compiling the task will result in a Python script you can run without running PsychoPy.