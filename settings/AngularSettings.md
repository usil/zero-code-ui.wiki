# Zero Code Settings

Go to `settings.json` file and edit the api with your back end api url. You can also change the application name.

By default you need to pass those two variables by environment variables (you can use a .env file).

```json
{
  "title": "${WEB_TITLE}",
  "api": "${ZERO_CODE_API_BASE_URL}"
}
```
