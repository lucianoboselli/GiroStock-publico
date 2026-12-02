# GiroStock — guia das telas e dos botões

[← Voltar à apresentação](../README.md) · [Política de Privacidade](../POLITICA_DE_PRIVACIDADE.md)

**Acabou de instalar?** Comece pelo [guia rápido: baixei o app, e agora?](GUIA_RAPIDO.md).

Este guia acompanha as funções do GiroStock para estoque, clientes, vendas e compartilhamento. **As imagens são ilustrações com dados fictícios, baseadas na interface; não são capturas do aplicativo em execução.** Os números servem apenas como legenda e não aparecem no app. Os rótulos e as ações disponíveis podem variar conforme a versão e sua permissão na loja.

## 1. Estoque

<img src="imagens/estoque.png" alt="Tela ilustrativa de Estoque com seis pontos de referência" width="340">

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Conta** | Abre o menu da conta GiroStock, suas lojas, convites e acessibilidade. |
| **2** | **+ Produto** | Abre o cadastro da descrição de um produto. |
| **3** | **Buscar produto por descrição** | Filtra a lista para encontrar um produto. |
| **4** | **Linha do produto** | Mostra descrição e saldo em unidades. Deslize horizontalmente a linha para revelar as ações. |
| **5** | **Nova venda** | Inicia uma venda na loja selecionada. |
| **6** | **Barra inferior** | Alterna entre Estoque, Vendas, Clientes e Loja. A seção atual aparece destacada com borda. |

### Ações de um produto

| Ação | Quando usar |
| --- | --- |
| **Editar** | Corrigir a descrição do produto. Use **Salvar alterações** para concluir. |
| **Entrada** | Registrar quantas unidades chegaram à loja. Informe uma quantidade inteira positiva e use **Registrar entrada**. |
| **Histórico** | Consultar as movimentações daquele produto e acessar as vendas relacionadas. |
| **Salvar produto** | Concluir um novo cadastro de produto. |
| **Cancelar** | Sair do formulário sem concluir a edição em andamento. |

Cadastrar a descrição de um produto e registrar a entrada de unidades são ações diferentes. Para disponibilizar unidades para venda, registre a **Entrada**.

Se preferir botões visíveis em vez do gesto de deslizar, consulte as opções de acessibilidade no menu **Conta → Acessibilidade**. As ações de edição não ficam disponíveis para um membro com acesso apenas de consulta.

## 2. Nova venda

<img src="imagens/venda.png" alt="Tela ilustrativa de Nova venda com cliente e item fictícios" width="340">

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Selecionar cliente** | Abre a lista para escolher o cliente da venda. O cadastro de um cliente também pode ser iniciado nessa seleção. |
| **2** | **Quantidade em unidades** | Define quantas unidades daquele produto serão vendidas. |
| **3** | **Remover** | Retira o produto da venda que está sendo montada; não exclui o cadastro do produto. |
| **4** | **Adicionar à venda** | Inclui um produto da lista. Adicionar novamente o mesmo produto aumenta sua quantidade. |
| **5** | **Confirmar venda** | Confere cliente, itens e saldo e registra a venda. As quantidades são descontadas do estoque. |
| **6** | **Cancelar** | Encerra a montagem da venda sem registrá-la. |

Selecione um cliente e adicione pelo menos um produto, com quantidade inteira positiva. Se não houver saldo suficiente, revise os itens antes de confirmar.

**Em uma loja compartilhada, a confirmação da venda depende do servidor e de conexão com a internet.** Isso permite conferir o estoque utilizado pelos outros aparelhos. Uma consulta local não é uma confirmação de venda na nuvem.

### Histórico e correção de uma venda

Abra **Vendas**, na barra inferior. O campo **Buscar por cliente ou produto** ajuda a localizar o registro; os controles de ordenação organizam o histórico.

| Botão | O que faz |
| --- | --- |
| **Ver venda** | Abre os detalhes do registro, incluindo seus itens. |
| **Corrigir venda** | Abre a versão atual para ajustar cliente, produtos ou quantidades, quando sua permissão permite. |
| **Salvar correção** | Registra os ajustes e atualiza o estoque. É obrigatório informar o motivo da correção. |
| **Ver versão corrigida** | Acessa o novo registro a partir de uma versão anterior. |

Uma correção preserva o registro anterior e sua ligação com a versão corrigida. Use essa ação para corrigir um lançamento incorreto mantendo o histórico da operação.

## 3. Clientes

<img src="imagens/clientes.png" alt="Tela ilustrativa de Clientes com nomes fictícios" width="340">

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Cadastrar cliente** | Abre o formulário para cadastrar um cliente. |
| **2** | **Buscar cliente por nome** | Filtra os clientes da loja selecionada. |
| **3** | **Ver cliente** | Abre os detalhes do cliente e suas ações disponíveis. |
| **4** | **Barra inferior** | Alterna para as outras áreas principais do app. |

No cadastro, use **Salvar cliente** para concluir. Nos detalhes de um cliente:

- **Editar cliente:** altera as informações cadastrais.
- **Histórico de compras:** mostra as vendas relacionadas a ele.
- **Excluir cliente:** abre uma confirmação antes da exclusão do cadastro. Essa ação não é a exclusão da conta GiroStock.

Cadastre somente os dados necessários à operação da loja e limite o acesso da equipe conforme suas responsabilidades.

## 4. Loja e conta

<img src="imagens/loja.png" alt="Tela ilustrativa de Loja com os acessos às configurações, equipe e compartilhamento" width="340">

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Conta** | Abre as funções da conta GiroStock e a seleção das suas lojas. |
| **2** | **Cadastrar produto** | Outro caminho para abrir o cadastro de produtos. |
| **3** | **Equipe da loja** | Abre membros, convites e permissões da loja selecionada. |
| **4** | **Compartilhamento** | Mostra o modo de uso, o estado da sincronização e o acesso à configuração Firebase. |
| **5** | **Configurações da loja** | Reúne opções como alterar o nome e conferir o vínculo com a conta GiroStock. |
| **6** | **Barra inferior** | Alterna entre as áreas principais. |

### Menu Conta

| Opção | Para que serve |
| --- | --- |
| **Entrar ou criar conta / Meu perfil e acesso** | Criar ou acessar a conta GiroStock, conferir a confirmação do e-mail e recuperar acesso. |
| **Minhas lojas** | Selecionar outra loja ou criar uma loja local separada. |
| **Buscar lojas da minha conta** | Dentro de Minhas lojas, consulta as lojas compartilhadas vinculadas à conta conectada. |
| **Criar loja** | Cria uma loja local com seus próprios registros. |
| **Convites recebidos** | Permite acompanhar as solicitações de participação em lojas. |
| **Sair da conta GiroStock** | Encerra a sessão; não exclui o projeto Firebase nem equivale a excluir a conta. |
| **Acessibilidade** | Reúne ajustes para facilitar a leitura e a interação. |

Cada loja possui seus próprios produtos, clientes, histórico e permissões. Confira o nome no cabeçalho antes de fazer um lançamento. Alterar a loja selecionada não mistura seus registros com os de outra loja.

A conta GiroStock serve para identificar a pessoa no aplicativo. A conta Google serve para administrar o projeto Firebase. Elas podem utilizar endereços de e-mail diferentes.

## 5. Compartilhamento e Firebase

<img src="imagens/firebase.png" alt="Ilustração da segunda etapa do assistente de conexão com Firebase" width="340">

Na tela **Loja → Compartilhamento**, use **Configurar compartilhamento** para abrir o assistente.

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Seta para a esquerda** | Retorna à tela anterior. |
| **2** | **Etapa e progresso** | Mostram qual parte da configuração precisa ser concluída. Não são botões. |
| **3** | **Escolher meu projeto Firebase** | Abre a autorização Google e a escolha do projeto da loja. |
| **4** | **Abrir console para criar um projeto** | Abre o console oficial do Firebase para preparar um projeto, se você ainda não possui um. |
| **5** | **Ver detalhes técnicos** | Mostra informações de configuração e diagnóstico, quando necessárias. |

### As seis etapas

1. **Sua conta GiroStock:** entrar e confirmar o e-mail.
2. **Seu projeto Firebase:** escolher um projeto exclusivo da loja, com Authentication por e-mail/senha iniciado e plano Blaze habilitado pelo proprietário.
3. **Preparar sua loja:** confirmar a preparação do projeto escolhido.
4. **Servidor e proteção:** preparar os serviços e conferir a proteção do aplicativo.
5. **Enviar os dados:** transferir os registros locais da loja.
6. **Ativar compartilhamento:** conferir as condições necessárias e ativar a sincronização.

Siga a ação exibida na etapa atual. O progresso é conservado no aparelho para permitir a retomada. Uma etapa não concluída não significa que já exista uma cópia de todos os seus registros no Firebase.

Depois da ativação, **Sincronizar agora** solicita a sincronização da loja. Para atualizar somente a lista que você está consultando, puxe para baixo em Estoque, Clientes ou histórico de Vendas.

Se aparecer **Pendente de sincronização**, aquela alteração ainda precisa ser confirmada. Use a tela de compartilhamento para acompanhar o estado e, quando solicitado, revisar uma pendência ou conferir uma venda cuja resposta não foi recebida.

### Nuvem e custos

O app é gratuito, mas a preparação e o funcionamento do projeto Firebase podem gerar cobrança. O proprietário contrata os serviços e paga diretamente ao Google. O plano Blaze tem cobrança conforme o uso e franquias para determinados serviços; não há garantia de custo zero. Veja a [tabela oficial de preços](https://firebase.google.com/pricing) e a [explicação dos planos](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans).

## 6. Equipe da loja

<img src="imagens/equipe.png" alt="Ilustração da equipe com convites por perfil de acesso" width="340">

Configure e ative o compartilhamento da loja antes de convidar sua equipe.

| Número | Controle | O que faz |
| --- | --- | --- |
| **1** | **Seta para a esquerda** | Retorna à área da loja. |
| **2** | **Convidar Administrador** | Cria um convite de administração. Disponível ao proprietário. |
| **3** | **Convidar Colaborador** | Cria um convite para participar das operações da loja. |
| **4** | **Convidar Consulta** | Cria um convite de acesso somente para leitura. |
| **5** | **Atualizar** | Consulta novamente a equipe e suas solicitações. |

Os convites são individuais e têm validade de 48 horas. Depois de criar um convite, use **Compartilhar convite** ou **Copiar link** para enviá-lo à pessoa desejada.

A pessoa entra com sua conta GiroStock, solicita participação e aguarda a aprovação. O responsável analisa a solicitação e pode **aprovar**, **recusar** ou **cancelar** um convite ainda disponível. Depois da aprovação, o membro acessa a loja e baixa seus dados pelo aplicativo; **não precisa criar outro projeto Firebase**.

| Perfil | Acesso esperado |
| --- | --- |
| **Proprietário** | Administração principal da loja e de seus administradores. |
| **Administrador** | Gerencia a rotina e pode administrar colaboradores e usuários de consulta. Não remove nem substitui o proprietário. |
| **Colaborador** | Faz cadastros e operações permitidos na loja, como entradas e vendas. |
| **Consulta** | Consulta os registros, sem editar produtos, clientes ou vendas. |

Quando disponíveis, **Alterar para…** muda a função de um membro e **Remover membro da loja** encerra a participação daquela conta. A mudança de acesso depende de comunicação com o servidor; uma cópia que já foi obtida em outro aparelho não pode ser apagada remotamente pelo proprietário.

## 7. Guardar e recuperar seus registros

- **Loja local:** seus dados ficam no aparelho. Desinstalar ou apagar os dados do app pode eliminar registros que não foram sincronizados. O backup automático do aparelho não inclui os bancos da loja.
- **Loja compartilhada:** os registros confirmados pelo servidor permanecem no Firebase da loja. Para acessar após reinstalar, entre na mesma conta GiroStock, abra **Conta → Minhas lojas → Buscar lojas da minha conta**, selecione a loja e siga o download dos dados. Isso depende de a participação continuar válida.
- **Alterações pendentes:** uma cópia no aparelho não garante que aquela alteração já esteja na nuvem. Confira a sincronização antes de trocar ou apagar o aparelho.
- **Projeto Firebase:** continua sob a administração do proprietário. Sair da conta ou desinstalar o GiroStock não cancela o plano ou as cobranças do Google.

Para conhecer o tratamento de dados e solicitar exclusão de conta, consulte a [Política de Privacidade](../POLITICA_DE_PRIVACIDADE.md).

---

**Contato do GiroStock:** [lpuzer@yahoo.com.br](mailto:lpuzer@yahoo.com.br).  
**Última revisão deste guia:** 2 de dezembro de 2026.
