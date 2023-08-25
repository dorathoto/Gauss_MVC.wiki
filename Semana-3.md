# Vídeo 1

Comandos migrations no powershell (CLI)

```
dotnet ef migrations add MigracaoInicial
dotnet ef database update
```
Se der erro, verifique se está buildando se sim, atualize o CLI dotnet
`dotnet tool install --global dotnet-ef`


### Vídeo 8 - conteúdo
[Link dataannotations códigos](https://drive.google.com/file/d/1_2DTQ5sw9EYJrj5c12Qj6F140pxzGv1u/view?usp=drive_link)

### Vídeo 11 - conteúdo
[Populando categorias](https://drive.google.com/file/d/1YqTLzdIYsQy8TT61J0_5_Ch_jKZWumWI/view?usp=drive_link)

Normalmente não fazemos via Migrations e sim uma técnica conhecida como SEED para popular uma tabela.
Fazendo SEED conseguimos ter maior controle sobre os dados (flexibilidade) podendo escolher algumas condições para inserir.
Porém o método que ele explica é valido e tem algumas vantagens. Porém no método down ele coloca um delete, se voltar esse migration vc apaga tudo, inclusive dados inseridos pelo cliente. Menos mal pq é o segundo migration

### Vídeo 12 - conteúdo
[Populando lanches](https://drive.google.com/file/d/1_3pi7EyXuEabN3oKJZda5m0VhWTGkwEC/view?usp=drive_link)

### Vídeo 16 - contúdo
[Registrando o repo](https://drive.google.com/file/d/1Zt-Sd94Xpo6sffUUKoKB2URK7IVu_0-B/view?usp=drive_link)
