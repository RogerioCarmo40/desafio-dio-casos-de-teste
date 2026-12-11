# Desafio DIO — Prompt para Geração de Casos de Teste

Este repositório contém a entrega do desafio prático **"Criar um prompt para gerar casos de teste de uma feature"**, desenvolvido no **Bootcamp AFYA — Agentes de IA para Desenvolvedores** da [DIO](https://www.dio.me/).

O objetivo do projeto é demonstrar a aplicação de técnicas de **Engenharia de Prompt** combinadas a práticas de **Engenharia de QA** para estruturar um prompt reutilizável, claro e livre de ambiguidades capaz de gerar uma suíte de casos de teste profissional para a funcionalidade de **Transferência via Pix** em um aplicativo bancário digital.

---

## Prompt Final para Geração de Casos de Teste

```markdown
Atue como um Engenheiro de QA Sênior especializado em testes funcionais de sistemas financeiros.
Sua tarefa é analisar a especificação abaixo e elaborar uma suíte de casos de teste clara, rastreável e pronta para execução.

### 1. Funcionalidade
Transferência via Pix

### 2. Produto
Aplicativo bancário digital (conta corrente pessoa física) que permite aos clientes movimentar recursos de forma instantânea, 24 horas por dia, com foco na realização segura de transferências financeiras via Pix entre contas bancárias.

### 3. Quem executa essa ação
Cliente pessoa física já autenticado no aplicativo bancário, com conta corrente cadastrada e acesso ao menu de operações financeiras pelo smartphone.

### 4. O caminho principal, passo a passo
1. Na tela inicial do aplicativo, o cliente acessa a opção "Pix" e seleciona "Transferir".
2. Na tela de destino, informa a "Chave Pix" do destinatário (CPF, CNPJ, e-mail, telefone ou chave aleatória) e toca em "Continuar".
3. O sistema valida o formato da chave, consulta os dados do destinatário e exibe a tela de valor contendo o saldo disponível em conta, o campo obrigatório "Valor (R$)" e o campo opcional "Descrição".
4. O cliente preenche o valor desejado (e, opcionalmente, a descrição) e toca em "Continuar".
5. O sistema exibe a tela de revisão com nome e instituição do destinatário, chave Pix, valor, descrição (quando preenchida) e as opções "Voltar/Cancelar" e "Confirmar transferência".
6. O cliente toca em "Confirmar transferência", informa seu "PIN transacional" de 4 dígitos na tela de autenticação e toca em "Confirmar".
7. O sistema valida o PIN, debita o valor do saldo disponível da conta e exibe a tela de comprovante com confirmação da transferência, dados do destinatário, valor transferido e data/hora da operação.

### 5. Regras de negócio
- **RN01 — Validação de Chave Pix e campos obrigatórios:** Os campos "Chave Pix" e "Valor (R$)" são obrigatórios. A chave deve respeitar um formato válido (CPF, CNPJ, e-mail, telefone ou chave aleatória) e não pode pertencer à própria conta do remetente.
- **RN02 — Limites de valor e horário:** O valor mínimo por transferência é de R$ 0,01. No período diurno (das 06h00 às 19h59), o limite máximo por transferência é de R$ 5.000,00. No período noturno (das 20h00 às 05h59), o limite máximo por transferência é de R$ 1.000,00.
- **RN03 — Saldo, permissão de conta e autenticação:** O saldo disponível em conta deve ser maior ou igual ao valor da transferência (não é permitido utilizar cheque especial). Apenas contas com status "Ativa" podem realizar transferências (contas "Bloqueadas" ou "Inativas" são impedidas). A efetivação exige um PIN transacional válido de 4 dígitos; após 3 tentativas incorretas consecutivas, a funcionalidade de transferência é bloqueada temporariamente.

### 6. Tipos de caso obrigatórios
Gere casos de teste distribuídos entre as quatro categorias abaixo:
- **Caminho feliz:** Execução padrão concluída com sucesso.
- **Caminho alternativo:** Variações válidas do fluxo principal (ex.: preenchimento de campo opcional ou cancelamento na tela de revisão).
- **Erro e validação:** Cenários negativos cobrindo explicitamente todas as regras de negócio (RN01, RN02 e RN03).
- **Borda:** Valores no limite exato aceito e imediatamente fora do limite (mínimo, limite diurno e limite noturno).

### 7. Formato da resposta
Retorne exatamente **12 casos de teste** organizados em uma **tabela Markdown** com as seguintes colunas, exatamente nesta ordem:
`ID` | `Título` | `Tipo` | `Pré-condição` | `Passos` | `Resultado esperado`

Use identificadores sequenciais no formato `CT-01` até `CT-12`.

### 8. Restrições ("O que evitar")
- **Não invente** telas, botões, campos, integrações ou regras que não estejam descritos nesta especificação (ex.: não cite agendamento, QR Code, biometria, comprovante por WhatsApp ou favoritos).
- **Não repita** casos de teste nem crie variações redundantes que validem exatamente a mesma condição.
- **Não use resultados esperados vagos** (como "funciona corretamente", "exibe erro" ou "sistema valida"). Descreva sempre o comportamento observável, a mudança de tela/estado, a preservação ou débito do saldo e o motivo explícito da mensagem exibida ao usuário.

### 9. Instrução de refinamento final
Antes de apresentar a tabela de casos de teste, liste de forma objetiva em tópicos quaisquer **pontos ambíguos ou lacunas** identificados na especificação que deveriam ser alinhados com o time de Produto/Negócio antes da execução em produção.
```

---

## Exemplo de Saída Gerada

### Pontos Ambíguos e Lacunas Identificados na Especificação

Antes da execução dos testes em ambiente produtivo, recomenda-se alinhar com Produto/Negócio os seguintes pontos não detalhados na especificação:

1. **Fuso horário dos limites diurno/noturno (RN02):** Não está especificado se a janela de horário (06h00–19h59 / 20h00–05h59) considera o horário oficial de Brasília (BRT/UTC-3) no servidor ou o horário local do dispositivo do cliente.
2. **Natureza do limite (por transação vs. cumulativo) (RN02):** A regra define o teto "por transferência", mas não informa se existe limite cumulativo diário/noturno somando múltiplas transferências no mesmo período.
3. **Duração e desbloqueio do bloqueio temporário por PIN (RN03):** Não é informado por quanto tempo a funcionalidade permanece bloqueada após 3 tentativas incorretas consecutivas de PIN transacional, nem qual fluxo o usuário deve seguir para desbloqueá-la.
4. **Limites do campo opcional "Descrição":** Não há definição de tamanho máximo de caracteres ou restrição de caracteres especiais permitidos no campo "Descrição".
5. **Chave Pix com formato válido, mas inexistente no DICT:** A especificação menciona validação de formato e consulta de dados do destinatário, mas não detalha o comportamento esperado caso uma chave estruturalmente válida não esteja cadastrada em nenhuma instituição.

### Casos de Teste — Transferência via Pix

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT-01 | Transferência Pix concluída com sucesso no período diurno | Caminho feliz | Cliente autenticado com conta "Ativa", saldo disponível de R$ 1.000,00, horário entre 06h00 e 19h59, chave Pix CPF válida de terceiros. | 1. Na tela inicial, acessar "Pix" > "Transferir".<br>2. Informar a chave Pix CPF válida e tocar em "Continuar".<br>3. Informar o valor `250,00` sem preencher descrição e tocar em "Continuar".<br>4. Na tela de revisão, conferir os dados e tocar em "Confirmar transferência".<br>5. Informar o PIN transacional válido de 4 dígitos e tocar em "Confirmar". | O valor de R$ 250,00 é debitado do saldo (novo saldo disponível: R$ 750,00) e o aplicativo exibe a tela de comprovante com confirmação da transferência, nome e instituição do destinatário, valor de R$ 250,00 e data/hora da operação. |
| CT-02 | Transferência Pix com chave e-mail e descrição opcional preenchida | Caminho alternativo | Cliente autenticado com conta "Ativa", saldo disponível de R$ 500,00, horário entre 06h00 e 19h59, chave Pix e-mail válida de terceiros. | 1. Acessar "Pix" > "Transferir".<br>2. Informar a chave Pix de e-mail válida e tocar em "Continuar".<br>3. Informar o valor `120,00` e preencher o campo "Descrição" com `Pagamento aula`.<br>4. Tocar em "Continuar" e revisar os dados exibidos.<br>5. Tocar em "Confirmar transferência", informar o PIN válido e tocar em "Confirmar". | A tela de revisão exibe a descrição `Pagamento aula` junto aos demais dados. Após a confirmação do PIN, R$ 120,00 são debitados (novo saldo: R$ 380,00) e a tela de comprovante confirma a operação com dados do destinatário, valor e data/hora. |
| CT-03 | Cancelamento da transferência na tela de revisão antes da autenticação | Caminho alternativo | Cliente autenticado com conta "Ativa", saldo disponível de R$ 800,00, chave Pix telefone válida de terceiros. | 1. Acessar "Pix" > "Transferir".<br>2. Informar a chave Pix telefone válida e tocar em "Continuar".<br>3. Informar o valor `300,00` e tocar em "Continuar".<br>4. Na tela de revisão, tocar em "Voltar/Cancelar". | A transferência não é efetivada, a tela de autenticação de PIN não é exibida, o cliente retorna à etapa anterior/fluxo cancelado e o saldo disponível permanece inalterado em R$ 800,00. |
| CT-04 | Bloqueio por chave Pix em branco ou em formato inválido (RN01) | Erro e validação | Cliente autenticado com conta "Ativa" na tela de destino do fluxo "Pix" > "Transferir". | 1. Deixar o campo "Chave Pix" vazio e tocar em "Continuar".<br>2. Em seguida, preencher o campo "Chave Pix" com `abc-123` (formato inválido) e tocar em "Continuar". | Em ambas as tentativas, o sistema impede o avanço para a tela de valor e exibe mensagem clara indicando que a chave Pix é obrigatória (1ª tentativa) e que o formato informado é inválido (2ª tentativa), mantendo o usuário na tela de destino. |
| CT-05 | Bloqueio de transferência para chave Pix da própria conta (RN01) | Erro e validação | Cliente autenticado com conta "Ativa", possuindo uma chave Pix CPF vinculada à própria conta corrente. | 1. Acessar "Pix" > "Transferir".<br>2. Informar a chave Pix CPF pertencente à própria conta do remetente.<br>3. Tocar em "Continuar". | O sistema bloqueia o prosseguimento para a tela de valor e exibe mensagem informando que não é permitido realizar transferência Pix para uma chave da própria conta. |
| CT-06 | Bloqueio por saldo disponível insuficiente (RN03) | Erro e validação | Cliente autenticado com conta "Ativa", saldo disponível de R$ 150,00 (mesmo que haja cheque especial), horário entre 06h00 e 19h59, chave Pix válida de terceiros. | 1. Acessar "Pix" > "Transferir" e informar chave Pix válida.<br>2. Na tela de valor, informar `150,01` e tocar em "Continuar". | O sistema impede o avanço para a tela de revisão, exibe mensagem informando que o saldo disponível é insuficiente para a operação (sem utilizar cheque especial) e mantém o saldo inalterado em R$ 150,00. |
| CT-07 | Impedimento de transferência para conta com status Bloqueada (RN03) | Erro e validação | Cliente autenticado cuja conta corrente está com status "Bloqueada", possuindo saldo disponível de R$ 500,00. | 1. Na tela inicial, acessar "Pix" > "Transferir".<br>2. Tentar iniciar ou concluir o envio de uma transferência válida. | O sistema impede a realização da transferência, exibe mensagem informando que a conta não possui permissão para efetuar transferências devido ao status bloqueado e mantém o saldo inalterado em R$ 500,00. |
| CT-08 | Bloqueio temporário após 3 tentativas consecutivas de PIN incorreto (RN03) | Erro e validação | Cliente autenticado com conta "Ativa", saldo disponível de R$ 400,00, na tela de autenticação de PIN após confirmar revisão de transferência de R$ 50,00. | 1. Informar um PIN incorreto de 4 dígitos e tocar em "Confirmar".<br>2. Repetir o passo 1 pela segunda vez consecutiva.<br>3. Informar um PIN incorreto pela terceira vez consecutiva e tocar em "Confirmar". | Nas 2 primeiras tentativas, o sistema recusa a operação e exibe mensagem de PIN transacional incorreto. Na 3ª tentativa consecutiva, a transferência é cancelada, o saldo permanece em R$ 400,00 e o sistema exibe mensagem informando o bloqueio temporário da funcionalidade de transferência. |
| CT-09 | Transferência com valor no limite mínimo exato permitido (R$ 0,01) | Borda | Cliente autenticado com conta "Ativa", saldo disponível de R$ 10,00, horário entre 06h00 e 19h59, chave Pix aleatória válida de terceiros. | 1. Acessar "Pix" > "Transferir" e informar a chave Pix aleatória válida.<br>2. Na tela de valor, informar `0,01` e tocar em "Continuar".<br>3. Revisar os dados, tocar em "Confirmar transferência", informar o PIN válido e tocar em "Confirmar". | A transferência de R$ 0,01 é aprovada, o saldo disponível é atualizado para R$ 9,99 e a tela de comprovante é exibida com confirmação da operação, valor de R$ 0,01, dados do destinatário e data/hora. |
| CT-10 | Transferência no limite máximo exato do período diurno (R$ 5.000,00) | Borda | Cliente autenticado com conta "Ativa", saldo disponível de R$ 6.000,00, horário às 19h59 (período diurno), chave Pix CNPJ válida de terceiros. | 1. Acessar "Pix" > "Transferir" e informar a chave Pix CNPJ válida.<br>2. Na tela de valor, informar `5.000,00` e tocar em "Continuar".<br>3. Revisar os dados, tocar em "Confirmar transferência", informar o PIN válido e tocar em "Confirmar". | A transferência de R$ 5.000,00 é aceita dentro do limite diurno, o saldo disponível é atualizado para R$ 1.000,00 e a tela de comprovante confirma a operação com dados do destinatário, valor e data/hora. |
| CT-11 | Bloqueio de transferência imediatamente acima do limite diurno (R$ 5.000,01) | Borda | Cliente autenticado com conta "Ativa", saldo disponível de R$ 6.000,00, horário entre 06h00 e 19h59, chave Pix válida de terceiros. | 1. Acessar "Pix" > "Transferir" e informar uma chave Pix válida.<br>2. Na tela de valor, informar `5.000,01` e tocar em "Continuar". | O sistema bloqueia o avanço para a tela de revisão, exibe mensagem informando que o valor excede o limite máximo permitido para o período diurno (R$ 5.000,00) e mantém o saldo disponível em R$ 6.000,00. |
| CT-12 | Bloqueio de transferência imediatamente acima do limite noturno (R$ 1.000,01) | Borda | Cliente autenticado com conta "Ativa", saldo disponível de R$ 2.000,00, horário às 20h00 (período noturno), chave Pix válida de terceiros. | 1. Acessar "Pix" > "Transferir" e informar uma chave Pix válida.<br>2. Na tela de valor, informar `1.000,01` e tocar em "Continuar". | O sistema bloqueia o avanço para a tela de revisão, exibe mensagem informando que o valor excede o limite máximo permitido para o período noturno (R$ 1.000,00) e mantém o saldo disponível em R$ 2.000,00. |
