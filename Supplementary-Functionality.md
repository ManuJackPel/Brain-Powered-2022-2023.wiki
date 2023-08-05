## Live Data Visualization
The function `pull_data()` initiates a connection to an LSL stream (in this case, 'Name Stream'). The purpose of this function is to continuously pull samples from the stream and deposit them into a queue (`data_queue`). It's crucial to note that the initialization of the inlet happens within this function because some inlets use ctypes which cannot be passed as an argument when creating a Process object. The function `plot_data()` continuously checks if `data_queue` contains new data samples. If new samples are found, they are appended to a deque object `data` and subsequently plotted. This deque has a maximum length of 1250 samples, ensuring that the plot is always reflecting the most recent data. In the main section of the script, a multiprocessing queue `data_queue` is created. This queue serves as the medium through which data is shared between the two processes. Two multiprocessing process instances - `pull_process` and `plot_process` - are then instantiated and assigned the functions `pull_data()` and `plot_data()` respectively. With the invocation of the start method, these processes begin their operation. The script concludes with a call to `plt.show()`, which consistently displays the plot of the LSL stream data, thanks to the continuously running `plot_process`.

This script is set up to run independently of the classification script. The reasoning behind this is that combining the two can lead to complexity, particularly when managing data retrieval from a Queue in two separate processes. Also, due to matplotlib beign quite slow, you might end up slowing down the other processes. Lastly, the `plt.pause` function is utilized, else the graph would be repeatedly plotted, overworking the CPU. It has been found to perform better in this context than the sleep function from the time library.

Although it might appear simple, this script is quite intricate. Small changes can significantly affect its functioning, so we recommend sticking as close as possible to this example.


```python
import matplotlib.pyplot as plt
import pylsl
from collections import deque
from multiprocessing import Queue, Process


def pull_data(data_queue):
    streams = pylsl.resolve_stream('name', 'Name Stream')  # replace 'Name Stream' with your data LSL stream name
    inlet = pylsl.StreamInlet(streams[0])

    while True:
        sample, timestamp = inlet.pull_sample()
        data_queue.put(sample)

def plot_data(data_queue):
    fig, ax = plt.subplots():

    data_to_plot = deque(maxlen=1250)

    while True:
        while not data_queue.empty():
            sample = data_queue.get()
            data_to_plot.append(sample)

        ax.clear()
        ax.plot(data_to_plot)
        plt.pause(1/250)


if __name__ == "__main__":

    data_queue = Queue()

    pull_process = Process(target=pull_data, args=(data_queue))
    plot_process = Process(target=plot_data, args=(data_queue,))

    pull_process.start()
    plot_process.start()

    plt.show()
```

## 