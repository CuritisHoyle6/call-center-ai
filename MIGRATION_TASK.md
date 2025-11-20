# LLM Migration Task

**Branch**: `feat/migrate-llm-qwen`
**Goal**: Migrate from Azure OpenAI to Aliyun Qwen (Tongyi Qianwen) or DeepSeek.

## Tasks

1. Update `app/helpers/llm_worker.py` to use Qwen/DeepSeek API compatible client.
2. Adjust prompt templates if necessary for the new model.
3. Verify intent recognition and conversation flow.
