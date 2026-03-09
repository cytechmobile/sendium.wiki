The Sendium SMS Gateway provides a comprehensive web-based graphical user interface (GUI) to manage vendors, routing rules, API keys, and monitor message delivery statuses. 

## 1. Accessing the Dashboard
Once your Docker containers are running, you can access the Sendium Administration Dashboard by opening your web browser and navigating to:
* **URL:** `http://<your-server-ip>:8080`

*Note: Administrative actions via the UI require an Admin API key. Ensure your environment is configured with the `SMS_GATEWAY_API_KEY_ADMIN` variable as detailed in the Configuration Manual.*

---

## 2. API Key Management
Navigate to the **API Keys** section to manage access to your gateway. Sendium supports three distinct types of API keys:

* **Admin:** Grants full access to the management REST APIs and the UI dashboard. *(Warning: Never share this key externally)*.
* **Message:** Used by your client applications or CRM to authenticate against the `/api/sms/send` endpoint to submit outgoing SMS.
* **SMPP:** Used by external SMPP clients that want to bind to Sendium's internal SMPP server. This key requires you to define a `System ID` and a `Password`.

You can easily generate, view (toggle visibility), edit, and delete keys from this interface.

---

## 3. Vendor Management
The **Vendors** page allows you to connect Sendium to upstream SMS providers. You can add two types of vendors:

1. **SMPP Vendors:** Standard SMPP connections. You will need to provide the provider's `Host`, `Port`, `System ID`, and `Password`. You can also tweak advanced settings like `Reconnect Interval` and `Enquire Link Interval`.
2. **HTTP Vendors:** For API-based SMS providers. Requires the provider's `API URL` and `API Key`.

**Key Features:**
* **TPS (Transactions Per Second):** You can define the maximum SMS throughput allowed per vendor to avoid breaching provider rate limits.
* **Enable/Disable:** Instantly route traffic away from a failing vendor by toggling their status to disabled.
* **Advanced Editor:** For complex, bulk changes, you can use the *Advanced Vendor Configuration* page to edit the raw JSON configuration directly.

---

## 4. Routing Rules Engine
The **Routing Rule Management**  section is the core of Sendium's message distribution logic. It allows you to define exactly which vendor should handle an outgoing message based on specific criteria.

Rules are organized into **Groups** (starting with the `default` group). Each rule evaluates conditions and triggers an action.

### Conditions (IF)
You can filter messages based on:
* **Sender:** Regex match on the Sender ID (e.g., `^\+1800.*`).
* **Recipient:** Regex match on the destination number.
* **Text Contains:** Simple substring match within the message body.
* **Text Matches:** Complex Regex evaluation of the message body.

### Actions (THEN)
If a message matches the conditions, you can choose to:
* **Send to Destination:** Route the message immediately to a specific Vendor ID.
* **Chain to Group:** Pass the message to another Rule Group for further evaluation.

*Note: Rules are evaluated sequentially. You can drag and drop rules (move up/down) to change their priority. Like vendors, an Advanced JSON editor is available for direct code-level modifications.*

---

## 5. Monitoring & DLR Status
To track the lifecycle of your messages, navigate to the **DLR Status** page. This dashboard displays a real-time table of Delivery Receipts, providing critical debugging information:

* **Internal ID:** Sendium's unique identifier for the message.
* **Vendor ID (SMSC ID):** Which provider handled the message.
* **Status:** The current delivery state (e.g., `DELIVRD`, `REJECTD`).
* **Timestamps:** Track exactly when a message was *Received* by Sendium, *Sent* to the vendor, *Processed*, and when the DLR was *Forwarded* back to your webhooks.

---

## 6. Testing (Send SMS)
The UI includes a built-in **Send New SMS** form. This is an invaluable tool for troubleshooting routing rules. You can input a test Recipient, Sender ID, and Message text to verify that Sendium correctly routes the message to the intended vendor without needing to write external API scripts.

---

## 7. Troubleshooting & Logs
If the UI does not provide enough information to solve a problem (e.g., a vendor connection is failing silently), you should consult the application logs. 

If file logging is enabled in your configuration, check the mapped volume for the following files:
* `smsg.log`: The main application log containing API errors, startup issues, and routing failures.
* `smppserver.log`: Detailed logs of incoming client connections binding to Sendium.
* `smppclient.log`: Detailed logs of Sendium's outbound connections to your SMPP Vendors. Check here for `BIND_FAILED` or network timeout errors.

**Common Issues:**
* **Cannot login to UI:** Verify that the `SMS_GATEWAY_API_KEY_ADMIN` environment variable perfectly matches the key you are using to authenticate.
* **Messages stuck/Not routing:** Check the Routing Rules to ensure there is a fallback rule (a rule with no conditions) at the bottom of your `default` group pointing to a valid, enabled Vendor.