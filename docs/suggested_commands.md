# Suggested Commands

## Local setup/run
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Tests
```bash
python -m pytest
python -m pytest tests/test_api_routes.py
```

## Docker
```bash
docker-compose up -d
docker-compose logs -f
docker compose -f docker-compose.headed.yml up -d --build
docker compose -f docker-compose.headed.yml logs -f
```

## Useful Darwin shell commands
```bash
ls
find . -name '<pattern>'
rg '<pattern>'
git status
git diff
git log --oneline -n 20
```
