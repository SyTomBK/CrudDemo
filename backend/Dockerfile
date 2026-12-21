# ---------- Giai đoạn 1: build ----------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY global.json nuget.config ./
COPY .config/ .config/
RUN dotnet tool restore

COPY src/CrudDemo.Api/CrudDemo.Api.csproj src/CrudDemo.Api/
RUN dotnet restore src/CrudDemo.Api/CrudDemo.Api.csproj

COPY src/ src/
ARG GIT_SHA=unknown
RUN dotnet publish src/CrudDemo.Api/CrudDemo.Api.csproj \
    -c Release -o /app/publish --no-restore \
    -p:UseAppHost=false -p:SourceRevisionId=${GIT_SHA}

# ---------- Giai đoạn 2: đóng gói migration ----------
FROM build AS bundle
RUN dotnet ef migrations bundle \
    --project src/CrudDemo.Api/CrudDemo.Api.csproj \
    --configuration Release \
    --output /app/efbundle

# ---------- Giai đoạn 3: migrator ----------
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS migrator
WORKDIR /app
COPY --from=bundle /app/efbundle .
USER $APP_UID
ENTRYPOINT ["/bin/sh", "-c", "exec ./efbundle --connection \"$ConnectionStrings__Default\""]

# ---------- Giai đoạn 4: runtime ----------
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_FORWARDEDHEADERS_ENABLED=true
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "CrudDemo.Api.dll"]