Una vez que tenes los modelos definidos hay que agregar una migración:

```
dotnet ef migrations add <nombre_migración> -c DarwoftMarketContext -s ../pil-backend-darwoft
```

luego habría que actualizar la base con:
```
dotnet ef database update -c DarwoftMarketContext -s ../pil-backend-darwoft
````

Podes deshacer la migración haciendo antes de haber actualizado la base:
```
dotnet ef migrations remove -c DarwoftMarketContext -s ../pil-backend-darwoft
```
Para revertir un cambio y volver a una migración anterior:
```
dotnet ef database update <nombre_migración_previa> -c DarwoftMarketContext -s ../pil-backend-darwoft
```