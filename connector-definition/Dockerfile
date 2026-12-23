FROM ghcr.io/hasura/ndc-python-lambda:v{{VERSION}}

COPY --chown=python:python requirements.txt /functions/

WORKDIR /functions

RUN python3 -m venv venv && \
    . venv/bin/activate && \
    pip install -r requirements.txt

COPY --chown=python:python ./ /functions

USER python