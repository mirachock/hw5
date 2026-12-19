FROM python:3.14-slim
WORKDIR /app

# TODO: Установите зависимости из requirements.txt
COPY requirements.txt .
RUN pip install -r requirements.txt

# TODO: Скопируйте файлы, нужные серверу во время работы, включая расписание
COPY tools.py .
COPY server.py .
COPY schedule.json .

# TODO: Задайте команду запуска сервера так, чтобы он принимал соединения извне контейнера
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
