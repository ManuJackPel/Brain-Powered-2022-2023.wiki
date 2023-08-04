
# Introduction

This manual is created for the students participating in the Brain Powered BCI (Brain-Computer Interface) course. It provides a guide to the software, packages, and code snippets essential for the project's successful completion. Due to the fast-paced evolution in software libraries and better code implementations, this manual is expected to undergo frequent updates. We encourage future students to maintain the relevance of this manual by updating it with newer and more effective methods.

## Using This Manual

In the course, students are tasked with designing a simple BCI setup, which includes developing a pipeline to transform brain measurements into commands and writing the code to achieve this. The manual, however, focuses more on code implementation rather than specific algorithms. Although specific pipelines will be used for illustration, we recommend documenting the project in a research report.

There are a plethora of online resources available including papers and tutorials illustrating potential BCI pipelines. These links will be provided under the 'Additional Resources' section of the manual. Majority of the project code will be written in Python. Due to the rapid update cycle of Python libraries, some details in this manual may become deprecated over time. Nonetheless, we still recommend using the code snippets provided in this manual, with a caution to refer to the source code to implement contemporary adaptations.

One significant aspect of this project is its uniqueness from most of the courses you may have previously encountered. It involves continuing a system built by previous students, and with the variety of applications running in parallel on specialized hardware, complex debugging issues are expected to arise. Although we have tried to document many of these issues, some may have been missed. Whenever a particularly challenging bug arises, we recommend reaching out to previous course participants for advice and potential solutions.

For this purpose, the contact information of previous students and contributors to this guide are provided. You may reach out to:4

* Brandon Chin-A-Lien at bchinalien@outlook.com
* David Glotzbach
* Manu Pel at manupel12@gmail.com.


## The BCI Pipeline: Many Devices and Many Processess

Brain-Computer Interfacing (BCI) is a complex domain that often involves multiple processes running in parallel across different devices. Each script in this setup serves a unique purpose.

Traditionally, you may be used to running a single process on a single device to accomplish a task. However, in BCI, the scenario is quite different and more complex. Let's walk through the scripts that will always be present in this context:

1. A process which generates electrophysiological data based on the the EEG setup.
1. A script dedicated to reading the EEG data. This data is saved to a buffer, ready to be sent to Python for further processing.
2. A second script that takes the live data, analyses the signal, and classifies it. This step determines to which class the incoming signal belongs.
3. After classification, the class prediction is then sent to a third script, which is responsible for controlling the device in question - in our case, a drone.

These scripts can be run on separate computers or consolidated on a single machine, depending on your setup. Besides these core processes, other processes might be running which aren't essential for the BCI task but can be useful. These may include a process for visualizing the EEG signal in real-time as it's being recorded and another process to store the data for later analysis. Given this, you can expect to work with between 1 and 3 computers and between 3 and 5 processes, all performing different actions.


Important questions to keep in mind what software tools should be used for each process. Each process can be implemented using a variety of libraries, which each library having specific pros and cons. Additionally, one should consider how these different processes communicate with each other is critical. The smooth flow of data and instructions between processes, whether they are on the same machine or distributed across multiple computers, is fundamental to the system's overall functioning and performance and performance. Here too a variety of protocols can be used. Lastly, it is important to consider how errors in one process can influence others and how to mitigate such impacts.

# Communication between processes
Sharing information between tasks in a Brain-Computer Interface depends on where and how the tasks are set up. If tasks are in the same script or on the same computer, they can share information more easily. But if they're on different computers or use different internet connections, it can be trickier. This can affect how well your interface works. We'll explore this more in the next sections of this manual.

## Communicating when written in the same Python scripts

Navigating concurrency and parallelism in Python can be complex due to the Global Interpreter Lock (GIL), which allows only one thread to execute at a time. Yet, Python provides three methods to work around this:

Navigating concurrency and parallelism in Python can be complex due to the Global Interpreter Lock (GIL), which allows only one thread to execute at a time. Yet, Python provides three methods to work around this:

1. Multithreading: The simplest method, enabling several operations to run concurrently within the same program space. Bear in mind that the GIL means only one thread can execute at a time. For more information, refer to Python's [threading documentation](https://docs.python.org/3/library/threading.html).

1. Asyncio: A more complicated method that doesn't facilitate easy parallelism but can handle asynchronous I/O operations more efficiently. Learn more from Python's [asyncio documentation](https://docs.python.org/3/library/asyncio.html).

1. Multiprocessing: This is a more complex method but allows for real parallelism as it uses separate processes instead of threads. Each process runs in its own Python interpreter on multiple CPUs. Additionally, the multiprocessing module provides certain datatypes for easier communication between processes. We opted for multiprocessing in our setup, and a detailed explanation and implementation will follow. Explore Python's [multiprocessing documentation](https://docs.python.org/3/library/multiprocessing.html) for more insight.

Below you can find a simplified code snippet on how we utilized Multiprocessing using Queues. The important take away is that you have to process running in parallel. One for acquiring the data and one for processing it. First we define in a function what we want each process to do. Then we initialize them into multiprocessing Process variables. Once we want the processes to begin we use the .start() method. We use a Queue with a maxsize of 5, the maxsize is arbritary as you should never really data building up in your Queue. 

```python
from multiprocessing import Process, Queue
import time
import random

# Function to simulate a long-running data acquisition
def data_acquisition(queue_to_store_data):
    for _ in range(10000):
        time.sleep(1/250)  # Simulate time taken to acquire data
        data = random.randint(1, 100)  # Simulate acquired data
        print(f"Data acquired: {data}")
        queue_to_store_data.put(data)  # Put the data in the queue

# Function to process data
def data_processing(queue_with_data):
    while True:
        if not queue_with_data.empty():
            data = queue_with_data.get()  # Get the data from the queue
            processed_data = data  ** 2 # Process data
            print(f"Data processed: {processed_data}")  

if __name__ == "__main__":
    data_queue = Queue(maxsize=5)  # Initialize a Queue to store data

    # Define new processes that call the data_acquisition and data_processing functions
    data_acquisition_process = Process(target=data_acquisition, args=(data_queue,))
    data_processing_process = Process(target=data_processing, args=(data_queue,))

    # Start the processes
    data_acquisition_process.start()
    data_processing_process.start()

```
### Common Issues

#### Timing
When not keeping track of the timing of processes signifcant details can build up. This kind of delay can arise when one process is significantly slower than another. If Process 1 is producing data faster than Process 2 can consume and process it, this can lead to a backlog of unprocessed data. In context of BCIs, this makes it that your classifications become more and more delayed. Therefore data processing should always be quicker then data acquisition. For example if you are processing arrays of size 250, the time it takes to get 250 values should be higher then the time it takes to process those values.

#### Datatypes
Always be aware of the types of data that you're passing between processes. Python's multiprocessing uses the [pickle](https://docs.python.org/3/library/pickle.html) module under the hood to serialize and deserialize data that's being transferred between processes. However, not all data types can be serialized by pickle.

A common issue arises with [ctypes](https://docs.python.org/3/library/ctypes.html), a library for Python that provides C-compatible data types. ctypes can't be pickled, and trying to pass a ctypes object between processes will raise an error. This is where understanding the nature of data serialization and the constraints of pickle can save a lot of debugging time. 

To get around this issue, you could:

* Convert the data to a type that can be pickled before passing it to another process. This might involve changing your data structures or the way your code operates.
* Alternatively, you could initialize the variable in the process where you intend to use it. This way, you avoid having to pass it between processes.

## Communicating on different devices with same internet

There are various reasons why you might not be able to run all processes in a single Python script. For example, if a process is running outside Python or on a different computer, using Python's multiprocessing library will not be possible. In such situations, where both devices are connected to the same Wi-Fi network, the Lab Streaming Layer (LSL) protocol can be utilized. LSL is a protocol used for handling real-time streaming of time-series data across a network, making it particularly well-suited for handling data in research and experimentation contexts. Within Python LSL is handled by the [pylsl library](https://labstreaminglayer.readthedocs.io/info/getting_started.html).  However, it's important to note that LSL will not work over secured networks like eduroam. We recommend using a personal hotspot. 


With LSL, you can create 'inlets' which receive the data, and 'outlets' which transmit that data. Alternatively, when two processes are on the same device you just can read and write to a CSV. In theory, this would be slower then LSL, but in practice this likely will not matter when dealing with small amount of data.


When creating an outlet in pylsl, you need to specify a few details:

* name: This is a unique identifier for your stream. It should be something that describes what the data represents. For example, 'EEG' or 'SineWave'.
* type: This describes the type of data your stream is handling. It could be 'EEG', 'EyeTracking', 'MotionCapture', 'Audio', etc. This makes it easier for outlets to find the correct stream.
* channel_count: This is the number of channels of data. For example, if your EEG setup has 64 electrodes, this value would be 64.
* nominal_srate: This is the sampling rate (in Hz) of your stream. If your stream doesn't have a fixed sampling rate, you can specify this as pylsl.cf_irregular_rate.
* channel_format: This is the format of the data in your stream. It could be one of several formats, including 'float32', 'double64', 'int32', etc. This determines how much memory each data point uses.
* source_id: This is an additional unique identifier for the stream. It should remain the same across different sessions of the same experiment or setup.

Creating an outlet is a bit simpler. You just need to specify which stream you want to connect to. In most documentation, you do this by specifying the type of stream you want. However, we recommend using ad unique identifier like the name or source_id to avoid confusion when multiple inlets are present. To find and connect to a stream, we use something known as a 'resolver'. This function essentially searches for streams that match the criteria you have set, returning a list of suitable matches.  You then create an inlet by passing one of the found streams to the StreamInlet constructor. Now you can pull data from this inlet using its pull_sample method. This will return a list (sample) containing the current data from all channels of the stream, as well as a timestamp indicating when the sample was taken.

```python
from pylsl import StreamInfo, StreamOutlet
import numpy as np
import time

# Set up the LSL stream 
# name: 'RandomNoise'
# type: 'EEG'
# channel_count: 2
# freq_rate: 100
info = StreamInfo('RandomNoise', 'EEG', 2, 100, 'float32', 'random_noise_id')

outlet = StreamOutlet(info)

# Set up the noise parameters
sample_rate = 100  # sample rate of the LSL stream

while True:
    sample = np.random.uniform(-1, 1, 2)  # generate 2 random values between -1 and 1

    # Push the sample into the LSL stream
    outlet.push_sample(sample)

    # Simulate time it takes to generate next sample
    time.sleep(1.0 / sample_rate)
```

```python
from pylsl import StreamInlet, resolve_stream
import time

# Wait until a stream named 'RandomNoise' is available
print("Looking for 'RandomNoise' stream...")
streams = resolve_stream('name', 'RandomNoise')

# Create a new inlet to read from the stream
inlet = StreamInlet(streams[0])
print("Connected to 'RandomNoise' stream.")

# Continuously read samples from the inlet
while True:
    sample, timestamp = inlet.pull_sample()
    print(f"Received sample at time {timestamp}: {sample}")

```

### Common Issues
#### Lingering Stream Outlets when Multiprocessing
With multiprocessing, StreamOutlets might not shut down correctly, causing the script to run in the background. This can lead to data coming from the old stream when a new inlet is initialized. You can avoid this by ensuring processes are terminated properly. If a lingering stream outlet is found, manually terminate it using tools like Windows' Task Manager or Linux's 'kill' command.
#### Issues with Connectivity
As LSL works on the network level, it's subject to the same connectivity and network issues that affect other networked applications. Issues can arise due to firewall settings, network configurations, or hardware problems.

## Communicating on different devices without same internet

Sometimes, two devices may not be able to share the same internet connection, which eliminates the possibility of using multiprocessing and the Lab Streaming Layer (LSL) for data sharing. However, there are several other methods that can be used for communication between devices, such as Bluetooth or TCP/IP. For our setup, we chose to use TCP/IP communication via an Ethernet cable. This method was chosen because we felt that it would be quicker and stabler relative to Bluetooth. Using Ethernet can often provide a more stable and faster connection than wireless alternatives.




