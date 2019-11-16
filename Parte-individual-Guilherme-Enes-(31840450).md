Caso de uso Escolhido: Valida cadastro do convivente


Diagrama de Sequência:

![](https://i.imgur.com/gkZCvOt.png)

Especificação do Caso de Uso: 

| Especificações | Regra de Negócio |
| ------------- | ------------- |
| Objetivo:| Realizar a validação do cadastro do convivente  |
| Requisitos:  | Não se aplica  |
| Atores: |  Voluntário da ONG  |
| Prioridade:   | Alta  |
| Pré-condições:  | O convivente deve estar cadastrado |
| Frequência de uso:   | Alta  |
| Campos:   | - Leitor de QRcode <br /> - Controle de quantidade de acesso  |
| Condição de Entrada:   | Selecionar alguma opção dentro da tela “Serviços”   |
| Fluxo Principal:   | 1. O sistema apresenta os caminhos que o usuário poderá seguir de acordo com o perfil do convivente:<br /> - A opção Associados <br /> - A opção Não Associados <br /> - A opção Registrar <br /><br /> 2. O ator escolhe a opção Associados <br /><br /> 3. O sistema apresenta a tela de serviços disponíveis : <br /> - Café da Manhã <br />  - Almoço <br /> - Banho <br /> - Lavar Roupa <br /> - Livros <br /><br /> 4. O ator seleciona qualquer uma delas e haverá a opção para escanear o QRcode |
| Fluxo Alternativo:   | 1. O ator ao invés de utilizar o leitor de QRcode utiliza a opção de aumentar a quantidade de usuários do serviço atual |
| Pós-condições:   | O sistema irá registrar que o convivente utilizou o determinado serviço |
| Regras de negócio:   | O convivente necessita ser associado por conta do QRcode |
