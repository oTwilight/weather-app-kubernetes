# Use official lightweight Python image
FROM python:3.11-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    DATABASE_URL=postgresql://postgres:securepassword@db:5432/weather_db

# Set working directory inside container
WORKDIR /app

# Copy only requirements first (improves build caching)
COPY requirements.txt .

# Install dependencies efficiently
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Copy application code after dependencies are installed
COPY . .

# Expose the application port
EXPOSE 8081

# Define default command to run the app
CMD ["python", "app.py"]
