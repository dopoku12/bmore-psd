# Use an official lightweight Alpine Python image
FROM python:3.13-alpine

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1


WORKDIR /app

# Create a non-root user and group
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY req.txt .

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r req.txt


COPY --chown=appuser:appgroup . .

#Error about pip install in root can be ignored so long as its not running at root user 
USER appuser

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "main:app"]
