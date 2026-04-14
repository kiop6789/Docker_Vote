# Use official python runtime base image
FROM python:3.12

# Set the container application directory to /app
WORKDIR /app

# ~~~ Installation des sources ~~~
# Add requirements.txt to container folder /app/requirements.txt
COPY requirements.txt /app

# ~~~ Installation des dépendances ~~~
# Execute pip install -r requirements.txt
RUN pip install -r requirements.txt

# Copy our code from the current folder to /app inside the container
COPY . .

# ~~~ Exécution de l'application ~~~
# Make port 80 available for links and/or publish
EXPOSE 80
# Define the command to be run when launching the container : `python app.py`
CMD ["python", "app.py"]
