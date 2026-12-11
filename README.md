# Desafio DIO — Prompt para Geração de Casos de Teste de uma Feature

Este repositório apresenta a solução do desafio prático da **DIO** (*"Criar um prompt para gerar casos de teste de uma feature"*), estruturada sob a perspectiva de **Engenharia de QA Sênior** e **Engenharia de Prompt**.

O objetivo é disponibilizar um **prompt completo, reutilizável e livre de ambiguidades** para gerar casos de teste funcionais de alta qualidade, acompanhado de um **exemplo completo de saída gerada** aplicado a uma funcionalidade real de sistema bancário (**Transferência via Pix por Chave**).

---

## Prompt Final (Reutilizável)

Copie o bloco abaixo para utilizar ou adaptar o prompt para qualquer funcionalidade:

```markdown
Atue como um Engenheiro de QA Sênior especialista em testes funcionais, análise de valor limite (BVA) e validação de regras de negócio. Analise rigorosamente a especificação abaixo e gere os casos de teste solicitados.

### Funcionalidade
Transferência via Pix por Chave

### Produto
Aplicativo móvel do banco digital **AuraBank**, voltado para clientes Pessoa Física (PF) gerenciarem sua conta corrente, consultarem saldo/extrato e realizarem pagamentos instantâneos 24 horas por dia, 7 dias por semana.

### Quem executa essa ação
Cliente titular Pessoa Física (PF), autenticado no aplicativo móvel em um dispositivo habilitado, com conta corrente ativa e saldo disponível, que deseja transferir valores para outra conta utilizando uma chave Pix.

### O caminho principal, passo a passo
1. Na **Tela Inicial**, o cliente toca na opção **Área Pix**.
2. Na **Área Pix**, o cliente seleciona **Transferir**.
3. Na tela **Destinatário**, o cliente informa a **Chave Pix** do recebedor e toca em **Continuar**.
4. O sistema valida o formato da chave, consulta os dados do destinatário no diretório Pix (DICT) e exibe a tela **Valor da Transferência** com o nome completo e a instituição do destinatário.
5. O cliente preenche o campo **Valor**, opcionalmente preenche o campo **Descrição**, e toca em **Revisar**.
6. Na tela **Revisão**, o cliente confere destinatário, instituição, valor e descrição, e toca em **Confirmar transferência**.
7. O aplicativo solicita a **Senha Transacional de 4 dígitos**; o cliente informa a senha válida.
8. O sistema debita o valor da conta corrente de origem, conclui a liquidação instantânea e exibe a tela **Comprovante** com o resumo da operação e as opções **Compartilhar** e **Voltar ao início**.

### Regras de negócio que valem para essa funcionalidade
1. **Validação de formato e campos obrigatórios:**
   - O campo **Chave Pix** é obrigatório, deve corresponder a um formato válido de CPF (11 dígitos), CNPJ (14 dígitos), e-mail válido, telefone celular no padrão brasileiro (+55 + DDD + 9 dígitos) ou chave aleatória (UUID v4 de 36 caracteres), e deve estar cadastrada no DICT.
   - O campo **Valor** é obrigatório e deve ser numérico maior que zero.
   - O campo **Descrição** é opcional e aceita no máximo **140 caracteres**.
2. **Limites numéricos, temporais e de saldo:**
   - O valor mínimo por transferência é **R$ 0,01**.
   - O limite máximo por transação e acumulado no período é de **R$ 5.000,00** no período diurno (**06h00 às 19h59**, horário de Brasília) e de **R$ 1.000,00** no período noturno (**20h00 às 05h59**, horário de Brasília).
   - O valor informado não pode ser superior ao **saldo disponível** na conta corrente do cliente.
3. **Regras de permissão e segurança:**
   - Apenas clientes com conta corrente no status **Ativa** (não bloqueada, suspensa ou encerrada) e operando em um **Dispositivo Confiável** podem realizar transferências Pix.
   - A confirmação exige uma **Senha Transacional de 4 dígitos** válida. Após **3 tentativas consecutivas incorretas**, a transferência é cancelada e a senha transacional é bloqueada preventivamente.
4. **Restrição de conta de destino:**
   - Não é permitido realizar transferência Pix para uma chave vinculada à **mesma conta corrente de origem**.

### Tipos de caso obrigatórios
Os casos de teste devem cobrir obrigatoriamente as 4 categorias abaixo:
- **Caminho feliz:** Execução bem-sucedida do fluxo principal de ponta a ponta.
- **Caminho alternativo:** Variações válidas previstas no fluxo (ex.: uso de campo opcional, outro formato válido de chave ou cancelamento/retorno antes da confirmação).
- **Erro e validação:** Cobertura explícita de cada regra de negócio descrita (formato/chave inexistente, saldo insuficiente, permissão de conta/dispositivo, bloqueio por senha transacional e restrição de mesma conta).
- **Borda:** Análise de valor limite testando valores exatamente no limite permitido e imediatamente fora do limite (mínimo, máximo diurno/noturno e transições).

### Formato da resposta
Gere exatamente **12 casos de teste** organizados em uma **tabela Markdown** com as seguintes colunas, exatamente nesta ordem:
`ID` | `Título` | `Tipo` | `Pré-condição` | `Passos` | `Resultado esperado`

### Restrições ("O que evitar")
- **Não invente** campos, telas, botões, métodos de autenticação (como biometria/Face ID), agendamentos, QR Code ou regras que não estejam explicitamente descritos na especificação.
- **Não repita** cenários nem crie casos redundantes que testem exatamente a mesma condição.
- **Não use resultados esperados vagos** (como "funciona corretamente", "sistema valida", "exibe erro genérico"); descreva sempre o comportamento observável esperado, o impacto no saldo, o bloqueio/avanço de tela e o feedback claro ao usuário.

### Instrução de refinamento final
**Antes da tabela de casos de teste**, liste de forma objetiva quaisquer **pontos ambíguos, lacunas ou premissas** encontrados na especificação que precisariam ser alinhados com o time de Produto/Negócio antes da execução em produção.
```

---

## Exemplo de Saída Gerada

Abaixo está o resultado completo produzido a partir da execução do prompt acima.

### Pontos Ambíguos e Lacunas Identificadas na Especificação

Antes da execução dos testes em ambiente de homologação/produção, recomenda-se alinhar com o time de Produto/Negócio os seguintes pontos:

1. **Comportamento em caso de indisponibilidade/timeout do DICT ou SPI:** A especificação não define o tempo limite (timeout) de resposta nem a mensagem ou estado da transação ("em processamento" vs. "cancelada") caso ocorra falha de comunicação após a digitação da senha transacional.
2. **Contabilização do limite acumulado no período:** Está definido que o limite é de R$ 5.000,00 (diurno) e R$ 1.000,00 (noturno) por transação e acumulado no período, mas não fica explícito se o valor transferido no período diurno consome parte do teto noturno do mesmo dia civil ou se os contadores são independentes por janela horária.
3. **Referência exata do relógio na transição de horário (19h59 → 20h00):** Não está especificado se a validação do período diurno/noturno considera o horário em que o cliente inicia o preenchimento na tela *Valor da Transferência* ou o horário exato do servidor no momento da confirmação com a senha transacional.
4. **Fluxo de desbloqueio da Senha Transacional:** A especificação informa o bloqueio preventivo após 3 tentativas consecutivas incorretas, mas não especifica se há um contador regressivo de tentativas exibido em tela nem qual mensagem orienta o cliente a redefinir a senha.
5. **Tratamento de caracteres especiais na Descrição:** O limite de 140 caracteres está claro, mas não há definição se o campo bloqueia a digitação no 141º caractere ou exibe erro ao tocar em *Revisar*, nem se emojis ou quebras de linha são permitidos.

### Tabela de Casos de Teste

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Transferência Pix com sucesso usando chave CPF no período diurno | Caminho feliz | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 1.500,00; horário de Brasília às 14h00; chave CPF de terceiro válida e cadastrada no DICT. | 1. Na **Tela Inicial**, tocar em **Área Pix**.<br>2. Selecionar **Transferir**.<br>3. Informar a chave Pix (CPF válido de terceiro) e tocar em **Continuar**.<br>4. Na tela **Valor da Transferência**, informar `R$ 250,00`, deixar **Descrição** em branco e tocar em **Revisar**.<br>5. Conferir os dados na tela **Revisão** e tocar em **Confirmar transferência**.<br>6. Informar a **Senha Transacional de 4 dígitos** válida. | O sistema debita exatamente R$ 250,00 da conta corrente (novo saldo disponível: R$ 1.250,00), conclui a liquidação instantânea e exibe a tela **Comprovante** contendo nome completo e instituição do destinatário, valor de R$ 250,00 e as opções **Compartilhar** e **Voltar ao início**. |
| **CT-02** | Transferência Pix com chave e-mail e descrição no limite exato de 140 caracteres | Caminho alternativo | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 500,00; horário de Brasília às 10h00; chave e-mail de terceiro válida no DICT. | 1. Acessar **Área Pix** > **Transferir**.<br>2. Informar uma chave Pix no formato de e-mail válido e tocar em **Continuar**.<br>3. Informar o valor `R$ 100,00` e preencher o campo **Descrição** com exatamente 140 caracteres.<br>4. Tocar em **Revisar**, conferir a descrição exibida e tocar em **Confirmar transferência**.<br>5. Informar a **Senha Transacional de 4 dígitos** válida. | O sistema aceita a chave e-mail e a descrição de 140 caracteres sem truncar o texto, debita R$ 100,00 (novo saldo: R$ 400,00) e exibe a tela **Comprovante** com a descrição integral e os botões **Compartilhar** e **Voltar ao início**. |
| **CT-03** | Desistência da transferência na tela de Revisão antes da confirmação | Caminho alternativo | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 800,00; horário de Brasília às 15h00; chave aleatória (UUID v4) válida no DICT. | 1. Acessar **Área Pix** > **Transferir**.<br>2. Informar a chave aleatória válida e tocar em **Continuar**.<br>3. Informar o valor `R$ 300,00` e tocar em **Revisar**.<br>4. Na tela **Revisão**, retornar à tela anterior sem tocar em **Confirmar transferência**. | Nenhuma solicitação de senha transacional é exibida, a transferência não é efetuada e o saldo da conta corrente permanece inalterado em R$ 800,00. |
| **CT-04** | Bloqueio ao informar Chave Pix com formato inválido ou inexistente no DICT | Erro e validação | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 500,00. | 1. Acessar **Área Pix** > **Transferir**.<br>2. No campo **Chave Pix**, informar um valor fora dos formatos permitidos (ex.: `12345`) e tocar em **Continuar**.<br>3. Em seguida, informar um CPF com 11 dígitos válidos, porém não cadastrado no DICT, e tocar em **Continuar**. | Em ambas as tentativas, o sistema impede o avanço para a tela **Valor da Transferência**, permanece na tela **Destinatário** e exibe mensagem clara indicando respectivamente formato de chave inválido (passo 2) e chave Pix não encontrada no DICT (passo 3). |
| **CT-05** | Impedimento de transferência com valor superior ao saldo disponível | Erro e validação | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo disponível de R$ 120,00; horário de Brasília às 11h00; chave celular (+55 + DDD + 9 dígitos) válida no DICT. | 1. Acessar **Área Pix** > **Transferir**.<br>2. Informar a chave celular válida e tocar em **Continuar**.<br>3. Na tela **Valor da Transferência**, informar `R$ 120,01` e tocar em **Revisar**. | O sistema bloqueia o avanço para a tela **Revisão**, exibe mensagem clara informando saldo insuficiente para o valor solicitado e mantém o saldo disponível inalterado em R$ 120,00. |
| **CT-06** | Bloqueio de transferência por conta corrente bloqueada ou dispositivo não confiável | Erro e validação | Cenário A: Cliente PF autenticado com conta corrente no status **Bloqueada** em Dispositivo Confiável.<br>Cenário B: Cliente PF autenticado com conta **Ativa** em dispositivo **não** habilitado como Dispositivo Confiável. | 1. Em cada cenário, acessar **Área Pix** > **Transferir**.<br>2. Tentar informar uma chave Pix válida e avançar até a conclusão da transferência. | O sistema impede a realização da transferência Pix em ambos os cenários, exibe mensagem específica informando a restrição de permissão (conta não ativa no Cenário A; dispositivo não confiável no Cenário B) e não realiza qualquer débito. |
| **CT-07** | Cancelamento da transferência e bloqueio da Senha Transacional após 3 tentativas incorretas | Erro e validação | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 1.000,00; chave Pix de terceiro válida no DICT. | 1. Acessar **Área Pix** > **Transferir**, informar chave válida, valor `R$ 50,00` e tocar em **Revisar** > **Confirmar transferência**.<br>2. Na solicitação de senha, informar uma senha de 4 dígitos incorreta (1ª tentativa).<br>3. Repetir o envio com senha incorreta (2ª tentativa).<br>4. Repetir o envio com senha incorreta (3ª tentativa consecutiva). | Nas duas primeiras tentativas, o sistema recusa a confirmação informando senha incorreta sem debitar o saldo. Na 3ª tentativa consecutiva incorreta, a transferência é cancelada, a **Senha Transacional** é alterada para o status **Bloqueada**, o sistema exibe aviso de bloqueio preventivo e o saldo permanece em R$ 1.000,00. |
| **CT-08** | Impedimento de transferência para chave vinculada à mesma conta de origem | Erro e validação | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 500,00; chave CPF cadastrada na própria conta corrente de origem do AuraBank. | 1. Acessar **Área Pix** > **Transferir**.<br>2. Informar a própria chave CPF vinculada à conta de origem.<br>3. Tocar em **Continuar**. | O sistema identifica que a chave pertence à mesma conta de origem, bloqueia a continuidade do fluxo, exibe mensagem informando que não é permitido transferir para a própria conta e mantém o saldo em R$ 500,00. |
| **CT-09** | Validação de valor imediatamente abaixo do limite mínimo (R$ 0,00) | Borda | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 500,00; chave Pix de terceiro válida no DICT. | 1. Acessar **Área Pix** > **Transferir** e informar chave válida.<br>2. Na tela **Valor da Transferência**, informar `R$ 0,00` e tocar em **Revisar**. | O sistema impede o avanço para a tela **Revisão**, exibe mensagem de validação informando que o valor mínimo permitido é R$ 0,01 e nenhuma transação é criada. |
| **CT-10** | Transferência exatamente no valor mínimo permitido (R$ 0,01) | Borda | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 10,00; horário de Brasília às 16h00; chave Pix de terceiro válida no DICT. | 1. Acessar **Área Pix** > **Transferir** e informar chave válida.<br>2. Na tela **Valor da Transferência**, informar exatamente `R$ 0,01` e tocar em **Revisar**.<br>3. Tocar em **Confirmar transferência** e informar a **Senha Transacional de 4 dígitos** válida. | A transferência é concluída com sucesso, o valor de R$ 0,01 é debitado (novo saldo disponível: R$ 9,99) e a tela **Comprovante** é exibida com o valor exato de R$ 0,01. |
| **CT-11** | Transferência exatamente no limite máximo noturno (R$ 1.000,00 às 20h00) | Borda | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 2.500,00; nenhuma transferência anterior no período noturno; horário de Brasília exatamente às **20h00**; chave CNPJ válida no DICT. | 1. Acessar **Área Pix** > **Transferir** e informar a chave CNPJ válida.<br>2. Informar exatamente `R$ 1.000,00` e tocar em **Revisar**.<br>3. Tocar em **Confirmar transferência** e informar a **Senha Transacional de 4 dígitos** válida. | O sistema aplica o teto noturno (20h00–05h59), aprova a transferência de R$ 1.000,00, debita o valor da conta (novo saldo: R$ 1.500,00) e exibe a tela **Comprovante**. |
| **CT-12** | Bloqueio de valor imediatamente acima do limite máximo noturno (R$ 1.000,01 às 20h00) | Borda | Cliente PF autenticado em Dispositivo Confiável; conta corrente **Ativa** com saldo de R$ 6.000,00; horário de Brasília exatamente às **20h00**; chave Pix de terceiro válida no DICT. | 1. Acessar **Área Pix** > **Transferir** e informar chave válida.<br>2. Na tela **Valor da Transferência**, informar `R$ 1.000,01` e tocar em **Revisar**. | O sistema identifica que o valor excede o limite noturno de R$ 1.000,00 (vigente das 20h00 às 05h59), impede o avanço para a tela **Revisão**, exibe mensagem clara sobre o limite noturno excedido e mantém o saldo inalterado em R$ 6.000,00. |
