# Pesquisa e Relatórios de Doadores (Excel)

Planilha desenvolvida em Microsoft Excel (`.xlsx`) voltada ao cadastro, cruzamento geográfico e geração de relatórios dinâmicos de doadores a partir de múltiplos critérios de consulta, como estado, região, sexo, tipo sanguíneo e CPF.

## 📋 Visão Geral

O projeto integra uma base de dados de doadores a uma tabela auxiliar das unidades federativas do Brasil, permitindo o preenchimento automático de informações geográficas e a emissão de relatórios segmentados por diferentes filtros de pesquisa.

## 🗂️ Estrutura da Pasta de Trabalho

A planilha é organizada em três abas principais:

* **`4-Pesquisa`:** Base principal de doadores contendo identificação (`Nome`, `CPF`, `Data_nasc`, `Sexo`), dados biométricos e clínicos (`Altura`, `Peso`, `Tipo_sanguineo`) e localização (`Sigla_Estado_Doador`, `Estado_Nome_Doador`, `Capital_Nome_Doador`, `Região_Nome_Doador`), preenchidos automaticamente por funções de busca.
* **`Estados`:** Tabela de referência com siglas, nomes dos estados, capitais e regiões do Brasil para suporte ao cruzamento de dados.
* **`Relatórios de doadores`:** Painel de consultas estruturadas com blocos de pesquisa filtrados por critérios específicos (Estado, Região, Sexo, Tipo Sanguíneo e CPF), exibindo os registros correspondentes da base.

## ⚙️ Recursos Técnicos Utilizados

* **Funções de Pesquisa e Referência (`PROCV` e `PROCX`):** Automação da busca de estado, capital e região a partir da sigla da UF do doador.
* **Relatórios Segmentados por Critério:** Estruturação de consultas direcionadas por estado, região geográfica, sexo, tipagem sanguínea e CPF.
* **Modelagem Relacional em Planilha:** Separação entre base transacional (`4-Pesquisa`), tabela dimensão (`Estados`) e camada de visualização (`Relatórios de doadores`).

## 🚀 Como Utilizar

1. Faça o download do arquivo `.xlsx` neste repositório.
2. Abra no **Microsoft Excel** (versão 2019, 365 ou superior para compatibilidade total com `PROCX`).
3. Navegue até a aba **`Relatórios de doadores`** para visualizar os filtros aplicados por estado, região, sexo, tipo sanguíneo e CPF.

## 🔒 Nota sobre Privacidade

Os números de CPF e registros presentes na base são dados fictícios utilizados exclusivamente para fins educacionais e de demonstração.
