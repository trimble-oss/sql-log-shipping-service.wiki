## Stop and disable the service

```
sc stop LogShippingService
sc config LogShippingService start=disabled
```

## Enable and start the service

```
sc config LogShippingService start=delayed-auto
sc start LogShippingService
```