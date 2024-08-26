# PRJ003_ANALISE_DE_SENHA

## Visão Geral
O PRJ003_ANALISE_DE_SENHA é um programa Python que avalia a força de uma senha fornecida com base em vários critérios, como comprimento, inclusão de letras maiúsculas e minúsculas, números, caracteres especiais e a ausência de padrões comuns. Além disso, o programa oferece a opção de gerar uma senha segura e exportar relatórios detalhados.

## Funcionalidades
**Avaliação de Senha:** Avalia a força da senha fornecida e exibe um feedback detalhado com base em vários critérios de segurança.

**Geração de Senha Segura:** Gera uma senha segura com um comprimento específico e a salva em um arquivo CSV.

**Exportação de Relatórios:** Exporta as senhas geradas para um arquivo CSV para futuras referências.

**Feedback Visual:** Atualiza o feedback visual em tempo real com base no comprimento da senha digitada.

## Estrutura do Projeto
PRJ003_ANALISE_DE_SENHA/

│

├── README.md

├── config.ini

├── main.py

├── app.py

└── senhas_faceis.py

## Arquivos Principais
**README.md:** Documento que fornece uma visão geral do projeto, instruções de instalação e uso.

**config.ini:** Arquivo de configuração para ajustes de parâmetros do programa.

**main.py:** Script principal que contém a lógica da interface gráfica e chama as funções necessárias.

**app.py:** Contém as funções principais para validação da senha e geração de senhas seguras.

**senhas_faceis.py:** Módulo que contém uma lista de senhas fracas conhecidas para comparação.

## Instalação
**Clone este repositório em sua máquina local:**

**Copiar código**
`git clone https://github.com/seu-usuario/PRJ003_ANALISE_DE_SENHA.git`

## Dependências
O projeto utiliza bibliotecas padrão do Python, então não é necessário instalar dependências adicionais.

## Execução
Para executar o script, utilize o comando:
`python main.py`

**Ao executar, você verá a interface gráfica que permitirá:**

Validar uma senha fornecida pelo usuário.

Gerar uma nova senha segura.

Exportar senhas geradas para um arquivo CSV.

Visualizar feedback detalhado sobre a força da senha.

## Funcionalidades Detalhadas
**Validar Senha**

Esta função avalia a força da senha fornecida com base em critérios como comprimento, caracteres especiais e padrões repetidos. O feedback é exibido em uma janela de mensagem e no rótulo da interface gráfica.

**Gerar Senha**

Esta função gera uma nova senha segura com base no comprimento especificado pelo usuário e salva a senha gerada em um arquivo CSV. Um feedback sobre a senha gerada é exibido em uma janela de mensagem.

**Exportar Relatório**

Exporta a senha gerada para um arquivo CSV chamado 'relatorio_senha_gerada.csv'.

**Feedback Visual**

Atualiza o feedback visual em tempo real com base no comprimento da senha digitada, alterando a cor de fundo do campo de entrada.

## Histórico de Revisões
**v1.0** - 2024-08-25 - Guilherme Augusto * Criação da lógica inicial

**v1.1** - 2024-08-26 - Guilherme Augusto * Refatoração do código para maior clareza e eficiência * Adição de sugestões de senhas fortes * Implementação de feedback visual em tempo real * Adição de suporte para exportação de relatórios

**v1.2** - 2024-08-26 - Guilherme Augusto * Implementação da função para gerar senha segura * Relatório detalhado com feedback completo * Mensagem de senha forte adicionada

## Contribuindo
Sinta-se à vontade para abrir issues ou pull requests se encontrar problemas ou desejar adicionar novas funcionalidades.

Esta documentação fornece uma introdução abrangente ao projeto, explicando como ele funciona, como configurá-lo e como usá-lo. Você pode ajustar os detalhes conforme necessário para melhor refletir as especificidades do seu projeto.