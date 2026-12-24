FROM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1

RUN mkdir /app
WORKDIR /app
ADD hello-world.py .

CMD ["python", "-u", "hello-world.py"]
