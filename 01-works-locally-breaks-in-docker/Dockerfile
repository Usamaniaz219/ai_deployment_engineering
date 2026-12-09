FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Fix 3: build the model inside the image instead of relying on a local .pkl
# (.dockerignore excludes *.pkl so a stale local model can't sneak in).
RUN python train_model.py

EXPOSE 5000

# Fix 2: APP_SECRET_KEY is not baked into the image. Pass it at run time:
#   docker run --env-file .env -p 5000:5000 ai-lab
CMD ["python", "app.py"]
