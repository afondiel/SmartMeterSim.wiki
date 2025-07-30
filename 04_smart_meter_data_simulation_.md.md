# Chapter 4: Smart Meter Data Simulation

In [Chapter 3: AWS IoT Core Integration](03_aws_iot_core_integration_.md), we learned how AWS IoT Core acts as a secure "post office" that reliably delivers messages between different parts of our SmartMeterSim project. We saw that `mqtt_publisher.py` sends messages, and `mqtt_subscriber.py` receives them.

But where do those messages *come from* in the first place? Who is actually creating the energy usage readings that get sent to the cloud?

That's where the **Smart Meter Data Simulation** comes in!

### Why Do We Need Smart Meter Data Simulation?

Imagine you're building a new smart home system, but you don't have a real smart meter installed yet, or you want to test your system without constantly changing your actual home's energy usage. How do you get data to test with?

This is the problem **Smart Meter Data Simulation** solves. It's like having a **"mock smart meter"** for our project. Think of it as a friendly robot whose job is to:

1.  **Read a Spreadsheet:** It looks at a pre-recorded list of energy consumption numbers (like a simple spreadsheet).
2.  **Shout Out Readings:** Periodically, it "shouts out" (sends) one of those numbers, saying, "Here's the current energy usage!"
3.  **Use the Right Language:** It makes sure its "shout" is formatted into a standardized message that our [AWS IoT Core Integration](03_aws_iot_core_integration_.md) "post office" understands.

This allows us to test and demonstrate the entire SmartMeterSim system without needing to buy or connect a physical smart meter. It generates the data stream that flows through our "post office" and into our "logbook" and "dashboard."

**Our Goal:** By the end of this chapter, you'll understand how the `mqtt_publisher.py` script acts as our simulated smart meter, taking energy data from a file and sending it out at regular intervals.

### How it Works: The Energy "Shouter" (`mqtt_publisher.py`)

In SmartMeterSim, the `src/mqtt_publisher.py` script is our "mock smart meter." It's responsible for reading energy data from a `CSV` file (which is like a simple spreadsheet) and sending it out as if it were a real smart meter.

#### 1. The Data Source: A CSV File

Our simulated smart meter gets its data from a file named `data/enedis-meter-data.csv`. This file contains a list of energy readings, each with a date and a power value in kilowatts (kW).

Here's how a small part of that file looks:

```csv
Date,Value (kW)
01/01/2025,2.386
02/01/2025,2.305
03/01/2025,2.401
...
```
Each row represents an energy reading at a specific `Date` and the `Value (kW)` is the power consumed.

#### 2. Reading, Formatting, and Sending

The `mqtt_publisher.py` script performs these steps for each row in the CSV file:

*   **Reads a Row:** It takes one line from the CSV.
*   **Formats as JSON:** It converts the `Date` and `Value (kW)` into a neat "JSON" message. JSON is a common way to send data over the internet, like a standardized note format.
    Example: `{"timestamp": "01/01/2025", "energy_kW": "2.386"}`
*   **Sends to AWS IoT Core:** It then publishes this JSON message to our [AWS IoT Core Integration](03_aws_iot_core_integration_.md) "post office" on the `smartmeter/data` topic.
*   **Waits:** After sending, it pauses for a short `delay` before sending the next reading, mimicking the regular intervals of a real smart meter.
*   **Loops (Optional):** Once it reaches the end of the file, it can start from the beginning again if you tell it to, creating an endless stream of simulated data.

### How to Run the Smart Meter Simulator

To get our "robot" shouting energy data, you'll run the `mqtt_publisher.py` script. Remember, you should ideally have the `mqtt_subscriber.py` from [Chapter 2: Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md) already running in another terminal window to *receive* these messages!

**Step 1: Open your Terminal or Command Prompt.**
(Make sure you're in the `SmartMeterSim` project folder).

**Step 2: Run the publisher script.**
You need to provide paths to your AWS IoT Core security certificates, the CSV data file, and other details.

Here's the command (remember to replace the `<PLACEHOLDERS>` with your actual paths and details, as you did in [Chapter 3](03_aws_iot_core_integration_.md)):

```bash
python3 src/mqtt_publisher.py \
  --path data/enedis-meter-data.csv \
  --endpoint YOUR_AWS_ENDPOINT \
  --rootCA auth/AmazonRootCA1.pem \
  --cert auth/YOUR_CERTIFICATE.pem.crt \
  --key auth/YOUR_PRIVATE_KEY.pem.key \
  --clientId SmartMeterPublisher \
  --delay 2 \
  --topic smartmeter/data \
  --loop
```

Let's quickly explain the important parts of this command:

*   `--path data/enedis-meter-data.csv`: This tells the simulator which "spreadsheet" file to read the energy data from.
*   `--endpoint`, `--rootCA`, `--cert`, `--key`: These are the "ID cards" and "post office address" for securely connecting to [AWS IoT Core Integration](03_aws_iot_core_integration_.md), as discussed in [Chapter 3](03_aws_iot_core_integration_.md).
*   `--clientId SmartMeterPublisher`: A unique name for our simulated smart meter.
*   `--delay 2`: This is the pause (in seconds) between each energy reading. So, it will send a reading every 2 seconds.
*   `--topic smartmeter/data`: This is the "mailbox" address where the energy data messages will be sent on [AWS IoT Core Integration](03_aws_iot_core_integration_.md).
*   `--loop`: This is a special instruction that tells the simulator: "When you reach the end of the CSV file, go back to the beginning and start sending data again!" This keeps the simulation running continuously. If you remove `--loop`, it will send all data once and then stop.

**What happens next?**

*   The script will first connect to AWS IoT Core (you'll see `Connecting to AWS IoT...` and `Connected!`).
*   Then, it will start reading rows from `data/enedis-meter-data.csv` and publishing them.
*   You'll see messages like `📤 Published: {'timestamp': '01/01/2025', 'energy_kW': '2.386'}` appear in the publisher's terminal window.
*   **If you have `mqtt_subscriber.py` running in another terminal**, you will also see `Received message from topic 'smartmeter/data': ...` appear there, showing that the messages are successfully traveling through [AWS IoT Core Integration](03_aws_iot_core_integration_.md) and being received by your data collector!

### How It Works Under the Hood: The Publishing Robot's Steps

Let's look at the simplified steps inside `src/mqtt_publisher.py` to see how it acts as our energy "shouter."

#### The Data Journey

Here's a simple diagram showing how the data flows from the CSV file, through our simulator, and into the cloud:

```mermaid
sequenceDiagram
    participant CSVFile as Energy Data (CSV File)
    participant Publisher as Smart Meter Simulator (mqtt_publisher.py)
    participant AWSIoTCore as AWS IoT Core (Post Office)
    participant Subscriber as Data Collector (mqtt_subscriber.py)

    Publisher->>AWSIoTCore: Establish secure connection
    Subscriber->>AWSIoTCore: Establish secure connection & Subscribe to topic

    loop Send each energy reading
        Publisher->>CSVFile: Read next row of data
        CSVFile-->>Publisher: Provide raw data (Date, Value (kW))
        Publisher->>Publisher: Format data as JSON (timestamp, energy_kW)
        Publisher->>AWSIoTCore: Publish JSON message to 'smartmeter/data' topic
        AWSIoTCore-->>Subscriber: Deliver JSON message
        Subscriber->>Subscriber: Process and save message
        Publisher->>Publisher: Wait for 'delay' seconds
    end
```

This sequence shows that the `Publisher` reads from the `CSVFile`, prepares the data, and then sends it to `AWSIoTCore`, which then delivers it to the `Subscriber`.

#### 1. Reading the CSV Data

The `publish_csv_data` function in `mqtt_publisher.py` is where the action happens. It opens the CSV file and reads it row by row using Python's `csv` module.

```python
# From src/mqtt_publisher.py
import csv
import json
import asyncio # For waiting (sleep)

async def publish_csv_data(mqtt_connection, csv_path, topic, delay, loop):
    with open(csv_path, "r") as csvfile:
        reader = csv.DictReader(csvfile) # Reads rows as dictionaries (like {"Date": "...", "Value (kW)": "..."})
        iterate = True
        
        while iterate: # This loop keeps the simulation running
            for row in reader: # Reads each row from the CSV
                # ... (rest of the code to format and publish)
                pass # We'll fill this in next!
            
            if loop: # If --loop argument was provided
                csvfile.seek(0) # Go back to the start of the file
                next(reader)    # Skip the header row so we don't send "Date" and "Value (kW)"
            else:
                iterate = False # Stop after one pass
```
The `csv.DictReader` is very helpful because it treats each row like a dictionary, so instead of just numbers, we can access values like `row["Date"]` and `row["Value (kW)"]` by their column names. The `while iterate:` loop, combined with `csvfile.seek(0)` and `next(reader)`, handles the `--loop` functionality, allowing the data to be sent continuously.

#### 2. Formatting and Publishing Messages

For each `row` read from the CSV, the script creates a `payload` (the message content). It then turns this `payload` from a Python dictionary into a JSON string, which is the standard format for sending data over MQTT. Finally, it uses the `mqtt_connection` (established in [Chapter 3](03_aws_iot_core_integration_.md)) to `publish` the message.

```python
# Continuing from src/mqtt_publisher.py (inside the 'for row in reader:' loop)
# ...
            for row in reader:
                # 1. Create the message content (payload) as a Python dictionary
                payload = {
                    "timestamp": row["Date"],     # Get date from CSV row
                    "energy_kW": row["Value (kW)"] # Get energy value from CSV row
                }
                
                # 2. Convert the Python dictionary into a JSON string (text format)
                message_json = json.dumps(payload)
                
                # 3. Publish the JSON message to the specified topic on AWS IoT Core
                publish_future, _ = mqtt_connection.publish(
                    topic=topic,                  # e.g., "smartmeter/data"
                    payload=message_json,         # The formatted energy data
                    qos=mqtt.QoS.AT_LEAST_ONCE    # Ensures message is delivered
                )
                publish_future.result()  # Wait for the message to actually be sent
                print(f"📤 Published: {message_json}") # Show what was sent
                
                # 4. Pause for the specified delay
                await asyncio.sleep(delay) # e.g., pause for 2 seconds
# ...
```
This is the heart of the simulation! It takes raw data, makes it cloud-friendly, and sends it out. The `await asyncio.sleep(delay)` is crucial for pacing the messages, preventing them from being sent too quickly and mimicking real-world reporting intervals.

### Conclusion

In this chapter, you've learned about **Smart Meter Data Simulation** in SmartMeterSim. You now understand that `src/mqtt_publisher.py` acts as our "mock smart meter," reading energy data from a `CSV` file, formatting it into standardized JSON messages, and publishing these messages to [AWS IoT Core Integration](03_aws_iot_core_integration_.md) at regular intervals. This simulation is vital for testing and demonstrating the entire system without needing a physical smart meter.

We've seen how the data is generated, sent, and received. But how do we ensure that only *our* simulated smart meter can send data, and only *our* data collector can receive it? That's where security comes in, and we'll explore that in the next chapter!

[Next Chapter: Security and Authentication](05_security_and_authentication_.md)