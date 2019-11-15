Caso de Uso selecionado : Registra convivente

Diagrama de sequencia:
![](https://i.imgur.com/5FjuI6c.png)
especificação:

| Número | Regra de Negócio |
| ------------- | ------------- |
| Objetivo:| Realizar o cadastro do convivente que desejar se tornar associado.  |
| Requisitos:  | Não se aplica  |
| Atores: |  Voluntário da ONG  |
| Prioridade:   | Alta  |
| Pré-condições:  | - Informar seu nome <br /> - Data de nascimento <br /> - Nome da mãe |
| Frequência de uso:   | Média  |
| Campos:   | - Nome do convivente <br /> - Data de nascimento <br /> - Nome da mãe |
| Condição de Entrada:   | Na tela inicial ser escolhida a opção “Registrar”   |
| Fluxo Principal:   | 1. O sistema apresenta os caminhos que o usuário poderá seguir de acordo com o perfil do convivente:<br /> - A opção Associados <br /> - A opção Não Associados <br /> - A opção Registrar <br /><br /> 2. O ator escolhe a opção Registrar <br /><br /> 3. O sistema apresenta o formulário de cadastro do convivente com os seguintes campos a serem preenchidos: <br /> - Nome do convivente (campo editável) <br />  - Data de nascimento (campo editável) <br /> - Nome da mãe (campo editável)  |
| Fluxo Alternativo:   | 1. Usuário seleciona a opção Associado ou Não Associado <br /> 2. Sistema carrega tela de atividades referente  a opção selecionada <br /> 3. Fim do caso de uso |
| Pós-condições:   | O sistema irá gerar para o usuário um QR code referente a pessoa que foi cadastrada, possuindo ainda uma opção para imprimi-lo e outra para finalizar o cadastro |
| Regras de negócio:   | - Certificar que todos os campos foram preenchidos <br /> - Verificar se não há cadastro contendo as mesmas informações |
