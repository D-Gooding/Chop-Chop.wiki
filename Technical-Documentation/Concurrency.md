This page goes through the use of concurrency in our project.

- **Why are we using concurrency?**
The use of concurrency is so that the detection scripts for the food can run continuously, think of it like eye you want it to be running all the time. This provides feasibility so that the whole app doesn't freeze when checking for a frame, and allows for other commands to go through the program in conjunction with the detecting. One fix without concurrency would be to have the API calling 'next_step' and then running it on one frame, almost like a while loop that the API would be calling every second or less. This is a bad idea as it requires a lot of API calls. Instead, we went with a long polling API and used concurrency to run the "eye" all the time.

- **How does it work in our project?**
Once the user has selected a recipe, a queue is initialized in the controller and the interpreter object, passing in that Queue object. Put into the queue the first steps in this format: ["prep", "Red-Onion", "chopped-Red-Onion"]. Now it is time to start the thread, you define what function is to run and any args, 
then you start it.
In the interpreter, it will read if any array has been passed into the Queue. If it has, it will change the items it is looking for to these. Once the interpreter has found the progression item and not found any inhibitor items, it will send an event (it's like a boolean but for threading). In the controller, you can call inter.get_detection_listener_state() to see what state it is in; it will return true or false. Once it returns true, the controller needs to give it the next step which you can use put_new_step_into_queue, which will put the step into the queue and then you need to set the event back to False.

Here is a code example of implementation:

```python
import interpreter
from queue import Queue
import threading

def interpreter_thread_loop(inters):
    inters.detection_loop()

recipe_queue = Queue()
inter = interpreter.Interpreter(recipe_queue)
recipe_queue.put(["prep", "Red-Onion", "chopped-Red-Onion"])
t1 = threading.Thread(
    target=interpreter_thread_loop,
    args=(consumer, )
)

t1.start()

while True:
    if inter.get_detection_listener_state():
        print("put in new next step")
        inter.put_new_step_into_queue(["prep", "Chopped-Red-Onion", "Red-Onion"])
        inter.Detection_listener.clear()
```
