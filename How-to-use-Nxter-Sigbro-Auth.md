First of all you need to decide how will you use Sigbro Auth on your site. You can use our Wordpress plugin or make your own extension or module. 

## Wordpress plugin

This is very simple plugin for the Wordpress. You can test it on the [Nxter](https://www.nxter.org/sigbro-auth/). You can find the [instruction](https://github.com/Nxter/nxter-sigbro-auth) in this repository.

## Your own way

1. You have to generate unique UUID for every new session
1. Send POST request:
```
curl -XPOST https://random.nxter.org/api/auth/new -H "Content-Type: application/json" -d '{ "uuid" : "YOUR_UUID" }' 
Response: {"result": "ok", "msg": "Your unique id ready for signing."} 
```
1. Make SSE connection with `https://random.nxter.org:9040/stream` and subscribed to the event id with UUID code you used on the first step. You need to handle several json fields:
```
OK: type = 'success' && accountRS='ARDOR-....' && uuid = 'YOUR_UUID' && message = Token is valid'
FAIL: type = 'error' && message = 'Error message' && uuid = 'YOUR_UUID'
```