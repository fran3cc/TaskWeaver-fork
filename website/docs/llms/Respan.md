---
description: Using LLMs from Respan and have better observability.
---


# Respan

:::info
[Respan](https://respan.ai/) (formerly Keywords AI) is a unified developer platform where you can call 250+ LLMs using the OpenAI format with one API key and get insights into your AI products. With 2 lines of code, you can build better AI products with complete observability.
:::


1. Sign in to [Respan](https://respan.ai/) and generate an API key to call 250+ LLMs.

:::tip
The full list of supported models by Respan can be found on the [models page](https://platform.respan.ai/platform/models).
:::


2. Add the following content to your `taskweaver_config.json` file:

```json showLineNumbers
{
  "llm.api_type":"openai",
  "llm.api_base": "https://api.respan.ai/api/",
  "llm.api_key": "Your_Respan_API_Key",
  "llm.model": "gpt-4o", 
}
```

:::info
If the configuration does not work, please refer to the Respan [documentation](https://respan.ai/docs/documentation/get-started/overview) to locally test whether you can send requests to the LLM.
:::


3. Open a new terminal, start TaskWeaver and chat.
You can refer to the [Quick Start](../quickstart.md) for more details.

4. Suppose you want your AI products to be more robust and have better observability, such as having fallback models when primary models fail or knowing more about user activities. In that case, you can add parameters like fallback_models and customer_identifier in the extra_body param from OpenAI.
