# Sample API tools

**Settings → API tools** saves REST requests that IRIS can call by name. Each file here lists the values to type into that form.

- `{{name}}` marks an input that IRIS fills in when it calls the tool. The app URL-encodes inputs placed in the URL and escapes inputs placed in a JSON body.
- **Token** is optional. It is stored encrypted on your PC, sent as `Authorization: Bearer …`, and hidden from the AI model and from responses.
- Turn **Ask before calling** on for any tool that changes data.
- The address must be a fixed `http` or `https` server. Inputs can't change the host.

| File                                        | What it does                                         |
| ------------------------------------------- | ---------------------------------------------------- |
| [open-meteo-forecast.json](open-meteo-forecast.json) | Hourly temperature for a latitude and longitude, no key |
| [github-create-issue.json](github-create-issue.json) | Opens an issue in one of your GitHub repositories      |
| [webhook-notify.json](webhook-notify.json)           | Posts a message to your own webhook (Slack-compatible) |
