Here is the documentation for the n8n workflows provided in the JSON files.

---

# n8n Workflow Documentation: Financial Alerts

This document details two n8n workflows:
1.  **MAX Financial Call (Test)**: A simple, manually-triggered workflow to make a financial advisory call using Twilio.
2.  **MAX - Cloud Hybrid (Voice)**: An automated workflow that monitors a crypto portfolio, calculates P&L, generates a voice alert using AI, and makes a call via Twilio.

---

## 1. MAX Financial Call (Test)

This workflow is designed to make a single, manually-triggered phone call to a user with a specific financial update.

### Workflow Nodes & Logic

1.  **Start**: Manually triggers the workflow.
2.  **Create Message**: A function node that generates the TwiML (Twilio Markup Language) payload. This TwiML contains the exact message to be spoken during the call.
    * The message includes a hardcoded account balance (6,560 USDT) and an investment recommendation (500 USDT into SOL and BTC).
    * It also sets the `To` (recipient) and `From` (your Twilio number) phone numbers.
3.  **Make Call**: An HTTP Request node that sends the TwiML payload to the Twilio Calls API, which initiates the phone call.
4.  **Twilio Auth**: This node is **not** connected to the main flow but is **required**. It holds the Twilio credentials (Account SID and Auth Token) and parameters (like phone numbers) that are referenced by the "Make Call" node using an expression.

### Required Setup

1.  **Twilio Credentials**:
    * In the **"Twilio Auth"** node, create or select your Twilio credentials (Account SID and Auth Token).
2.  **Configure Call Details**:
    * In the **"Create Message"** node, edit the `functionCode` to:
        * Update the `To` variable to the recipient's phone number.
        * Update the `From` variable to your Twilio phone number.
        * Customize the `message` variable with the text you want spoken on the call.
3.  **Configure API Endpoint**:
    * In the **"Make Call"** node, ensure the URL correctly references your Twilio Account SID from the "Twilio Auth" node: `https://api.twilio.com/2010-04-01/Accounts/{{$node["Twilio Auth"].json["accountSid"]}}/Calls.json`.

---

## 2. MAX - Cloud Hybrid (Voice)

This is a sophisticated, automated workflow that acts as a portfolio monitoring and alerting system. It runs every minute, checks your portfolio's P&L, and if a trade is significantly profitable or at a loss, it generates a sarcastic AI-powered voice alert and calls you.

### Workflow Nodes & Logic

1.  **Every 1 Minute**: A schedule trigger that runs the workflow automatically every 60 seconds.
2.  **Read Portfolio**: Reads data from a specified Google Sheet. This sheet should contain your portfolio holdings, specifically columns like `Pair` (e.g., `bitcoin`) and `Buy_Price`.
3.  **Get Live Price**: For each item from the sheet, this node makes an HTTP request to the CoinGecko API to fetch the current market price of the asset.
4.  **Code in JavaScript**: A function node that merges the original data (Pair, Buy_Price) with the new `current_price` from CoinGecko.
5.  **Calculate P&L**: Calculates the Profit & Loss percentage (`PNL_Percent`) for the asset.
6.  **If**: Checks if the `PNL_Percent` meets a condition (e.g., > 20% profit or < -10% loss). The rest of the workflow only runs if this condition is true.
7.  **HTTP Request (Ollama LLM)**: Sends the Pair and P&L percentage to a local AI model (Ollama `phi3:mini`) with a prompt to "roast this trade in one short, aggressive, sarcastic sentence.".
8.  **Code in JavaScript1**: Extracts and cleans the text response from the AI model.
9.  **HTTP Request2 (Google TTS)**: Sends the AI-generated text to the Google Text-to-Speech API to convert it into an MP3 audio file.
10. **Extract Google TTS Audio**: A function node that converts the base64 audio data from Google into a binary MP3 file suitable for playback or sending.
11. **Send Alert1 (Discord)**: Sends a text-based alert to a Discord channel with the P&L details.
12. **HTTP Request5 (Twilio Call)**: This is the final step that makes the phone call. It uses the Twilio API to call a specified number and play a simple TwiML message ("This is a test call from MAX"). **Note:** As per your previous question, this node must be configured to send data as **Form-Urlencoded**, not JSON.

### Required Setup

1.  **Google Sheets ("Read Portfolio" node)**:
    * Select or create your Google Sheets credentials.
    * Enter your "Document ID" and "Sheet Name".
    * Ensure your sheet has columns named `Pair` (with CoinGecko API IDs like `solana`, `bitcoin`) and `Buy_Price`.
2.  **AI Model ("HTTP Request" node)**:
    * Update the "URL" to point to your running Ollama (or other LLM) instance. The default is `https://uncriticizingly-colubrine-milana.ngrok-free.dev/api/generate`.
3.  **Google Text-to-Speech ("HTTP Request2" node)**:
    * Replace the API key (`AIzaSy...`) in the "URL" with your own valid Google Cloud API key.
4.  **Discord ("Send Alert1" node)**:
    * Select or create your Discord Webhook credentials and configure the message content.
5.  **Twilio Call ("HTTP Request5" node)**:
    * **Credentials**: Select or create your Twilio HTTP Basic Auth credentials (Username = Account SID, Password = Auth Token).
    * **URL**: Update the URL to include your Account SID: `https://api.twilio.com/2010-04-01/Accounts/ACc27aab9760eaeadee0c5b04cb93a0cec/Calls.json`.
    * **Body**: Change **"Specify Body"** to **"Form-Urlencoded"**.
    * **Body Parameters**: Add the following:
        * `From`: Your Twilio number (`+12174398361`).
        * `To`: The recipient's number (`+971502913436`).
        * `Twiml`: The TwiML to play (e.g., `<Response><Say>This is a test call</Say></Response>`). You can modify this to play the generated MP3 from the "Extract Google TTS Audio" node.
6.  **Logic ("If" node)**:
    * Adjust the P&L percentage values in the "If" node to change when you receive alerts.
