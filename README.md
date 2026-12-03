## Funcionalidades

- Leitura de planilhas Excel
- Inclusão de novo faturamento direto pelo programa, com backup automático
- Períodos de declaração: últimos 12 meses, últimos 24 meses ou ano corrente
- PDF com tabela de faturamento, município/data e assinaturas

## Estrutura da planilha

O programa usa a **primeira aba** do arquivo.

| Célula | Conteúdo | Obrigatório |
|--------|----------|-------------|
| A1 | Razão social | Sim |
| A2 | CNPJ | Sim |
| A3 | Endereço | Sim |
| A4 | Nome do sócio | Não |
| A5 | Cargo do sócio | Não |
| A6 | CPF do sócio | Não |

**Tabela de faturamento**

- A coluna B contém o mês e a coluna C contém o valor.
- A tabela começa na primeira linha da coluna B com um mês (data do Excel ou texto como `set/2026` ou `09/2026`).
- A tabela termina na linha com a palavra `Total` na coluna B.
- Os valores devem estar em **reais completos** (ex.: `11.580.795,25`), nunca em milhares.
- Os meses devem estar em ordem cronológica e sem duplicidade.
- Deixe uma linha livre abaixo do `Total` para novas inclusões.

## Como usar

1. Clique em **Selecionar planilha** e confirme que os valores estão em reais completos.
2. Para incluir um mês, informe o mês (`set/2026`) e o valor, e clique em **Incluir faturamento**.
3. Escolha o período da declaração.
4. Informe o município e escolha a data atual ou outra data.
5. Clique em **Gerar faturamento em PDF**.

## Assinaturas no PDF

- **Com dados do sócio (A4 a A6):** assinatura da Amanda à esquerda e do sócio à direita.
- **Sem dados do sócio:** apenas a assinatura da Amanda, centralizada.

## Comportamentos importantes

- Antes de cada inclusão, o app salva um backup em `Backups_Faturamento`, na pasta da planilha.
- A leitura é interrompida se houver mês duplicado ou inválido, e a mensagem indica as células envolvidas.
- O PDF só é gerado se não faltar nenhum mês do período escolhido.


