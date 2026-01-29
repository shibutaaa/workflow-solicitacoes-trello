# workflow-solicitacoes-trello

## Descrição

Desenvolvi um portal para centralizar solicitações internas da área de Suprimentos, que antes eram realizadas de forma desordenada e por diferentes canais.

Utilizando o Microsoft Forms e o Microsoft Power Automate, criei um fluxo automatizado que recebe as informações enviadas pelo formulário e gera automaticamente cartões no Trello, possibilitando melhor organização, priorização e rastreabilidade das demandas.

A solução trouxe mais visibilidade ao fluxo de trabalho e reduziu falhas no processo de comunicação entre as áreas.

## Problema

O projeto surgiu da necessidade de centralizar as solicitações em um sistema confiável e padronizado, permitindo maior controle, transparência e acesso às informações, tanto para os solicitantes quanto para o responsável pela gestão das demandas.

## Solução Proposta

A solução proposta foi a criação de um portal de solicitações centralizado, utilizando um formulário digital integrado a um fluxo automatizado. As informações enviadas pelos usuários são processadas automaticamente e transformadas em demandas no Trello, permitindo melhor organização, priorização e acompanhamento das solicitações pela área responsável.

## Fluxo de Funcionamento

1. O usuário preenche o formulário com os dados da solicitação  
2. O Power Automate coleta e processa as informações  
3. Um e-mail com os dados da solicitação é enviado para uma lista específica no Trello, gerando automaticamente um card  

**Obs:** cada lista no Trello possui um endereço de e-mail próprio. Ao enviar um e-mail para esse endereço, um card é criado automaticamente na respectiva lista.

## Tecnologias Utilizadas

- Microsoft Forms  
- Microsoft Power Automate  
- Trello  

Essas ferramentas foram escolhidas por não gerarem custos adicionais para a empresa.

## Resultados Obtidos

- Centralização das demandas  
- Redução das falhas de comunicação  
- Maior eficiência no acompanhamento das solicitações  
- Possibilidade de medição de SLA interno  
- Melhoria na interação com os solicitantes
