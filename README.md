<div align="right">
  <label>
    <input type="radio" name="lang" id="lang-en" checked>
    English
  </label>
  <label>
    <input type="radio" name="lang" id="lang-pt">
    Português (BR)
  </label>
</div>

<style>
.lang-section { display: none; }
#lang-en:checked ~ .content-en { display: block; }
#lang-pt:checked ~ .content-pt { display: block; }
</style>

<div class="lang-section content-en">

## SmartScholl-WebAPI (ASP.NET Core Web API)

**Description**  
SmartScholl-WebAPI is an ASP.NET Core 6 Web API project currently using the default `WeatherForecast` example.  
It can be extended to expose endpoints for the SmartSchool Angular frontend.

**Main components**
- `Program.cs`: configures controllers, Swagger/OpenAPI and middleware.
- `WeatherForecastController`: sample controller mapped to `/WeatherForecast`.

**Related projects**
- Student CRUD API: `../ApiCrud`
- Angular frontend: `../SmartSchool`

### Requirements
- .NET 6 SDK

### Run the project
```bash
cd SmartScholl-WebAPI
dotnet restore
dotnet run
```

Swagger UI will be available in development (default template).

</div>

<div class="lang-section content-pt">

## SmartScholl-WebAPI (ASP.NET Core Web API)

**Descrição**  
SmartScholl-WebAPI é um projeto ASP.NET Core 6 Web API que, no momento, usa o exemplo padrão `WeatherForecast`.  
Ele pode ser estendido para expor endpoints que serão consumidos pelo frontend Angular SmartSchool.

**Principais componentes**
- `Program.cs`: configura controllers, Swagger/OpenAPI e middlewares.
- `WeatherForecastController`: controller de exemplo mapeado em `/WeatherForecast`.

**Projetos relacionados**
- API de CRUD de estudantes: `../ApiCrud`
- Frontend Angular: `../SmartSchool`

### Requisitos
- .NET 6 SDK

### Rodar o projeto
```bash
cd SmartScholl-WebAPI
dotnet restore
dotnet run
```

O Swagger UI ficará disponível em ambiente de desenvolvimento (template padrão).

</div>

