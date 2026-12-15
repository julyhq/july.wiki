# Anthropic

July supports all of [Anthropic's models](https://anthropic.com/) via API integration, allowing
you to chat with Claude's latest Opus, Sonnet and Haiku models.

## Integrate Anthropic API with July


### Step 1: Get Your API Key
1. Visit [Anthropic Console](https://console.anthropic.com/settings/keys) and sign in
2. Create & copy a new API key or copy your existing one

> **Note**
>
> Ensure your API key has sufficient credits


### Step 2: Configure July

1. Navigate to **Settings** ((Settings icon))
2. Under **Model Providers**, select **Anthropic**
3. Insert your **API Key**

### Step 3: Start Using Anthropic's Models

1. In any existing **Chat** or create a new one
2. Select an Anthropic model from **model selector**
3. Start chatting


## Available Anthropic Models
July lists the provider's models for you, and **Refresh** in the provider's settings adds any new ones. To use a model that isn't listed:

1. Open the provider under **Settings** > **Model Providers**.
2. Click **Add Model** and enter the **Model ID**.
3. The ID must match the provider's own name for the model. See the list in [Anthropic Models](https://docs.anthropic.com/claude/docs/models-overview).

## Troubleshooting

Common issues and solutions:

**1. API Key Issues**
- Verify your API key is correct and not expired
- Check if you have billing set up on your Anthropic account
- Ensure you have access to the model you're trying to use

**2. Connection Problems**
- Check your internet connection
- Verify Anthropic's system status
- Look for error messages in [July's logs](Desktop-Troubleshooting#get-the-logs)

**3. Model Unavailable**
- Confirm your API key has access to the model
- Check if you're using the correct model ID
- Verify your Anthropic account has the necessary permissions

Need more help? Check the [Anthropic's documentation](https://docs.anthropic.com/claude/docs).
