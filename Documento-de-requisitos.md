# Introdução
Nos últimos anos, o mercado de criptomoedas tem experimentado um crescimento acelerado, tornando-se um ambiente altamente dinâmico e volátil. Investidores e analistas enfrentam desafios significativos para acessar, de maneira integrada e em tempo real, dados de preços e padrões de movimentação de ativos digitais em wallets. 

Diante desse cenário, torna-se essencial o desenvolvimento de ferramentas que facilitem o monitoramento e a análise de dados de criptomoedas. O presente trabalho propõe uma solução modular capaz de fornecer informações detalhadas e atualizadas, contribuindo para uma análise mais eficiente e embasada.

## Declaração do Problema
Atualmente, investidores e analistas de criptomoedas têm dificuldade em acessar de forma integrada e em tempo real dados de preços e identificar rapidamente padrões de movimentação em wallets, o que pode impactar na tomada de decisão e na detecção de movimentos de mercado.

## Declaração do Produto
O produto proposto é um sistema modular composto por dois scripts integrados:
- **Consulta e análise de preços**
- **Monitoramento de wallets**

Juntos, eles oferecem uma visão abrangente do mercado de criptomoedas, permitindo uma análise mais detalhada e estratégica para investidores e analistas.

## Diagrama de Caso de Uso

_Apresentar um diagrama que mostre os atores (usuário, administrador, API externa) e os principais casos de uso (consulta de preço, cadastro de alertas, monitoramento de wallet, geração de relatório)._ 

## Especificação dos Casos de Uso dos Processos Elementares
### 1. Cadastro de Usuário/Alertas
- **Descrição**: Permite que um usuário se cadastre no sistema e defina alertas personalizados.
- **Atores**: Usuário
- **Fluxo Principal**:
  1. Usuário acessa o sistema.
  2. Preenche os dados necessários.
  3. Define os alertas desejados.
  4. Confirma o cadastro.
  5. O sistema salva os dados e ativa os alertas.

### 2. Geração de Relatório de Preços/Transações
- **Descrição**: Gera relatórios detalhados sobre os preços das criptomoedas e transações das wallets monitoradas.
- **Atores**: Usuário
- **Fluxo Principal**:
  1. Usuário solicita a geração de um relatório.
  2. O sistema coleta os dados mais recentes.
  3. Formata os dados em um relatório estruturado.
  4. Fornece o relatório ao usuário.

### 3. Consulta de Preço em Tempo Real
- **Descrição**: Permite ao usuário consultar o preço atual de uma criptomoeda em tempo real.
- **Atores**: Usuário, API Externa
- **Fluxo Principal**:
  1. Usuário solicita o preço de uma criptomoeda específica.
  2. O sistema consulta a API externa.
  3. Retorna o preço atualizado ao usuário.

### 4. Monitoramento Contínuo de Wallets
- **Descrição**: O sistema monitora continuamente transações associadas a uma wallet específica.
- **Atores**: Usuário, API Externa
- **Fluxo Principal**:
  1. Usuário cadastra uma wallet para monitoramento.
  2. O sistema verifica periodicamente as transações da wallet.
  3. Notifica o usuário sobre movimentações relevantes.

## Lista de Requisitos Não Funcionais
- **Escalabilidade**: O sistema deve suportar múltiplos usuários simultâneos.
- **Segurança**: Proteção dos dados dos usuários e criptografia nas transações.
- **Disponibilidade**: O serviço deve estar disponível 24/7.
- **Integração com APIs**: Conexão eficiente com APIs externas para obtenção de dados.

## Conclusão
Este trabalho apresentou uma solução modular para análise e monitoramento do mercado de criptomoedas. A proposta visa facilitar a tomada de decisão de investidores e analistas por meio do acesso a informações atualizadas e organizadas de maneira estratégica. A implementação dos scripts descritos pode contribuir para uma maior eficiência na identificação de padrões e tendências de mercado. com base nessa documentacao sugira um nome para empresa