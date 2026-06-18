# Runbook

## Local Startup

앱 형태에 맞게 작성합니다.

Static HTML:

```text
Open app/index.html in a browser.
```

Frontend project:

```text
Install dependencies and start the dev server.
```

Backend project:

```text
Start API server and required storage.
```

## Environment Variables

TodoList V1 기준으로 실제 배포 방식이 정해지면 작성한다.

## Health Checks

- App opens without runtime errors.
- Main screen renders.
- First core action works.
- Persistence works according to the selected storage policy.

## Common Issues

### App does not load

Check the app path, browser console, and required dev server.

### Data does not persist

Check storage policy and browser permissions.
