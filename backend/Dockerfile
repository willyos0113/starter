# copy the dependencies to a container
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .

# setup environment (before image is built)
RUN pip install -r requirements.txt
RUN apt-get update \
    && apt-get install -y nano
EXPOSE 5000

# copy the application code to a container
COPY . .

# run the application (image has been built)
CMD ["python", "app.py"]