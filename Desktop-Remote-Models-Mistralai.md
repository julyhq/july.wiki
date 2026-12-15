# Mistral AI

July supports all models available via the [Mistral AI](https://mistral.ai/) API, allowing you to use Mistral's
powerful models (Mistral Large, Mistral Medium, Mistral Small and more) through July's interface.

## Integrate Mistral AI with July


### Step 1: Get Your API Key
1. Visit the [Mistral AI Platform](https://console.mistral.ai/api-keys/) and sign in
2. Create & copy a new API key or copy your existing one

> **Note**
>
> Ensure your API key has sufficient credits


### Step 2: Configure July

1. Navigate to the **Settings** page ((Settings icon))
2. Under **Model Providers**, select **Mistral AI**
3. Insert your **API Key**

### Step 3: Start Using Mistral's Models

1. Open any existing **Chat** or create a new one
2. Select a Mistral model from **model selector**
3. Start chatting

## Available Mistral Models
July lists the provider's models for you, and **Refresh** in the provider's settings adds any new ones. To use a model that isn't listed:

1. Open the provider under **Settings** > **Model Providers**.
2. Click **Add Model** and enter the **Model ID**.
3. The ID must match the provider's own name for the model. See the list in [Mistral AI Documentation](https://docs.mistral.ai/getting-started/models/models_overview/).

## Troubleshooting

Common issues and solutions:

**1. API Key Issues**
- Verify your API key is correct and not expired
- Check if you have billing set up on your Mistral AI account
- Ensure you have access to the model you're trying to use

**2. Connection Problems**
- Check your internet connection
- Verify Mistral AI's system status
- Look for error messages in [July's logs](Desktop-Troubleshooting#get-the-logs)

**3. Model Unavailable**
- Confirm your API key has access to the model
- Check if you're using the correct model ID
- Verify your Mistral AI account has the necessary permissions

Need more help? Check the [Mistral AI documentation](https://docs.mistral.ai/).
