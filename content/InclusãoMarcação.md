---
title: Inclusão de Marcação no IKPonto WEB
---
# Inclusão de Marcação no IKPonto WEB

## 1. Para que serve

A inclusão de marcação serve para inserir manualmente uma batida de ponto no espelho do colaborador quando ele esqueceu de registrar algum horário (como a volta do almoço) ou estava em serviço externo.

* É realizada diretamente no menu **Movimento > Controle do Ponto**.
* Corrige ocorrências como **Falta de Marcação** causadas por ausência de batida.
* Toda inclusão fica sinalizada automaticamente na coluna **Ocorrência** com a letra **`I`** (de inclusão) e exibe a justificativa utilizada na coluna **Observação**.

## 2. Passo a passo

### Pré-requisito (se necessário)

Caso ainda não exista uma justificativa adequada para o motivo da inclusão (como *Esquecimento* ou *Serviço Externo*):

1. Acesse **Cadastros > Justificativas**.
2. Clique em **+ Nova**.
3. Preencha a **Descrição** (ex.: `Esquecimento`).
4. No campo **Tipo**, selecione **Inclusão de marcação**.
5. Clique em **Salvar**.

### Como incluir a marcação no espelho de ponto

1. Acesse **Movimento > Controle do Ponto**.
2. Selecione a **Empresa (CNPJ)**, filtre por **Escala de horários**, **Centro de custo** ou busque diretamente pelo **Crachá ou nome do funcionário**.
3. Na linha do colaborador, clique no botão **Marcações**.
4. Localize o dia com a ausência de batida e clique em **Ações > Editar marcações**.
5. Na janela que abrir, clique na aba **Marcações Inseridas**.
6. Clique em **Novo**, informe o **horário** da batida que faltou e selecione a **Justificativa** (ex.: `Esquecimento`).
7. Confirme os dados e clique em **Salvar**.

Após salvar, a marcação incluída aparecerá na linha do dia, junto com a letra **`I`** na coluna **Ocorrência** e o motivo na coluna **Observação**.

## 3. Erros comuns e como resolver

* **A justificativa desejada não aparece na lista ao inserir a marcação:**
  * *Como resolver:* Verifique em **Cadastros > Justificativas** se o motivo está cadastrado com o **Tipo** definido exatamente como **Inclusão de marcação**. Justificativas de outros tipos (como *Abonar horas* ou *Explicação*) não servem para inserir batidas.

* **Tentar incluir a batida na aba `Marcações REP/Pré-assinaladas`:**
  * *Como resolver:* A aba `Marcações REP/Pré-assinaladas` mostra apenas as batidas reais coletadas do relógio de ponto (ou pré-assinaladas) e serve para *descartar* marcações irregulares. Para adicionar uma nova batida, é necessário clicar na aba **Marcações Inseridas**.

* **Não localizar o colaborador ou o botão de edição:**
  * *Como resolver:* Confirme se o **CNPJ** e o **período** selecionados em **Movimento > Controle do Ponto** estão corretos. Para abrir o espelho diário e ter acesso ao botão **Ações > Editar marcações**, clique primeiro em **Marcações** na linha do funcionário.

* **Aparecer a letra `I` na coluna `Ocorrência` após salvar:**
  * *Como resolver:* Isso não é um erro. É o indicador padrão do sistema para registrar que naquele dia houve uma **inclusão manual** de marcação.

## 4. Perguntas para fazer ao usuário no diagnóstico

1. **Você já acessou `Movimento > Controle do Ponto` e abriu o botão `Marcações` do colaborador?**
2. **Na janela `Editar Marcações`, você clicou na aba `Marcações Inseridas` e depois em `Novo`?**
3. **A justificativa que você quer usar está cadastrada em `Cadastros > Justificativas` com o tipo `Inclusão de marcação`?**
4. **O período do espelho de ponto já foi fechado ou concluído?** *(Caso esteja trancado, não será possível lançar alterações no espelho.)*
5. **Após clicar em `Salvar`, a nova batida e a letra `I` apareceram na coluna `Ocorrência` do dia correspondente?**