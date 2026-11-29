FROM hulk66/timeline_be:0.96

COPY . /tmp/myapp
RUN pip install -r /tmp/myapp/requirements.txt && pip install /tmp/myapp

WORKDIR /tmp/myapp
COPY envs/env.docker .env

ENTRYPOINT ["/tmp/myapp/docker-entrypoint.sh"]
