# OpenAI

July supports most [OpenAI](https://openai.com/) as well as the many OpenAI-compatible APIs out there,
allowing you to use all models from OpenAI (GPT-4o, o3 and even those from Together AI, DeepSeek, Fireworks
and more) through July's interface.

## Integrate OpenAI API with July


### Step 1: Get Your API Key
1. Visit the [OpenAI Platform](https://platform.openai.com/api-keys) and sign in
2. Create & copy a new API key or copy your existing one

> **Note**
>
> Ensure your API key has sufficient credits


### Step 2: Configure July

1. Navigate to the Settings page ((Settings icon))
2. Under **Model Providers**, select **OpenAI**
3. Insert your API Key

### Step 3: Start Using OpenAI's Models

1. In any existing **Chat** or create a new one
2. Select an OpenAI model from the **model selector**
3. Start chatting


## Available OpenAI Models
July lists the provider's models for you, and **Refresh** in the provider's settings adds any new ones. To use a model that isn't listed:

1. Open the provider under **Settings** > **Model Providers**.
2. Click **Add Model** and enter the **Model ID**.
3. The ID must match the provider's own name for the model. See the list in [OpenAI Platform](https://platform.openai.com/docs/models/overview).

## Troubleshooting

Common issues and solutions:

1. API Key Issues
- Verify your API key is correct and not expired
- Check if you have billing set up on your OpenAI account
- Ensure you have access to the model you're trying to use

2. Connection Problems
- Check your internet connection
- Verify OpenAI's [system status](https://status.openai.com)
- Look for error messages in [July's logs](Desktop-Troubleshooting#get-the-logs)

3. Model Unavailable
- Confirm your API key has access to the model
- Check if you're using the correct model ID
- Verify your OpenAI account has the necessary permissions

Need more help? Check the [OpenAI documentation](https://platform.openai.com/docs).
