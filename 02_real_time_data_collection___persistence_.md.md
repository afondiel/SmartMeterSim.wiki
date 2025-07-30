# Chapter 2: Real-time Data Collection & Persistence

In [Chapter 1: Interactive Dashboard Visualization](01_interactive_dashboard_visualization_.md), we learned how to launch and interact with the SmartMeterSim dashboard. That dashboard is fantastic for *seeing* your energy data. But where does all that energy data come from, and how does it get saved so the dashboard can display it even after you close and reopen the application?

That's precisely what **Real-time Data Collection & Persistence** is all about!

### Why Do We Need Data Collection & Persistence?

Imagine your smart meter is constantly sending out little notes that say, "Right now, I'm using X kilowatts of power!" These notes are sent very frequently, maybe every few seconds or minutes.

Now, think of a very busy post office where these notes arrive. If no one is there to pick them up and write them down, they're lost forever! The dashboard only shows you what's *currently* happening or what has been *saved*. If the notes aren't saved, you can't go back later and see how much power you used yesterday or last week.

This is where the **Real-time Data Collection & Persistence** component steps in. Its job is like a super-efficient, vigilant scribe stationed at that "post office" (which, in our project, is called [AWS IoT Core Integration](03_aws_iot_core_integration_.md)).

**Its core tasks are:**

1.  **Listen**: Constantly listen for new energy data messages arriving.
2.  **Persist**: As soon as a message arrives, write it down in a permanent logbook (a special JSON file). This is "persistence" – making sure the data *lasts*.
3.  **Memory**: Keep a small, live memory of the most recent readings in a quick-access list for immediate use by other parts of the system.

**Our Goal:** By the end of this chapter, you'll understand how SmartMeterSim acts as a "listener" for energy data, saves it reliably, and keeps a short memory for recent readings.

### How it Works: The Vigilant Scribe (`mqtt_subscriber.py`)

In SmartMeterSim, the program that handles this crucial job is `src/mqtt_subscriber.py`. Think of this script as our dedicated scribe.

#### 1. Listening for Messages

The `mqtt_subscriber.py` script connects to our "post office," [AWS IoT Core Integration](03_aws_iot_core_integration_.md). Once connected, it patiently waits for any new energy messages that are sent. When a message arrives, it immediately processes it.

#### 2. Persistence: Saving to the Logbook

As soon as a message is received, the scribe writes it down in a permanent logbook. In our project, this logbook is a file named `data/mqtt_received_data_demo.json`. This is the same file the dashboard reads from! Saving to a file means the data isn't lost if the program stops running or your computer restarts.

#### 3. Real-time Memory: The `deque`

Besides saving to the logbook, our scribe also keeps the most recent messages in a special type of list called a `deque` (pronounced "deck"). A `deque` is like a super-smart notepad that automatically throws away the oldest note when you add a new one, ensuring it only ever holds a fixed number of the very latest entries. This is useful for things that need quick access to fresh data without reading the whole logbook.

### How to Run the Data Collector

To start our vigilant scribe (`mqtt_subscriber.py`), you'll need to open your terminal and provide it with some connection details for [AWS IoT Core Integration](03_aws_iot_core_integration_.md), and tell it where its logbook file is.

**Step 1: Open your Terminal or Command Prompt.**

**Step 2: Navigate to the `SmartMeterSim` project folder.**
(You should still be here from the previous chapter).

**Step 3: Run the subscriber script.**
You need to provide paths to your AWS IoT Core security certificates and your desired log file. These certificates are crucial for securely connecting to AWS IoT Core and will be discussed in detail in [Chapter 5: Security and Authentication](05_security_and_authentication_.md). For now, just make sure you have them.

Here's the command (remember to replace the `<PLACEHOLDERS>` with your actual paths and details):

```bash
python3 src/mqtt_subscriber.py \
  --endpoint YOUR_AWS_ENDPOINT \
  --rootCA auth/AmazonRootCA1.pem \
  --cert auth/YOUR_CERTIFICATE.pem.crt \
  --key auth/YOUR_PRIVATE_KEY.pem.key \
  --logFile data/mqtt_received_data_demo.json \
  --clientId SmartMeterSubscriber \
  --topic smartmeter/data
```

**What happens next?**

*   The script will first **initialize** the `data/mqtt_received_data_demo.json` file. If it's a new file, it will create it as an empty list `[]`. If it already exists, it will ensure it's a valid JSON list.
*   Then, it will connect to AWS IoT Core. You'll see messages like `Connecting to AWS IoT...` and `Connected!`.
*   It will subscribe to the specified `topic` (e.g., `smartmeter/data`). This is like telling the post office, "I want to receive all mail addressed to 'smartmeter/data'."
*   Once subscribed, it will wait. When a new energy reading is published by the [Smart Meter Data Simulation](04_smart_meter_data_simulation_.md), you'll see messages like `Received message from topic...` and `Appended new message to log file.`.

This script will keep running, constantly listening and saving, until you stop it (e.g., by pressing `Ctrl+C`).

### How It Works Under the Hood

Let's peek into `src/mqtt_subscriber.py` to see how our vigilant scribe performs its tasks.

#### The Data Flow

Here's a simplified sequence of events for how data moves through our system when the subscriber is running:

```mermaid
sequenceDiagram
    participant Subscriber as SmartMeterSim Subscriber (mqtt_subscriber.py)
    participant AWSIoTCore as AWS IoT Core (Post Office)
    participant Publisher as Smart Meter Simulator (mqtt_publisher.py)
    participant Logbook as Logbook (data/mqtt_received_data_demo.json)

    Subscriber->>AWSIoTCore: Connect and listen for messages
    Publisher->>AWSIoTCore: Send new energy reading
    AWSIoTCore-->>Subscriber: Deliver new energy message
    Subscriber->>Logbook: Write message to logbook (Persistence)
    Subscriber->>Subscriber: Keep message in live memory (Deque)
```

This diagram shows that our `Subscriber` connects to `AWS IoT Core`. When the `Publisher` (our simulated smart meter from [Smart Meter Data Simulation](04_smart_meter_data_simulation_.md)) sends data, `AWS IoT Core` delivers it to our `Subscriber`, which then saves it to the `Logbook` and keeps a recent copy in its own `deque`.

#### 1. Initializing the Logbook

Before starting to listen, the `main` function of `mqtt_subscriber.py` makes sure the log file is ready. If it's a new file, it puts an empty list `[]` inside. This ensures that when the first message arrives, it has a proper list to add to.

```python
# From src/mqtt_subscriber.py's main() function
def main():
    # Initialize the log file with an empty list
    with open(args.logPath, 'w') as file:
        json.dump([], file)
    print(f"Initialized log file: {args.logPath}")    

    # ... (rest of the connection setup code)
```
This small but important step makes sure our `mqtt_received_data_demo.json` always starts as a valid JSON list, ready to accept new entries.

#### 2. Handling Incoming Messages (`on_message_received`)

When `mqtt_subscriber.py` receives a new message from [AWS IoT Core Integration](03_aws_iot_core_integration_.md), a special function called `on_message_received` is called. This function is designed to handle *each* incoming message.

```python
# From src/mqtt_subscriber.py
from collections import deque
import json

# Keep last 100 messages in live memory
MAX_ENTRIES = 100
message_queue = deque(maxlen=MAX_ENTRIES) # Our special list (deque)

def create_message_handler(log_filepath):
    def on_message_received(topic, payload, dup, qos, retain, **kwargs):
        print(f"Received message from topic '{topic}': {payload}")
        try:
            message_json = json.loads(payload) # Turn the message text into a Python dictionary
            print(f"📥 Received: {json.dumps(message_json, indent=2)}")
            message_queue.append(message_json) # Add to our live memory (deque)
            
            # This is where the persistence happens!
            save_message_to_file(log_filepath, message_json) 
        except json.JSONDecodeError:
            print(f"Received message is not valid JSON: {payload}")
    return on_message_received
```

Here's what happens:
*   `message_queue = deque(maxlen=MAX_ENTRIES)`: We set up our `deque` to only remember the `MAX_ENTRIES` (100) most recent messages. When the 101st message arrives, the very first one is automatically forgotten.
*   `json.loads(payload)`: The message arrives as plain text. This line converts it into a Python dictionary, making it easy to work with (e.g., access `timestamp` or `energy_kW`).
*   `message_queue.append(message_json)`: The message is added to our `deque` for immediate, short-term memory.
*   `save_message_to_file(log_filepath, message_json)`: This is the most important part for persistence. It calls another function to write the message permanently to our JSON logbook.

#### 3. Saving the Message Permanently (`save_message_to_file`)

This function is responsible for opening our `data/mqtt_received_data_demo.json` logbook, adding the new message, and saving the updated list. This is a bit trickier than just adding to a file because we need to read the *entire* file first, add the new entry, and then write the *entire* updated list back.

```python
# From src/mqtt_subscriber.py
import json # Already imported above
import os   # Used to check file existence, but we simplify here

MAX_ENTRIES = 100 # This limit applies to the file as well!

def save_message_to_file(log_filepath, message):
    try:
        # Open file for reading AND writing ('r+')
        # This means we can read existing content and then overwrite it.
        with open(log_filepath, "r+") as file:
            file.seek(0) # Go to the very beginning of the file
            content = file.read() # Read all existing messages
            
            # If the file had content, load it; otherwise, start with an empty list
            data = json.loads(content) if content else []
            
            data.append(message) # Add the new message to the list
            
            # Keep only the last MAX_ENTRIES messages in the file
            data = data[-MAX_ENTRIES:]
            
            file.seek(0)      # Go back to the beginning of the file again
            file.truncate()   # Clear out all the old content
            json.dump(data, file, indent=2) # Write the updated list back to the file
        
        print(f"Appended new message to log file. Total entries: {len(data)}")
    except IOError as e:
        print(f"Error writing to log file: {e}")
    except Exception as e:
        print(f"Unexpected error saving message: {e}")
```
Let's break down the important steps in `save_message_to_file`:

| Step                     | What it Does                                                                                              | Why it's Important                                                                         |
| :----------------------- | :-------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| `with open(..., "r+")`   | Opens the file for both reading (`r`) and writing (`+`).                                                  | Allows us to first read existing data, then overwrite the file with updated data.          |
| `file.seek(0)`           | Moves the "cursor" to the very beginning of the file.                                                     | Ensures we start reading from the beginning and later write from the beginning.            |
| `content = file.read()`  | Reads everything currently in the file.                                                                   | We need all the old data to add our new message to it.                                     |
| `data = json.loads(content)` | Converts the text content into a Python list of dictionaries. `if content else []` handles empty files. | Python needs to understand the JSON structure to append to it.                             |
| `data.append(message)`   | Adds the new incoming message to the end of our list.                                                     | This is how the logbook grows with new readings.                                           |
| `data = data[-MAX_ENTRIES:]` | Keeps only the most recent 100 entries.                                                                   | Prevents the log file from growing infinitely large, managing disk space.                  |
| `file.truncate()`        | Deletes all content from the current "cursor" position onwards (which is the beginning, after `seek(0)`). | Ensures that if our new data is shorter than the old data, no old "leftover" data remains. |
| `json.dump(data, file, indent=2)` | Writes the *entire updated list* back into the file in a nicely formatted way (`indent=2`).           | This permanently saves the new state of our logbook.                                       |

This detailed process ensures that our `mqtt_received_data_demo.json` file is always up-to-date, contains only the `MAX_ENTRIES` most recent readings, and is correctly formatted for the dashboard to read.

### Conclusion

In this chapter, you've gained a fundamental understanding of **Real-time Data Collection & Persistence** in SmartMeterSim. You've learned that the `mqtt_subscriber.py` script acts as a diligent scribe, constantly listening for new energy data from [AWS IoT Core Integration](03_aws_iot_core_integration_.md). You've seen how it saves these messages permanently to a JSON log file (`data/mqtt_received_data_demo.json`) and keeps a short-term memory of recent readings using a `deque`. This entire process is what feeds the data to our dashboard from [Chapter 1: Interactive Dashboard Visualization](01_interactive_dashboard_visualization_.md).

But how does `mqtt_subscriber.py` actually talk to [AWS IoT Core Integration](03_aws_iot_core_integration_.md)? And what exactly *is* [AWS IoT Core Integration](03_aws_iot_core_integration_.md)? We'll dive into that exciting topic in the next chapter!

[Next Chapter: AWS IoT Core Integration](03_aws_iot_core_integration_.md)
