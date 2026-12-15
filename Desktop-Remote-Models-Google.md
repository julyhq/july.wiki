# Google

July supports [Google](https://ai.google/get-started/our-models/) API integration, allowing you to use Google models (like Gemini series) through July's interface.

## Integrate Google API with July

### Step 1: Get Your API Key
1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey) and sign in
2. Create & copy a new API key or copy your existing one

> **Note**
>
> Ensure your API key has sufficient credits


### Step 2: Configure July

1. Navigate to the **Settings** page ((Settings icon))
2. Under **Model Providers**, select **Gemini**
3. Insert your **API Key**

### Step 3: Start Using Google's Models

1. Got to any existing **Chat** or create a new one
2. Select an Gemini model from **model selector**
3. Start chatting

## Available Google Models
July lists the provider's models for you, and **Refresh** in the provider's settings adds any new ones. To use a model that isn't listed:

1. Open the provider under **Settings** > **Model Providers**.
2. Click **Add Model** and enter the **Model ID**.
3. The ID must match the provider's own name for the model. See the list in [Google Models](https://ai.google.dev/gemini-api/docs/models/gemini).

## Troubleshooting

Common issues and solutions:

**1. API Key Issues**
- Verify your API key is correct and not expired
- Check if you have billing set up on your Google account
- Ensure you have access to the model you're trying to use

**2. Connection Problems**
- Check your internet connection
- Verify [Gemini's system status](https://www.google.com/appsstatus/dashboard/)
- Look for error messages in [July's logs](Desktop-Troubleshooting#get-the-logs)

**3. Model Unavailable**
- Confirm your API key has access to the model
- Check if you're using the correct model ID
- Verify your Google account has the necessary permissions
