FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN useradd -m -u 1000 sbx
COPY script.py /app/script.py
WORKDIR /out
USER sbx
CMD ["python", "/app/script.py", "-h"]
