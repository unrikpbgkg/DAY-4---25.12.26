# docdb — документоориентированная СУБД (учебный проект)

## Требования
Python 3.10+

## Запуск демо
python demo.py

## Запуск тестов
pytest -q

## Пример использования
```python
from src.docdb import connect, save
db = connect("my.json")
db.create_collection("users")
uid = db.insert_one("users", {"name": "Анна", "age": 20})
db.find("users", {"age": {">=": 18}})
save(db)
