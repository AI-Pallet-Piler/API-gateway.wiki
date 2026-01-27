# Endpoints

List:
- `GET /get_first users` — fetches `/users` from `https://jsonplaceholder.typicode.com` and returns the first user `name` and `email`.
  - Note: current route contains a space in the path; rename to `get_first_users` or `get-first-users` for URL-safety.
- `GET /favicon.ico` — returns an empty response.

Testing:
- Use `TestClient` from `fastapi.testclient` and mock `httpx` external calls for deterministic tests.
