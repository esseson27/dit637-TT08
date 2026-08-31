# DIT637-TT08

## Run Ollama Server
1. Open New Terminal
2. `curl -fsSL https://ollama.com/install.sh | sh`
3. `ollama serve`

## Pull and Chat with a Large Language Model (LLM) Conversational AI
1. Open New Terminal

2. Pull one of the supported models: `ollama pull tinyllama` or `ollama pull gemma2:2b`
3. Set the same model name in both `.env` files as `OLLAMA_MODEL=tinyllama` or `OLLAMA_MODEL=gemma2:2b`
4. Type anything in the prompt to test with `ollama run <model-name>` if you want to verify it directly in Ollama


## Run Backend ExpressJS DB server (Application Server)
1. Copy your MongoDB Connection String from MongoDB Atlas
2. Create `.env` file and paste it after `MONGODB_URI=` (use `example.env` as reference)
3. Set `OLLAMA_MODEL=tinyllama` or `OLLAMA_MODEL=gemma2:2b` in the same file
4. Open New Terminal
5. `cd backend-expressjs`
6. `npm install`
7. `npm run start`
8. Make the Port Visibility `Public`
9. Copy the forwarded address ExpressJS

## Run Machine Learning Operations (MLOps) Tracking Server
1. Open New Terminal
2. `cd mlops-mlflow`
3. `pip install -r requirements.txt`
4. `mlflow server`

## Run Machine Learning Models
1. `cd mlops-mlflow`
2. `python run_all_models.py`

Note: It will run the following Python scripts
- model_lr is Linear Regression
- model_nn is Neural Network
- model_gb is Gradient Boost
- model_rf is Random Forest

## Run Machine Learning Model Server (Recommeder Server)
1. Open New Terminal
2. `cd modelserver-fastapi`
3. `pip install -r requirements.txt`
4. `uvicorn main:app --reload`

## Run Frontend React Native in the Mobile/Browser
1. Copy your ExpressJS Forwarded Address
2. Create `.env` file and paste it after `API_URL=` following: (use `example.env` as reference)
3. Set `OLLAMA_MODEL=tinyllama` or `OLLAMA_MODEL=gemma2:2b` in the same file
4. Open New Terminal
5. `cd frontend-reactnative`
6. `npm install`
7. `npx expo start --web`

## EXTRA: Test Ollama Server using curl command
1. New Terminal
2. Copy paste the following:

### Test Generate Response
```
curl http://localhost:11434/api/generate -d '{
  "model": "tinyllama",
  "prompt":"Why is the sky blue?"
}'
```
## Test Chat
```
curl -X POST http://localhost:11434/api/chat \
     -H "Content-Type: application/json" \
     -d '{
           "model": "tinyllama",
           "messages": [
               { "role": "user", "content": "limit 50 words. please recommed horror movies" }
           ]
         }'
```

### Test ExpressJS Server wrapping Ollama Server
```
curl -X POST http://localhost:3000/chat \
     -H "Content-Type: application/json" \
     -d '{
           "model": "tinyllama",
           "messages": [
               { "role": "user", "content": "limit 25 words. please recommed horror movies" }
           ]
         }'
```

## AI Prompt

I am a student completing a technical lab on TT08A Experiencing LLM Chat. I have implemented a streaming AI chat API using ExpressJS as a proxy server and Ollama with the Gemma model.

Based on this code snippet:


Please write a concise, professional 3-sentence summary for my GitHub README that explains the architectural role of this code and how it contributes to a "Smart and Secure System."

## Summary
This implementation adds a chat endpoint to the ExpressJS API that securely forwards user requests to a local Ollama LLM server running the Gemma model and streams AI-generated responses back to the React Native client in real time. By using ExpressJS as a centralized proxy, the architecture separates the frontend from the LLM service, improving scalability, maintainability, and secure communication between system components. This design contributes to a Smart and Secure System by enabling intelligent AI-powered interactions while maintaining a modular architecture that supports centralized request handling and future security enhancements.