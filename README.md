### Docker postgres
```
docker run -d \
  --name postgres-dev \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=apppass \
  -e POSTGRES_DB=appdb \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16


"Host=localhost;Port=5432;Database=appdb;Username=appuser;Password=apppass"

```
```
// docker-compose.yml

version: "3.9"
services:
  postgres:
    image: postgres:16
    container_name: postgres-dev
    restart: always
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppass
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:

```
```
dotnet ef migrations add Init01 \
  -p Box/Box.Infrastructure/Box.Infrastructure.csproj \
  -s Box/Box.API/Box.API.csproj

dotnet ef database update \
  -p Box/Box.Infrastructure/Box.Infrastructure.csproj \
  -s Box/Box.API/Box.API.csproj


```
