# Chapter 3: AWS IoT Core Integration

In [Chapter 1: Interactive Dashboard Visualization](01_interactive_dashboard_visualization_.md), we learned how to *see* our simulated smart meter data. Then, in [Chapter 2: Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md), we discovered how that data is *saved* by a diligent "scribe" (`mqtt_subscriber.py`). But how does the data actually travel from our simulated smart meter to that scribe, and how is it secured along the way?

Imagine you want to send an important letter. You don't just shout it out into the street; you take it to a secure post office! In the world of IoT (Internet of Things), devices are constantly sending "letters" (data messages). **AWS IoT Core** acts as this secure and reliable **"post office"** for your IoT devices.

### Why Do We Need AWS IoT Core?

The SmartMeterSim project needs a way for its "smart meter" (which is a program simulating a real meter) to send energy readings to another program, the "data collector" (our `mqtt_subscriber.py`). It's like having two people who need to talk, but they are far apart and need a reliable, secure way to exchange messages.

Without AWS IoT Core, you might have to build complex direct connections, worry about security for every device, and ensure messages don't get lost. AWS IoT Core solves all these problems by being a **central communication hub**.

**Its main jobs are:**

1.  **Secure Communication:** It uses "digital ID cards" (security certificates) to make sure only trusted devices can send or receive messages.
2.  **Message Routing:** It acts like a sophisticated mail sorter, ensuring messages go to the right "mailbox" (called a `topic`).
3.  **Reliability:** It ensures messages are delivered even if a device temporarily loses connection.

**Our Goal:** By the end of this chapter, you'll understand what AWS IoT Core is, how it works as our project's secure communication hub, and how the simulated smart meter sends data *to* it and the data collector receives data *from* it.

### What is AWS IoT Core? The Secure Post Office

Think of AWS IoT Core as a very smart, very secure post office specifically designed for small, frequent messages from devices like our smart meter.

Here are the key concepts that make this "post office" work:

| Concept         | Post Office Analogy                                    | What it is in AWS IoT Core                                                               |
| :-------------- | :----------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **MQTT**        | The "language" used for sending and receiving mail.    | A lightweight messaging protocol perfect for IoT devices.                                |
| **Topic**       | A specific "mailbox" or "mailing list" address.        | A label (e.g., `smartmeter/data`) that messages are sent to or received from.            |
| **Publisher**   | The person or machine *sending* the mail.              | Our `mqtt_publisher.py` script, which simulates the smart meter sending energy data.    |
| **Subscriber**  | The person or machine *receiving* mail from a mailbox. | Our `mqtt_subscriber.py` script, which collects and saves the energy data.               |
| **Endpoint**    | The physical address of the post office itself.        | A unique web address (URL) for your AWS IoT Core service (e.g., `your-endpoint.amazonaws.com`). |
| **Certificates**| Your secure ID card or official stamp for sending/receiving important mail. | Digital files that prove your device is who it says it is, ensuring secure connection. (More on this in [Chapter 5: Security and Authentication](05_security_and_authentication_.md)). |

### How SmartMeterSim Uses AWS IoT Core

In SmartMeterSim, two main Python scripts use AWS IoT Core to communicate:

*   **`src/mqtt_publisher.py`**: This is our simulated smart meter. It generates energy data and **publishes** (sends) these messages to a specific `topic` on AWS IoT Core.
*   **`src/mqtt_subscriber.py`**: This is our data collector. It **subscribes** (listens) to the same `topic` on AWS IoT Core and receives all messages published there.

This way, the publisher doesn't need to know anything about the subscriber, and vice-versa. They just both communicate with the central AWS IoT Core "post office."

Let's see how they connect and exchange data.

#### 1. Running the Data Collector (Subscriber)

First, let's start our data collector. It needs to be ready to receive messages. In [Chapter 2](02_real_time_data_collection___persistence_.md), you learned about its role in persistence. Here, we focus on its connection to AWS IoT Core.

**Command:**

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

**What happens:**
*   The `mqtt_subscriber.py` script uses the `--endpoint` to find the AWS IoT Core post office.
*   It presents its `--rootCA`, `--cert`, and `--key` "ID cards" for a secure connection.
*   It then tells the post office, "I want to receive all mail for the `smartmeter/data` `--topic`."
*   You'll see messages in your terminal indicating it's "Connected!" and "Subscribed!". It then waits for messages.

#### 2. Running the Smart Meter Simulator (Publisher)

Now, let's start our simulated smart meter. It will send energy data.

**Command:**

```bash
python3 src/mqtt_publisher.py \
  --path data/smart_meter_data.csv \
  --endpoint YOUR_AWS_ENDPOINT \
  --rootCA auth/AmazonRootCA1.pem \
  --cert auth/YOUR_CERTIFICATE.pem.crt \
  --key auth/YOUR_PRIVATE_KEY.pem.key \
  --clientId SmartMeterPublisher \
  --delay 2 \
  --topic smartmeter/data
```

**What happens:**
*   Similar to the subscriber, the `mqtt_publisher.py` script uses the same `--endpoint` and "ID cards" (`--rootCA`, `--cert`, `--key`) to connect securely to the *same* AWS IoT Core post office.
*   It then starts reading energy data from `data/smart_meter_data.csv`.
*   For each reading, it creates a message and **publishes** it to the `smartmeter/data` `--topic`.
*   You'll see messages like "Published: {'timestamp': '...', 'energy_kW': '...'}" in the publisher's terminal.
*   **Crucially**, in the *subscriber's* terminal (where `mqtt_subscriber.py` is running), you will *also* see "Received message from topic 'smartmeter/data'..." as the messages arrive!

This demonstrates the core of AWS IoT Core: a message sent by one application (publisher) to a specific topic is received by another application (subscriber) that is listening on that same topic, all facilitated by the central AWS IoT Core.

### How It Works Under the Hood: The Communication Flow

Let's look at the simplified steps involved in how a message travels from our simulated smart meter to the data collector using AWS IoT Core as the central hub.

```mermaid
sequenceDiagram
    participant Publisher as Smart Meter Simulator
    participant AWSIoTCore as AWS IoT Core (Post Office)
    participant Subscriber as Data Collector

    Publisher->>AWSIoTCore: Connect securely (using certificates)
    Subscriber->>AWSIoTCore: Connect securely (using certificates)
    Subscriber->>AWSIoTCore: "Subscribe" to 'smartmeter/data' topic (Ready to receive mail)
    Note over AWSIoTCore: AWS IoT Core now knows Subscriber wants mail for this topic

    Publisher->>AWSIoTCore: "Publish" energy data to 'smartmeter/data' topic (Send mail)
    AWSIoTCore-->>Subscriber: Deliver energy data (Mail arrives in mailbox)
    Subscriber->>Subscriber: Process received data (Read mail)
```

Both the publisher and subscriber use a Python library provided by AWS (part of `awsiot`) to talk to AWS IoT Core.

#### 1. Establishing the Secure Connection

Both `mqtt_publisher.py` and `mqtt_subscriber.py` start by building a secure connection to the AWS IoT Core endpoint. This involves providing the endpoint address and the paths to the Root CA, certificate, and private key files. This ensures only authenticated devices can communicate.

Here's a simplified snippet from both scripts showing how this secure connection is established:

```python
# From src/mqtt_publisher.py and src/mqtt_subscriber.py
from awscrt import io, mqtt
from awsiot import mqtt_connection_builder

# Setup for connection:
event_loop_group = io.EventLoopGroup(1)
host_resolver = io.DefaultHostResolver(event_loop_group)
client_bootstrap = io.ClientBootstrap(event_loop_group, host_resolver)

mqtt_connection = mqtt_connection_builder.mtls_from_path(
    endpoint="YOUR_AWS_ENDPOINT",
    cert_filepath="auth/YOUR_CERTIFICATE.pem.crt",
    pri_key_filepath="auth/YOUR_PRIVATE_KEY.pem.key",
    client_bootstrap=client_bootstrap,
    ca_filepath="auth/AmazonRootCA1.pem",
    client_id="YOUR_CLIENT_ID", # e.g., "publisher_SmartMeter01" or "subscriber_SmartMeter01"
    clean_session=False,
    keep_alive_secs=30,
    # ... (connection callbacks, not shown for simplicity)
)

print(f"Connecting to AWS IoT @ YOUR_AWS_ENDPOINT")
connect_future = mqtt_connection.connect()
connect_future.result()  # Wait for connection to complete
print("Connected!")
```
This `mqtt_connection_builder.mtls_from_path` function is like presenting your "ID card" and destination to the "post office" to get access. Once `connect_future.result()` finishes, your script is securely connected to AWS IoT Core.

#### 2. Sending Messages (Publisher)

Once connected, the `mqtt_publisher.py` script starts reading data from its CSV file, formats it into a JSON message, and then "publishes" it to the designated `topic`.

```python
# From src/mqtt_publisher.py
import json # To turn Python data into JSON text
from awscrt import mqtt # For QoS setting

# Inside the publish_csv_data function:
payload = {
    "timestamp": row["Date"],
    "energy_kW": row["Value (kW)"]
}
message_json = json.dumps(payload) # Convert dictionary to JSON string

# Publish the message to the topic
publish_future, _ = mqtt_connection.publish(
    topic="smartmeter/data",      # The "mailbox" address
    payload=message_json,          # The "letter" content
    qos=mqtt.QoS.AT_LEAST_ONCE     # Ensures message is delivered at least once
)
publish_future.result()  # Wait for the message to be sent
print(f"📤 Published: {message_json}")
```
The `mqtt_connection.publish` method is how our smart meter sends its energy data "mail." It specifies the `topic` (the mailbox) and the `payload` (the actual data message). `qos` (Quality of Service) is like choosing how important the mail is – `AT_LEAST_ONCE` means AWS IoT Core will try its best to deliver it.

#### 3. Receiving Messages (Subscriber)

Meanwhile, the `mqtt_subscriber.py` script, also securely connected, "subscribes" to the same `topic`. This tells AWS IoT Core: "Please send me any messages that arrive in the `smartmeter/data` mailbox."

```python
# From src/mqtt_subscriber.py
from awscrt import mqtt # For QoS setting

# ... (connection setup)

# Function to be called when a message is received
def on_message_received(topic, payload, dup, qos, retain, **kwargs):
    print(f"Received message from topic '{topic}': {payload}")
    # ... (process and save message, as seen in Chapter 2)

print(f"Subscribing to topic 'smartmeter/data'...")
subscribe_future, _ = mqtt_connection.subscribe(
    topic="smartmeter/data",           # The "mailbox" to listen to
    qos=mqtt.QoS.AT_LEAST_ONCE,        # How reliably to receive messages
    callback=on_message_received       # The function to run when a message arrives
)

subscribe_future.result()  # Wait for subscription to complete
print(f"Subscribed to topic 'smartmeter/data'")
```
The `mqtt_connection.subscribe` method sets up the listener. It specifies the `topic` to listen on and, most importantly, provides a `callback` function (`on_message_received`). This function is automatically triggered every time a new message arrives on that topic, allowing the `mqtt_subscriber.py` script to immediately process and save the energy data.

### Conclusion

In this chapter, you've learned about **AWS IoT Core Integration** as the secure communication hub for SmartMeterSim. You now understand its role as a "secure post office" that allows our simulated smart meter (publisher) to send energy data and our data collector (subscriber) to receive it reliably, all facilitated by MQTT topics and secure certificate-based connections. This central communication makes the entire system robust and scalable.

Next, we'll dive into the source of the data itself – how the **Smart Meter Data Simulation** generates realistic energy readings that are then sent through AWS IoT Core.

[Next Chapter: Smart Meter Data Simulation](04_smart_meter_data_simulation_.md)
