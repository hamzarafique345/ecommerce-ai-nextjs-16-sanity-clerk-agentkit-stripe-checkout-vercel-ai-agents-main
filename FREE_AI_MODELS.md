# 🆓 Free AI Models for OpenRouter

This project is configured to use OpenRouter with free AI models. Here are your options:

## Currently Active Model

**Llama 3.1 8B Instruct** - `meta-llama/llama-3.1-8b-instruct:free`
- Provider: Meta
- Quality: Good for general chat and product search
- Speed: Fast
- Cost: **100% FREE**

## Other Free Models You Can Try

### 1. Google Gemini Flash 1.5
```typescript
model: openrouter("google/gemini-flash-1.5:free")
```
- **Best for:** Very fast responses
- **Quality:** Excellent
- **Speed:** Fastest
- **Good at:** Quick product searches, simple queries

### 2. Mistral 7B Instruct
```typescript
model: openrouter("mistralai/mistral-7b-instruct:free")
```
- **Best for:** Balanced performance
- **Quality:** Very good
- **Speed:** Fast
- **Good at:** General conversation, product recommendations

### 3. Qwen 2 7B Instruct
```typescript
model: openrouter("qwen/qwen-2-7b-instruct:free")
```
- **Best for:** Multilingual support
- **Quality:** Good
- **Speed:** Fast
- **Good at:** Multiple languages, international customers

### 4. Llama 3.1 70B Instruct (Limited Free)
```typescript
model: openrouter("meta-llama/llama-3.1-70b-instruct:free")
```
- **Best for:** Complex queries
- **Quality:** Excellent (much smarter)
- **Speed:** Slower
- **Note:** May have rate limits
- **Good at:** Complex product comparisons, detailed recommendations

## How to Change Models

Open `lib/ai/shopping-agent.ts` and find line ~207:

```typescript
model: openrouter("meta-llama/llama-3.1-8b-instruct:free"),
```

Replace with any model from above. For example:

```typescript
model: openrouter("google/gemini-flash-1.5:free"),
```

Save the file and restart your dev server.

## Model Comparison

| Model | Quality | Speed | Best Use Case |
|-------|---------|-------|---------------|
| Llama 3.1 8B | ⭐⭐⭐⭐ | ⚡⚡⚡⚡ | General purpose (default) |
| Gemini Flash 1.5 | ⭐⭐⭐⭐⭐ | ⚡⚡⚡⚡⚡ | Fast responses |
| Mistral 7B | ⭐⭐⭐⭐ | ⚡⚡⚡⚡ | Balanced |
| Qwen 2 7B | ⭐⭐⭐ | ⚡⚡⚡⚡ | Multilingual |
| Llama 3.1 70B | ⭐⭐⭐⭐⭐ | ⚡⚡ | Complex queries |

## Testing Different Models

Try asking the same question with different models to see which works best:

**Test Query:** "Show me oak dining tables under £600"

1. Try with Llama 3.1 8B (default)
2. Switch to Gemini Flash 1.5
3. Compare response quality and speed

## Rate Limits

Free models have generous rate limits:
- **Llama 3.1 8B:** ~200 requests/day
- **Gemini Flash 1.5:** ~100 requests/day
- **Mistral 7B:** ~200 requests/day

For production with high traffic, consider:
- OpenRouter paid models (very cheap, pay-per-use)
- Vercel AI Gateway with Claude/GPT

## Cost Comparison

| Option | Cost | Quality |
|--------|------|---------|
| **Free models (OpenRouter)** | $0 | Good ⭐⭐⭐⭐ |
| Llama 3.1 70B (OpenRouter) | $0.0004/request | Excellent ⭐⭐⭐⭐⭐ |
| Claude Sonnet 4.5 (Vercel) | $0.003/request | Excellent ⭐⭐⭐⭐⭐ |
| GPT-4 (OpenRouter) | $0.005/request | Excellent ⭐⭐⭐⭐⭐ |

## Recommended Setup

**For Development/Testing:**
- Use free models (Llama 3.1 8B or Gemini Flash)
- No cost, good enough for testing

**For Production (Low Traffic):**
- Use free models
- Upgrade if you hit rate limits

**For Production (High Traffic):**
- Use paid models on OpenRouter ($0.0004-0.005 per request)
- Or use Vercel AI Gateway with Claude

## Need Help?

If a model isn't working:
1. Check your OpenRouter API key in `.env.local`
2. Verify the model name is correct
3. Check OpenRouter dashboard for usage/limits
4. Try a different free model

## Links

- OpenRouter Dashboard: [openrouter.ai/keys](https://openrouter.ai/keys)
- Model List: [openrouter.ai/models](https://openrouter.ai/models)
- Pricing: [openrouter.ai/docs#pricing](https://openrouter.ai/docs#pricing)
