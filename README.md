# Interface SISAB SDS

Interface web para geração de macros do Ui.Vision RPA voltadas à automação da coleta de dados no SISAB. O projeto tem como objetivo facilitar a extração de indicadores de saúde, permitindo que usuários sem conhecimento técnico em automação consigam gerar macros prontas para uso.

## Objetivo

Automatizar etapas repetitivas realizadas no SISAB, como seleção de competências, indicadores e parâmetros de consulta, gerando dados em formato CSV para posterior organização, análise e uso em dashboards.

## Funcionalidades

* Geração automática de macros em JSON para o Ui.Vision RPA.
* Seleção de competências de referência.
* Coleta de dados dos últimos meses a partir de uma competência informada.
* Configuração de indicadores do SISAB.
* Extração dos resultados em arquivo CSV.
* Apoio à padronização de processos de coleta e cálculo de indicadores.
* Interface simples para uso por equipes técnicas e não técnicas.

## Tecnologias utilizadas

* HTML
* CSS
* JavaScript
* Ui.Vision RPA
* SISAB

## Como usar

1. Acesse a interface web do projeto.
2. Preencha os campos solicitados, como competência de referência, indicador e demais parâmetros.
3. Clique para gerar o arquivo JSON da macro.
4. Importe o JSON no Ui.Vision RPA.
5. Execute a macro no navegador.
6. Ao final da execução, consulte o arquivo CSV gerado pelo Ui.Vision.

## Saída esperada

A macro gera um arquivo CSV contendo os dados extraídos do SISAB, com informações relacionadas à competência, indicador selecionado e valores coletados.

Esses dados podem ser utilizados em planilhas, bancos de dados, relatórios técnicos ou dashboards de monitoramento.

## Aplicação

Este projeto foi desenvolvido para apoiar atividades da SDS/UnB relacionadas à automação de processos, monitoramento de indicadores e organização de dados provenientes do SISAB.

## Observações

* É necessário ter a extensão Ui.Vision RPA instalada no navegador.
* O sistema SISAB deve estar acessível no momento da execução da macro.
* A macro deve ser executada conforme as orientações exibidas na interface.
* O CSV gerado fica disponível na aba CSV do Ui.Vision.

## Desenvolvido por

Arthur Marreiros da Silva
GT2 SDS/UnB
::: 
