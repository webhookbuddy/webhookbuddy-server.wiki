Start ngrok: `ngrok http 8000`

Example response:
```
Forwarding http://025d992e6d4a.ngrok.io -> http://localhost:8000
Forwarding https://025d992e6d4a.ngrok.io -> http://localhost:8000
```
Send webhooks:
* to: https://{ngrok forwarding url}/{endpoint reference_id}
* example: https://025d992e6d4a.ngrok.io/2b09ec19-ebe4-4f53-8c42-0c1185556946

Replace `point` with ngrok subdomain:
* Temporarily replace if condition here: https://github.com/johnnyoshika/webhook-buddy-server/blob/master/src/index.ts#L72
```
  if (req.subdomains.length === 1 && req.subdomains[0] === 'point')
    req.url = `/point${req.url}`;
```
* With
```
  if (req.subdomains.length === 1 && req.subdomains[0] === '025d992e6d4a')
    req.url = `/point${req.url}`;
```
