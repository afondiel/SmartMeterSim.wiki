# Chapter 5: Security and Authentication

In our previous chapters, we've built an amazing system! We learned how to [simulate smart meter data](04_smart_meter_data_simulation_.md), how that data travels safely through our "post office" ([AWS IoT Core Integration](03_aws_iot_core_integration_.md)), and how it gets collected and saved by our "scribe" ([Real-time Data Collection & Persistence](02_real_time_data_collection___persistence_.md)) before being displayed on our [interactive dashboard](01_interactive_dashboard_visualization_.md).

But imagine if anyone could just walk into our "post office" and pretend to be your smart meter, sending fake data. Or, what if someone unauthorized could listen in on your energy consumption? That would be a big problem for your privacy and the accuracy of your energy bill!

This is where **Security and Authentication** come in. Think of this chapter as the project's **"security guard"** and **"identity verification system."** It makes sure that only trusted devices can send or receive data, preventing unauthorized access and maintaining the integrity and privacy of your energy information.

### Why Do We Need Security and Authentication?

Every time your simulated smart meter (our `mqtt_publisher.py`) sends energy data to [AWS IoT Core Integration](03_aws_iot_core_integration_.md), or your data collector (`mqtt_subscriber.py`) connects to receive it, they are exchanging sensitive information.

Here's why security is super important:

*   **Preventing Imposters:** We don't want someone else pretending to be *your* smart meter and sending incorrect data.
*   **Protecting Privacy:** Your energy consumption data is private. We need to ensure only authorized people or systems can see it.
*   **Data Integrity:** We need to be sure that the data hasn't been tampered with while it's traveling.

To solve this, AWS IoT Core uses a system much like you use a **passport** and a **visa** when traveling to a new country.

### Key Concepts: Passports and Visas for Devices

In the world of AWS IoT, your devices don't have faces, but they need to prove who they are. They do this using **Digital Certificates** (like passports) and **Policies** (like entry visas or rules of conduct).

Let's break them down:

| Concept              | Real-world Analogy           | What it is in AWS IoT Core                                                                                                | Its Role in Security                                                        |
| :------------------- | :--------------------------- | :------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------- |
| **Digital Certificates** | Your Passport                | Special digital files (`.pem.crt` and `.pem.key`) that uniquely identify your device. There's also a `AmazonRootCA1.pem` which is like the "country's official stamp" confirming the AWS IoT service itself is real. | **Authentication**: Proves "who you are." AWS IoT Core checks these to make sure you're a legitimate device. |
| **Policies**         | Your Visa and Rules of Conduct | A JSON document (like `smartMeter01-Policy.json`) that tells AWS IoT Core *what actions* a device is allowed to perform.       | **Authorization**: Defines "what you are allowed to do" once identified (e.g., publish to *this* topic, subscribe to *that* topic). |

AWS IoT Core acts as the **"border control agent"**. It asks for your device's "passport" (digital certificate) to confirm its identity. Once confirmed, it checks your "visa" (policy) to see what you're allowed to do in its "country" (the AWS IoT platform). If either is missing or invalid, access is denied!

### How SmartMeterSim Uses Security and Authentication

Both our `src/mqtt_publisher.py` (simulated smart meter) and `src/mqtt_subscriber.py` (data collector) *must* present these "passports" (certificates) and adhere to "visas" (policies) to connect and communicate with [AWS IoT Core Integration](03_aws_iot_core_integration_.md).

When you run these scripts, you provide the paths to these security files using command-line arguments:

*   `--rootCA auth/AmazonRootCA1.pem` (The "trusted authority" stamp)
*   `--cert auth/YOUR_CERTIFICATE.pem.crt` (Your device's unique "passport")
*   `--key auth/YOUR_PRIVATE_KEY.pem.key` (The secret key that proves you own the passport, never share this!)

Here's a reminder of how you run them, highlighting the security parameters:

**1. Running the Data Collector (`mqtt_subscriber.py`) securely:**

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
**What happens:** This command tells `mqtt_subscriber.py` to connect to `YOUR_AWS_ENDPOINT`. It presents `auth/AmazonRootCA1.pem`, `auth/YOUR_CERTIFICATE.pem.crt`, and `auth/YOUR_PRIVATE_KEY.pem.key` as its credentials. AWS IoT Core then checks these. If valid, the subscriber is allowed to connect and subscribe to `smartmeter/data`.

**2. Running the Smart Meter Simulator (`mqtt_publisher.py`) securely:**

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
**What happens:** Similarly, this command tells `mqtt_publisher.py` to connect to the same endpoint, using its certificates. If valid, the publisher is allowed to connect and publish messages to `smartmeter/data`.

Without these `auth/` files, neither script would be able to connect to AWS IoT Core, and the communication would fail.

### How It Works Under the Hood: The Security Check

Let's look at the simplified flow of how this security check happens every time a device tries to connect to AWS IoT Core.

```mermaid
sequenceDiagram
    participant Device as Smart Meter / Data Collector
    participant AWS_IoT_Core as AWS IoT Core
    participant Certificates as Digital Certificates (Auth Files)
    participant Policy as IoT Policy (Rules)

    Device->>AWS_IoT_Core: "I want to connect and communicate!"
    AWS_IoT_Core->>Device: "Show me your credentials!"
    Device->>Certificates: Provide .crt, .key, and Root CA
    Certificates-->>AWS_IoT_Core: Digital Passport (Credentials)
    AWS_IoT_Core->>AWS_IoT_Core: Verify Certificate (Authentication)
    alt If Authentication Fails
        AWS_IoT_Core->>Device: Connection Denied! (Invalid Passport)
    else If Authentication Succeeds
        AWS_IoT_Core->>Policy: Check associated IoT Policy (Authorization)
        alt If Policy Rules Allow Action
            AWS_IoT_Core->>Device: Connection Granted and Allowed Actions
        else If Policy Rules Deny Action
            AWS_IoT_Core->>Device: Connection Denied! (Violates Visa Rules)
        end
    end
```

This diagram shows that both authentication (who you are) and authorization (what you can do) are checked by AWS IoT Core before any data is exchanged.

#### 1. Establishing a Secure Connection with Certificates

Both the publisher and subscriber scripts use the `awsiot` library, specifically `mqtt_connection_builder.mtls_from_path`, to set up a secure connection. `mtls` stands for Mutual Transport Layer Security, meaning both the device and AWS IoT Core verify each other's identity using certificates.

Here's the key part from both `src/mqtt_publisher.py` and `src/mqtt_subscriber.py`:

```python
# From src/mqtt_publisher.py and src/mqtt_subscriber.py
from awscrt import io, mqtt
from awsiot import mqtt_connection_builder

# Setup for network resources
event_loop_group = io.EventLoopGroup(1)
host_resolver = io.DefaultHostResolver(event_loop_group)
client_bootstrap = io.ClientBootstrap(event_loop_group, host_resolver)

mqtt_connection = mqtt_connection_builder.mtls_from_path(
    endpoint=args.host,              # The AWS IoT Core address
    cert_filepath=args.certPath,     # Path to your device's certificate
    pri_key_filepath=args.keyPath,   # Path to your device's private key
    client_bootstrap=client_bootstrap,
    ca_filepath=args.rootCAPath,     # Path to Amazon's root certificate
    client_id=f"your_client_id",     # Unique ID for this connection
    clean_session=False,
    keep_alive_secs=30,
)

print(f"Connecting to AWS IoT @ {args.host}")
connect_future = mqtt_connection.connect()
connect_future.result() # This line waits for the connection to be established
print("Connected!")
```
The `mqtt_connection_builder.mtls_from_path` function is crucial. It takes the paths to your certificate files and uses them to perform the digital handshake with AWS IoT Core. If the certificates are incorrect or mismatched, this connection will fail immediately.

#### 2. Defining Permissions with Policies

Beyond proving who you are, AWS IoT Core needs to know what you're *allowed* to do. This is handled by **Policies**. When you set up your AWS IoT "Thing" (like `smartMeter01` in the `README.md` setup), you attach a policy to its certificate.

The `README.md` provides an example of `smartMeter01-Policy.json`. Let's look at a simplified version of what this policy allows:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "iot:Connect" // Allows the device to connect to AWS IoT Core
            ],
            "Resource": ["arn:aws:iot:YOUR_REGION:YOUR_AWS_ACCOUNT_ID:connect/${iot:Connection.Thing.ThingName}"]
        },
        {
            "Effect": "Allow",
            "Action": [
                "iot:Publish",   // Allows the device to send messages
                "iot:Receive"    // Allows the device to receive messages (if it's also a subscriber)
            ],
            "Resource": ["arn:aws:iot:YOUR_REGION:YOUR_AWS_ACCOUNT_ID:topic/smartmeter/data"] // Only for this specific topic
        },
        {
            "Effect": "Allow",
            "Action": [
                "iot:Subscribe" // Allows the device to listen for messages
            ],
            "Resource": ["arn:aws:iot:YOUR_REGION:YOUR_AWS_ACCOUNT_ID:topicfilter/smartmeter/data"] // Only for this specific topic
        }
    ]
}
```
This policy is like a very strict "visa" that says:
*   You are `Allow`ed to `Connect`.
*   You are `Allow`ed to `Publish` messages to the `smartmeter/data` topic.
*   You are `Allow`ed to `Receive` messages from the `smartmeter/data` topic (if someone else sends them to you).
*   You are `Allow`ed to `Subscribe` to the `smartmeter/data` topic (to listen for messages).

**Important:** Notice how the `Resource` specifies exactly *which* topic (`smartmeter/data`) the device can interact with. This prevents your device from publishing to other topics it shouldn't, or subscribing to sensitive data meant for other devices. This is called the "Principle of Least Privilege" – giving devices only the permissions they absolutely need.

If your device tries to connect with correct certificates but then tries to `publish` to a different topic (e.g., `smartmeter/admin`), AWS IoT Core will deny that specific action because it's not listed in the policy.

### Conclusion

In this chapter, you've learned about **Security and Authentication** in SmartMeterSim, which is crucial for protecting your data and system. You now understand that **digital certificates** act as device "passports" for authentication, and **policies** act as "visas" to authorize specific actions. [AWS IoT Core Integration](03_aws_iot_core_integration_.md) acts as the vigilant "border control," enforcing these security measures. This robust security framework ensures that your simulated smart meter data is always private, integral, and exchanged only between trusted parties.

This chapter concludes our core explanation of how SmartMeterSim works! You've gone from seeing data on a dashboard to understanding how that data is generated, collected, persisted, sent securely through the cloud, and protected from unauthorized access.