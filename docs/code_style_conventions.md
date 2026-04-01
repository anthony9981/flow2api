# Code Style Conventions

- Codebase is Python with type hints and docstrings on modules/classes/functions.
- Uses Pydantic `BaseModel` request/response/domain models in `src/core/models.py`.
- Naming conventions:
  - `snake_case` for files/functions/variables
  - `PascalCase` for classes
- Existing code mixes English and Chinese comments/messages.
- Keep edits minimal and consistent with existing patterns.
- Preserve service-layer separation across `core/`, `services/`, and `api/`.
- Follow existing dependency injection pattern set in `src/main.py`.
