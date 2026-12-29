FROM python:3.14.10-slim
WORKDIR /srv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY tickets tickets
COPY tests tests
ARG VERSION=dev
ENV APP_VERSION=$VERSION
EXPOSE 8000
RUN groupadd -g 1000 app-user && useradd -g app-user -u 1000 app-user && chown -R 1000:1000 /srv
USER app-user
CMD ["uvicorn", "tickets.main:app", "--host", "0.0.0.0", "--port", "8000", "--no-access-log"]