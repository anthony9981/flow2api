# Task Completion Checklist

1. Run targeted tests first (affected test module), then run broader `pytest` if changes are cross-cutting.
2. Verify API compatibility for both OpenAI and Gemini routes when touching generation flow.
3. If changing config/runtime behavior, confirm interactions among `config/setting.toml`, DB-backed config rows, and startup sync in `src/main.py`.
4. For captcha/proxy changes, verify both standard and headed/personal paths are unaffected.
5. Share concise summary with changed files and any follow-up validation steps.
