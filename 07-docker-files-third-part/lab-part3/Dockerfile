FROM python:3.10-slim

WORKDIR /usr/src/app

COPY app/utils/ /usr/src/app/code/utils/
COPY app/main.py /usr/src/app/code/

WORKDIR /usr/src/app/code

CMD ["python", "main.py"]