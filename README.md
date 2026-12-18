# Apoio de horas

Ferramenta de apoio para estimar as horas de desenvolvimento de automações. Você escolhe a complexidade do fluxo, detalha as atividades e exporta o resultado para Excel, sempre em horas inteiras.

**Acesse:** https://wellingtonrsc.github.io/apoio-calculos-horas/

## Como usar

1. Preencha **Cliente** e **Fluxo**.
2. Escolha a **Complexidade**: Alto, Médio ou Baixo.
3. Em **Desenvolvimento**, informe as horas. Para detalhar, use uma linha por atividade, quantas precisar. A soma é arredondada para horas inteiras.
4. Veja as horas de cada etapa e o total na coluna da direita:
   - Levantamento de requisitos
   - Desenvolvimento
   - Homologação
   - Lançamento em produção
   - Operação assistida
5. Clique em **Exportar para Excel** para baixar a planilha, ou em **Copiar tabela para colar** para levar os valores direto ao Excel.

## Ajustar os parâmetros

As horas de requisitos, homologação, lançamento e operação assistida vêm de uma tabela por complexidade. Os valores iniciais são exemplos. Para adaptar ao padrão do seu time, abra **Parâmetros por complexidade** e edite os números. O botão **Restaurar valores de exemplo** volta ao padrão.

## Planilha exportada

O arquivo `.xlsx` traz as abas Resumo, Detalhamento e Parâmetros, com fórmulas ativas. Ao trocar a complexidade na aba Resumo, as horas das etapas são recalculadas.

## Privacidade

Tudo roda no navegador. Nenhum dado é enviado para servidor. O que você digita fica salvo apenas no seu próprio navegador.

## Requisitos

Um navegador atual e conexão com a internet, porque a página carrega a biblioteca [ExcelJS](https://github.com/exceljs/exceljs) e as fontes Inter e Space Grotesk.

## Responsável

Wellington Coimbra
