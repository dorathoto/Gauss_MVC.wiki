# Observações e conteúdos referente a semana 6

Assista todos os vídeos e vá copiando os códigos, depois fará sentido e você poderá testar tudo.


## Capítulo 5

### Vídeo 1
[Pedido.cs](https://drive.google.com/file/d/1e13wCepbhvmOdopMMK8AJQE6yoW2_zUn/view?usp=drive_link)
[PedidoDetalhe.cs](https://drive.google.com/file/d/1e-r_uW8tnUd7NlCDwsK4PxtyDcTEVQwb/view?usp=drive_link)

### Vídeo 2
[Pedido Repositório.zip](https://drive.google.com/file/d/1dsaYYTffTs2wBELkZWn8Fi91w8wxhzb8/view?usp=drive_link)

### Vídeo 3
[Localizar Lanches.zip](https://drive.google.com/file/d/1dRMivoYDibNIK7ulJadNHEfdMcAwt-W7/view?usp=drive_link)

### Vídeo 4
[Pedido Controller.zip](https://drive.google.com/file/d/1dnLXJAZqfWy0Jw0AF5zV3Sq_33xsbVX_/view?usp=drive_link)

### Vídeo 5
[Checkout.cshtml](https://drive.google.com/file/d/1eCYWEdjlN0V0BfPwQ1stotzA05REVtQW/view?usp=drive_link)

### Vídeo 6
[Action Checkout.cs](https://drive.google.com/file/d/1dJZ68x9RPCbPxRm1gBieacyDKtpPkXtk/view?usp=drive_link)

### Vídeo 7
[CheckoutCompleto.zip](https://drive.google.com/file/d/1dQLYuQtOlhVOO-7KtQd4Dj7irpg80z6H/view?usp=drive_link)

Ele utilizou um cast para converter:
`((decimal)ViewBag.TotalPedido).ToString("C2")`
e também uma formatação para string de um decimal, `ToString("C2") `converte em dinheiro;


### Vídeo 8
[LayoutAlternativo.zip](https://drive.google.com/file/d/1dP7zQqVGlATGYk4hgAf7b_FEMjhwmIPH/view?usp=drive_link)


----------

## Capítulo 6 -  Identity Autenticação e Autorização

## Autorização e Identificação#

**Identificação**: A identificação é o processo pelo qual um usuário afirma ser quem ele diz ser. Isso geralmente envolve fornecer um identificador exclusivo, como um nome de usuário, endereço de e-mail, número de identificação, etc. No contexto de segurança, a identificação é a primeira etapa para determinar a identidade de um usuário, mas ela por si só não garante que o usuário seja quem diz ser.

**Autenticação**: A autenticação é o processo que verifica se a identificação fornecida pelo usuário é válida. Isso geralmente é feito solicitando uma senha, um código PIN, uma impressão digital, ou algum outro fator de autenticação, como um cartão de acesso. A autenticação é a segunda etapa e confirma que o usuário é realmente quem alega ser.

**Autorização**: A autorização ocorre após a autenticação bem-sucedida. É o processo pelo qual o sistema determina quais ações ou recursos um usuário autenticado tem permissão para acessar ou executar. Isso envolve a atribuição de privilégios específicos ao usuário, com base em sua identidade e função.


Sobre o Identity no ASP.NET
[https://learn.microsoft.com/pt-br/aspnet/core/security/authentication/identity?view=aspnetcore-7.0&tabs=visual-studio](https://learn.microsoft.com/pt-br/aspnet/core/security/authentication/identity?view=aspnetcore-7.0&tabs=visual-studio)

