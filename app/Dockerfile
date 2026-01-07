FROM python:3.12-slim

WORKDIR /123456

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py .

EXPOSE 5008

CMD ["flask", "run", "--host=0.0.0.0", "--port=5008"]
