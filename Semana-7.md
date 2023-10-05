## Código Fonte
Caso queira, eu já deixei o projeto da semana 7 pronto, clique abaixo para acessar o projeto (puxar, ou copiar os arquivos)
[Projeto semana 7, clique aqui para acessar](https://github.com/dorathoto/Gauss_MVC/tree/semana7)

## AREA
É muito comum para criar sub-setores no site.

Ex: temos um e-commerce e precisamos criar uma área especifica para o Administradores do sistema, ver os pedidos, etc, melhor forma de separar é com `area` porém não é a unica forma, poderiamos apenas fazendo uma rota especifica.


[Arquivo aula2 area.zip](https://drive.google.com/file/d/1_mtAOVgTivoLzeGwANTuKN4AQ0dyojBM/view?usp=drive_link)

## Vídeo 3
Ele comenta sobre Roles, existe também as Clains que é algo mais avançado para criar níveis e permissão.


## Vídeo 4
Nessa aula eu fiz um pouco diferente o SeedUserRoleInitial criando variavel global _senha,_userName e _adminName ao invés de como ele mostra, acredito que fica mais legível e evita digitar errado, já que esses valores repete pelo menos 4x no código.


Caso tenha problema, insira o pacote nuget
`Microsoft.AspNetCore.Identity.EntityFrameworkCore`

Nessa aula eu tbm adicionei o identity no `AppDbContext.cs`, no `Startup.cs`, criei novo migrations (`dotnet ef migrations add aspnetroles`, `dotnet ef database update`)
E ai o ISeedxxxx.cs funcionou perfeitamente. Foi um commit bem grande (16 arquivos) [ver commit](https://github.com/dorathoto/Gauss_MVC/commit/eca9f6ece40635afc54b39a66f5c2ccb047c58a7)


## Vídeo aula 6
Nessa aula descobri que tinha faltado o `app.UseAuthentication();` no startup.cs provavelmente ele já tinha falado, mas quando fui executar não funcionava, adicionei nessa aula :-P

[Veja o commit aqui](https://github.com/dorathoto/Gauss_MVC/commit/76136c9353a759017c6dabb662259368b74f641a)
Todo projeto dele pode ser baixo no link abaixo, ou utilize o meu projeto (que possue comentários e outras dicas)

[video6.zip](https://drive.google.com/file/d/1aBME6e52bKQmSup4gnnHZGEirbdBvDT8/view?usp=drive_link)


[video8.zip](https://drive.google.com/file/d/1a7uUlprJanm9z10lAE31qkywKI32jILt/view?usp=drive_link)