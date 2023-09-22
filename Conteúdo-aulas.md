# Conteúdo para Aula 27/08

-  Pq do startup.cs no curso. Falar sobre divisão(ex: JWTConfig) mostrar o Startup.cs do COI
- _Carousel.cshtml alt=""
- Branchs e commits por aula e semana
- Diferenças do modo do partial
- ver observações
- acompanhar grupo
- explicar novamente o funcionamento. Pessoal confundiu o q era pra assistir 

```
<partial name="_Carousel"/>

@Html.Partial("_Carousel")

@{
    Html.RenderPartial("_Carousel");
}

@await Html.PartialAsync("_Carousel")
```
[https://learn.microsoft.com/pt-br/aspnet/core/mvc/views/partial?view=aspnetcore-7.0](https://learn.microsoft.com/pt-br/aspnet/core/mvc/views/partial?view=aspnetcore-7.0)

Packages: Acompanhar no projeto



- Item importante: 1. Criando o modelo de dominio 4' (vantagens do migration, versionamento)
- PK recomendo utilizar `Guid` e não `int`
- Usar a versão mais nova do EF, no vídeo é a 6.0.0 na vida real seria: 7.0.10
OBS: Não da pra usar o 7.0.10 em um asp.net core, apenas do .net 6 em diante

**Microsoft.EntityFrameworkCore** é o pacote principal do EF Core. Ele contém o núcleo do EF Core, que é responsável por acessar e manipular dados em um banco de dados.

**Microsoft.EntityFrameworkCore.Design** é um pacote de desenvolvimento que fornece ferramentas de design do EF Core. Ele contém o designer do EF Core, que é usado para criar e editar modelos de dados.

**Microsoft.EntityFrameworkCore.SqlServer** é um pacote que fornece suporte para o SQL Server. Ele contém o provedor do SQL Server, que é usado para acessar e manipular dados em um banco de dados SQL Server.

```
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Designer
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

# Conteúdo aula 03/09

Comandos nunca com o PMC e sim console ou melhor Powershell
- Falha minha coloquei o dataannotation na semana 2 e no curso dele é no vídeo 2 semana 3

- No dataannotations utilizar SEMPRE {1} e {2} e não números. ex:

```
[Range(1, 999.99, ErrorMessage = "O preço deve estar entre {1} e {2}")]
[MinLength(20, ErrorMessage = "{0} deve ter no mínimo {1} caracteres")]
```

**SQL**
Exclusões em cascatas, evita arquivo orfã no banco de dados.
É uma boa prática deixa-lo habilitado.
Se quiser desabilitar modificar no contexto

```
public class MeuContexto : DbContext
{
    public DbSet<EntidadeA> EntidadesA { get; set; }
    public DbSet<EntidadeB> EntidadesB { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<EntidadeA>()
            .HasMany(e => e.EntidadesB)
            .WithOne()
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

Vídeo 11 ele faz o seed via migration, não é a melhor forma e ainda mais com a opção down dele de 'Delete  from categoria'


-----------
Aula 24/09

Primeira parte sobre Pedidos Ajustando o Modelo é tranquilo.
Controller não crud, com Regra de negócio.

Comandos: `foreach`, passagem de model pra view, criação de controler/model/migrations
`ModelState.AddModelError`, `ModelState.IsValid` 
`((decimal)ViewBag.TotalPedido).ToString("C2")`

## Autorização e Identificação#

**Identificação**: A identificação é o processo pelo qual um usuário afirma ser quem ele diz ser. Isso geralmente envolve fornecer um identificador exclusivo, como um nome de usuário, endereço de e-mail, número de identificação, etc. No contexto de segurança, a identificação é a primeira etapa para determinar a identidade de um usuário, mas ela por si só não garante que o usuário seja quem diz ser.

**Autenticação**: A autenticação é o processo que verifica se a identificação fornecida pelo usuário é válida. Isso geralmente é feito solicitando uma senha, um código PIN, uma impressão digital, ou algum outro fator de autenticação, como um cartão de acesso. A autenticação é a segunda etapa e confirma que o usuário é realmente quem alega ser.

**Autorização**: A autorização ocorre após a autenticação bem-sucedida. É o processo pelo qual o sistema determina quais ações ou recursos um usuário autenticado tem permissão para acessar ou executar. Isso envolve a atribuição de privilégios específicos ao usuário, com base em sua identidade e função.

