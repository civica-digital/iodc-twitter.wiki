- twitter.py llamadas a la api
- accounts.py crea el caché de API keys y las funciones para dar vueltas entre ellas. 
- config.py tiene una lista de API keys a usar para minar.
- db.py crea los registros de la base de datos, una sola colección id: twitter id: con profile, un elemento de friends, otro de followers, otro de mensajes y otro de proceso de status del proceso de captura.
- flow.py genera el flow para la captura de información. De la cuenta de IODC-> A la cuentas relacionadas -> A las cuentas relacionadas con las cuentas relacionadas.

Empieza con la cuenta raiz (process/profile/friends/messages) -> genera registros para los amigos, y circula alrededor de ellos (marcando en el diccionario de progreso su avance) -> genera registros para los amigos de los amigos  (process/profile/friends/messages) usa progress para señalar el status (root, friends, friends of friends)

```
progress = {
"status": "2" # 0, not researched; 1, in progress; 2, finished.
"network-position": "root", # root, friends, friends of friends
"profile": "1",
"friends": { "status": "1", "current-page": "2"},
"followers": { "status": "1", "current-page": "2"},
"messages": { "status": "1", "current-page": "2"},
}
```

```
api_keys = {
"1": 
    {
        "data": [access_key, access_secret, consumer_key, consumer_secret], 
        "remaining-calls": { "friends":231, "followers":131, "messages":231}
    }
}
```