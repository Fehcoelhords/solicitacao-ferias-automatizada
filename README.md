# Automação do Processo de Solicitação e Aprovação de Férias com Microsoft Power Platform

## Nome do projeto: Solicitação de férias automatizada

### Desenvolvido por: Felipe Coelho

### Sobre o projeto: Automatizar o processo de solicitação de férias da empresa, permitindo o gerenciamento das solicitações através de um aplicativo criado no Power Apps, integrado ao SharePoint e ao Power Automate para controle, aprovação e atualização automática de status.

### Tecnologias usadas:  

### SharePoint | 
### Power Apps | 
### Power Automate |
### Outlook 

<img width="1920" height="1080" alt="Arquitetura da projeto" src="https://github.com/user-attachments/assets/c14be8f5-9dc7-4bb3-9674-8b523ccee3da" />



### SharePoint: Banco de Dados

Sempre que alguém enviar uma solicitação, ela será salva numa lista do SharePoint. 
No banco de dados criei as colunas Titulo (cargo), Colaborador, Data de inicio, Data final, Observação, Status. 
Ao criar o formulário no POWER APPS conectamos os dados do SharePoint e deixamos apenas as colunas que iram fazer parte do formulário.

<img width="1477" height="602" alt="image" src="https://github.com/user-attachments/assets/8798cea3-4639-433f-8a24-5147faf2e437" />

____________________________________________________________________________


### Power Apps:

Formulário que o colaborador preenche. 

1-Nome 

2-Data início 

3-Data fim 

4-Observação 

5-Botão Dentro do screen criamos um botão de ação para envio do nosso formulario para banco de dados.

Adicionei o formulario: 

Conectar o Formulario com o banco de dados do Sahrepoint ( DataSource) 

Selecionamos DefaultMode para definir o compartamento inicial do formulario e adicionamos a formula FormMode.New que ser para criação de um novo registro. 


<img width="1326" height="736" alt="image" src="https://github.com/user-attachments/assets/0b8d1f8f-dd0e-40f6-86d7-cb5d07866d49" />


Após isso criamos uma mensagem de confirmação de envio da Solicitação feita; OnSuccess como a formula de propriedade: Notify("Solicitação enviada com sucesso!";NotificationType.Success);; 

NewForm(Form1). 

<img width="490" height="153" alt="image" src="https://github.com/user-attachments/assets/719d6930-e6df-44cc-bce2-0c1fa60a0cae" />

___________________________________________________________________________________________


### Power Automate: 

Definição geral da ferramente para esse projeto: 

Colaborador envia formulário (power apps) 

↓ 

SharePoint grava registro (sharepoint) 

↓ 

Power Automate detecta novo registro 

↓ 

Envia email para o gestor 

↓ 

Envia confirmação para o colaborador 

 

Iniciamos o projeto com um Fluxo de nuvem automatizado, porque queremos que o fluxo execute sozinho quando acontecer um evento. 

 

Defini o nome do projeto para Aprovação de Solicitação de Férias e o gatilho (Trigger) como: Quando um Item é criado- Sharepoint. 

 

Adicionar uma ação do outlook para envio de email Enviar um email (V2) Configurar parametros para email, assunto e corpo do email com conteudo dinamico para que no recebimento do email apareça os da solicitação de férias no corpo do email do gestao que irá definir o status. 

<img width="946" height="510" alt="image" src="https://github.com/user-attachments/assets/65468543-7c54-41b7-86ae-3916f3e4cd52" />

<img width="918" height="627" alt="image" src="https://github.com/user-attachments/assets/cfdb1e3f-a115-4976-a6f2-b77245067c7e" />

_____________________________________________________________________________________________________________________________


### APROVAÇÃO DO GESTOR 

Vamos definir o o fluxo da seguinte forma:  

O colaborador preenche o formulario no PowerApps >> O SharePoint recebe >> Ativa o gatilho no Power Automate executa a ação dentro do Email , o Gestor recebe a solicitação>> Define o Status como Pendente, Aprovado, Negado. 


No Power automate após a açao do email adicionamos mais uma ação de “Iniciar e aguardar uma aprovação” e definimos seus parametros.

<img width="1082" height="632" alt="image" src="https://github.com/user-attachments/assets/1be72015-2bc6-4b03-a0c7-8fffe3cf302f" />


### CONDIÇÃO: 

Após a ação "Iniciar e aguardar uma aprovação", adicionamos uma ação de Condição para validar a resposta do gestor. 

A condição foi configurada da seguinte forma: 

Resultado = Approve

<img width="1411" height="605" alt="image" src="https://github.com/user-attachments/assets/dbaf8d8f-68c9-4536-84ea-50ea5a41353b" />

Verdadeiro (Aprovado) 

Caso a resposta da aprovação seja Approve, o fluxo executa a ação Atualizar item do SharePoint. 

<img width="902" height="568" alt="image" src="https://github.com/user-attachments/assets/35ed2dbc-fa75-46b3-8afd-bab98df56a38" />

<img width="1143" height="67" alt="image" src="https://github.com/user-attachments/assets/1027386c-ee4a-4316-a936-8b9c06b56ea9" />

Nesta ação configuramos: 

Endereço do Site 

Nome da Lista 

ID do item 

Campos da solicitação 

Status = Aprovado 

Com isso, o registro criado inicialmente com status Pendente é atualizado automaticamente para Aprovado na lista do SharePoint. 

Falso (Rejeitado) 

Caso a resposta da aprovação seja diferente de Approve, o fluxo executa a ação Atualizar item dentro da condição Falso. 

Nesta ação configuramos: 

Endereço do Site 

Nome da Lista 

ID do item 

Campos da solicitação 

Status = Rejeitado 

Dessa forma, quando o gestor rejeita a solicitação, o SharePoint atualiza automaticamente o status para Rejeitado. 

 
<img width="1137" height="70" alt="image" src="https://github.com/user-attachments/assets/fde14d7e-cf7f-4c92-84f4-c5d91bad9f75" />

___________________________________________________________________________________________________________________________


## Conclusão final do projeto:  

Desenvolvi um processo de automação corporativo para solicitação de ferias, permitindo que o colaborador tenha facil acesso a pedido de ferias e que o gestor tenha informações centralizadas, estruturada de forma mais agil e automazadas para aprovações o rejeições sobre as solicitações. 






















