# Implementing Dockerized Celery with a Django Application

Celery is a task scheduler widely used in Django projects to create asynchronous tasks. 

1. Ensure both redis and rabbitmq are installed and accessible to this service.

- [Redis Installation Guide](https://redis.io/docs/install/install-redis/)

- [RabbitMQ Installation guide](https://www.rabbitmq.com/download.html)

2. Install celery in the django virtual environment for the application using pip python package.

`pip install celery`

3. Create a python file called **celery.py** in the same folder as settings.py.


```python
 
import os
from celery import Celery
from django.apps import apps
from celery.signals import setup_logging
from django.conf import settings
from celery import signals


os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'project_name.settings')

app = Celery('project_name', broker_connection_retry_on_startup=True)

app.config_from_object('django.conf:settings', namespace='CELERY')

app.conf.update(
    worker_heartbeat=1800,  # 1800 Send a heartbeat every 120 seconds
    timezone='Africa/Nairobi',
    enable_utc=True,
)

broker_transport_options = {"fanout_prefix": True,
                            "fanout_patterns": True,
                            "visibility_timeout": 86400,
                            "broker_connection_timeout": 3600}

app.conf.timezone = 'Africa/Nairobi'


app.autodiscover_tasks(lambda: [n.name for n in apps.get_app_configs()])

```

4. Update <strong>__init__.py</strong> file in the same folder as settings.py.

```python

from .celery import app as celery_app

__all__ = ['celery_app']

```

5. Configure the queue name, RabbitMQ/Redis as the message broker for queuing messages and Redis as cache result back-end for caching results in **settings.py**

```python

# Add 'celery' in the list of installed apps
INSTALLED_APPS.append('celery')

# Configuring RabbitMq as message broker
CELERY_BROKER_URL = "amqp://mq_username:mq_password@localhost:5672/"

# Configuring Redis as result backend
CELERY_RESULT_BACKEND = "redis://:redis_pass@localhost:6379/0"

# Name of the queue to which tasks for this django application will be queued
CELERY_TASK_DEFAULT_QUEUE = 'name-of-queue'

CELERY = {
    'BROKER_URL':  CELERY_BROKER_URL,
    'CELERY_IMPORTS': ('worker.tasks', ),
    'CELERY_TASK_SERIALIZER': 'json',
    'CELERY_RESULT_SERIALIZER': 'json',
    'CELERY_ACCEPT_CONTENT': ['json'],
}

```
6. Create Dockerfile and add Django and Celery configurations on **docker-compose.yaml** file.

```yaml

version: '3.3'

services:
  django:
    image: django_app:latest
    container_name: django-app-container
    network_mode: host
    build:
      context: .
      dockerfile: Dockerfile
    command: bash -c "python3 manage.py runserver 0.0.0.0:8000"
    env_file:
      - .env
    restart: always
#    ports: (Required for bridge network)
#      - "8000:8000"


  celery:
    image: celery:v1
    container_name: app-celery-container
    network_mode: host
    restart: always
    build:
      context: .
      dockerfile: Dockerfile
    command: bash -c "celery -A project_name worker -l info -n worker-name.%h -Q queue-name"
    volumes:
      - celery_data:/data

    env_file:
      - .env

    depends_on:
      - django

volumes:
  celery_data:



```

7. Build the python project with the following command.

`docker-compose -f docker-compose.yaml up --build -d`
 
