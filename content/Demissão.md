# Lançamento de Demissão no IKPonto WEB

## 1. Para que serve

O lançamento de demissão serve para registrar um **afastamento definitivo** do colaborador no sistema:

* É realizado no menu **Movimento > Afastamentos**, utilizado para efetuar qualquer tipo de afastamento (férias, licença maternidade, demissão, entre outros).
* Faz com que a informação de desligamento conste no **espelho de ponto** do funcionário dentro do período especificado.
* Mantém o registro disponível para consulta na aba **Lista** (em *Movimento > Afastamentos*) e na aba **Histórico de Afastamentos** dentro do cadastro do funcionário.

## 2. Passo a passo

### Pré-requisito (se necessário)

Por padrão, os motivos de afastamento já vêm cadastrados no sistema (incluindo *Demitido*). Caso precise criar um novo motivo:

1. Acesse **Cadastros > Motivos de Afastamento**.
2. Clique em **+ Novo**.
3. Preencha a **Descrição** (ex.: `Demissão`).
4. Marque a caixa **Definitivo**.
5. Clique em **Salvar**.

### Lançamento da demissão

1. Acesse **Movimento > Afastamentos**.
2. Selecione a **Empresa (CNPJ)**.
3. Filtre por **Escala de horários** e/ou **Centro de custo** e clique em **Buscar** (a busca também pode ser feita apenas pelo **Crachá ou nome do funcionário**).
4. Na lista **Funcionários Disponíveis**, selecione o colaborador desejado e clique em **`>`** para movê-lo para **Funcionários Selecionados**.
5. No campo **Motivo**, selecione **Demitido** (ou o motivo definitivo correspondente).
6. Em datas, **desconsidere a Data início e preencha apenas a Data final** com a data da demissão. *(O sistema mantém a `Data início` preenchida automaticamente com a data do dia atual e não permite deixá-la em branco — basta ignorá-la.)*
7. Confirme os dados e clique em **Salvar**.

### Conferência e exclusão

* **Para conferir no histórico do módulo:** em *Movimento > Afastamentos*, acesse a aba **Lista**, filtre pela empresa, centro de custo e/ou funcionário e clique em **Buscar**.
* **Para excluir um lançamento errado:** na aba **Lista**, clique no ícone de **lixeira** ao lado do registro.
* **Para visualizar no cadastro:** acesse *Cadastros > Funcionários*, clique no ícone de **edição (lápis)** do colaborador e vá na aba **Histórico de Afastamentos** *(apenas visualização)*.

## 3. Erros comuns e como resolver

* **Tentar lançar a demissão em `Cadastros > Motivos de Afastamento` ou `Cadastros > Funcionários > Histórico de Afastamentos`:**
  * *Como resolver:* *Motivos de Afastamento* serve apenas para cadastrar os motivos, e o *Histórico de Afastamentos* no cadastro do funcionário é apenas para visualização. O lançamento deve ser feito sempre em **Movimento > Afastamentos**.

* **Tentar apagar a `Data início` ou se preocupar em alterá-la na demissão:**
  * *Como resolver:* Por ser um afastamento **definitivo**, apenas a **Data final** é considerada. O sistema preenche a `Data início` automaticamente com a data atual e não permite apagá-la; portanto, não é necessário mexer nesse campo. Se a **Data final** tiver sido informada incorretamente, acesse **Movimento > Afastamentos > Lista**, exclua o lançamento no ícone de **lixeira** e refaça corretamente.

* **Motivo de demissão não aparecer ou não estar marcado como definitivo:**
  * *Como resolver:* Verifique em **Cadastros > Motivos de Afastamento** se o motivo existe e se a opção **Definitivo** está marcada. Caso não exista, clique em **+ Novo**, cadastre a descrição, marque **Definitivo** e salve.

* **Selecionar o funcionário ou o motivo errado:**
  * *Como resolver:* Selecione com cuidado o motivo e os funcionários antes de salvar. Se ocorrer erro, vá até **Movimento > Afastamentos > Lista**, localize o registro e clique no ícone de **lixeira** para excluí-lo antes de lançar novamente.

## 4. Perguntas para fazer ao usuário no diagnóstico

1. **Onde você está tentando fazer o lançamento?** *(Confirmar se está em `Movimento > Afastamentos` e não em `Cadastros`.)*
2. **Qual motivo você selecionou?** *(Verificar se é um motivo cadastrado como **Definitivo**, como `Demitido`.)*
3. **A `Data final` foi preenchida com a data correta da demissão?** *(Lembrar ao usuário que ele pode ignorar a `Data início`, pois o sistema a mantém com a data atual e considera apenas a `Data final`.)*
4. **A empresa (CNPJ) e o colaborador selecionados na busca estão corretos?** *(Garantir que o funcionário foi movido para `Funcionários Selecionados`.)*
5. **O lançamento já aparece na aba `Lista` (em `Movimento > Afastamentos`)?** *(Se estiver incorreto, orientar a exclusão pelo ícone de lixeira e o novo lançamento.)*
## Relacionados
- [[Diagnóstico-Demissão.canvas|Árvore de diagnóstico]]
