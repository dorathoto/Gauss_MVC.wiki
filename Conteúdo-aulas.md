# Conteúdo para Aula 27/08

-  Pq do startup.cs no curso. Falar sobre divisão(ex: JWTConfig) mostrar o Startup.cs do COI
- _Carousel.cshtml alt=""
- Branchs e commits por aula e semana
- Diferenças do modo do partial

```
<partial name="_Carousel"/>

@Html.Partial("_Carousel")

@{
    Html.RenderPartial("_Carousel");
}

@await Html.PartialAsync("_Carousel")
```

Packages: Acompanhar no projeto



- Item importante: 1. Criando o modelo de dominio 4' (vantagens do migration, versionamento)
- PK recomendo utilizar `Guid` e não `int`
- Usar a versão mais nova do EF, no vídeo é a 6.0.0 na vida real seria: 7.0.10
OBS: Não da pra usar o 7.0.10 em um asp.net core, apenas do .net 6 em diante

**Microsoft.EntityFrameworkCore **é o pacote principal do EF Core. Ele contém o núcleo do EF Core, que é responsável por acessar e manipular dados em um banco de dados.
**Microsoft.EntityFrameworkCore.Design** é um pacote de desenvolvimento que fornece ferramentas de design do EF Core. Ele contém o designer do EF Core, que é usado para criar e editar modelos de dados.
**Microsoft.EntityFrameworkCore.SqlServer** é um pacote que fornece suporte para o SQL Server. Ele contém o provedor do SQL Server, que é usado para acessar e manipular dados em um banco de dados SQL Server.

```
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Designer
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

# Conteúdo aula 03/09