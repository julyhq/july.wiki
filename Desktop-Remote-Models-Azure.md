# Azure OpenAI

July supports [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service) API integration, allowing you to use Azure-hosted OpenAI models through July's interface.

## Integrate Azure OpenAI with July


### Step 1: Get Your API Key
1. Visit [Azure OpenAI Studio](https://oai.azure.com/) and sign in
2. Navigate to your resource and copy the API key

> **Note**
>
> Ensure your Azure resource has the model deployments you want to use.


### Step 2: Configure July

1. Navigate to **Settings** ((Settings icon))
2. Under **Model Providers**, select **Azure**
3. Insert your **API Key** and set your **Base URL** to your Azure OpenAI resource endpoint (e.g. `https://YOUR-RESOURCE-NAME.openai.azure.com/openai/v1`)

### Step 3: Start Using Azure Models

1. In any existing **Chat** or create a new one
2. Select an Azure model from **model selector**
3. Start chatting


## Troubleshooting

**1. API Key Issues**
- Verify your API key is correct and not expired
- Check if your Azure resource has the model deployment active

**2. Connection Problems**
- Check your internet connection
- Verify the Base URL matches your Azure resource endpoint exactly
- Look for error messages in [July's logs](Desktop-Troubleshooting#get-the-logs)

Need more help? Check the [Azure OpenAI documentation](https://learn.microsoft.com/en-us/azure/ai-services/openai/).
