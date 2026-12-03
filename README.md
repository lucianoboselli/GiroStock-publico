<p align="center">
  <img src="docs/imagens/icone-girostock.png" alt="Ícone do GiroStock" width="96">
</p>

# GiroStock

**Estoque, clientes e vendas com seu próprio Firebase.**

O GiroStock ajuda a acompanhar o fluxo de produtos de uma loja: cadastrar mercadorias, registrar entradas, organizar clientes e registrar vendas com atualização das quantidades em estoque.

Você pode começar usando o aplicativo **somente no aparelho**. Mas ele foi pensado especialmente para quem quer gerenciar seu negócio com dados na nuvem, acesso em mais de um dispositivo e participação da equipe, usando **um projeto Firebase administrado pelo próprio dono da loja**.

> **O aplicativo é gratuito.** O uso dos serviços Firebase/Google Cloud pode gerar custos, pagos **diretamente ao Google**, pela conta de faturamento do proprietário do projeto. Esses custos não são uma assinatura do GiroStock.

[Baixei o app. E agora?](docs/GUIA_RAPIDO.md) · [Guia dos botões e das telas](docs/GUIA_DE_USO.md) · [Como conectar ao Firebase](#como-conectar-a-loja-ao-firebase) · [Custos da nuvem](#quanto-custa) · [Excluir minha conta](EXCLUSAO_DE_CONTA.md) · [Política de Privacidade](POLITICA_DE_PRIVACIDADE.md)

## Excluir sua conta GiroStock

Você pode excluir a conta em **Conta → Excluir conta** ou solicitar a exclusão por e-mail para **[lpuzer@yahoo.com.br](mailto:lpuzer@yahoo.com.br?subject=Excluir%20conta%20GiroStock)**, com o assunto **Excluir conta GiroStock** e o e-mail cadastrado. Não é necessário reinstalar o app para enviar a solicitação por e-mail. Nunca envie sua senha.

**A exclusão é definitiva.** Se a conta for proprietária de lojas, o compartilhamento delas será encerrado para toda a equipe. Projetos Firebase, registros comerciais e cobranças do Google não são excluídos ou cancelados por essa ação.

[Veja o passo a passo e quais dados são excluídos ou mantidos →](EXCLUSAO_DE_CONTA.md)

## Acabei de instalar. Preciso criar uma conta?

**Não para usar localmente.** Ao abrir o GiroStock pela primeira vez, uma loja local chamada **Minha loja** já fica disponível no aparelho.

1. Em **Estoque**, use **+ Produto** para cadastrar um produto.
2. Deslize o produto, escolha **Entrada** e registre quantas unidades você possui.
3. Em **Clientes**, cadastre um cliente.
4. No Estoque, toque em **Nova venda**, selecione o cliente, adicione os produtos e confirme.

Você já pode gerenciar seus registros locais, inclusive sem internet. A conta GiroStock será necessária para usar as funções de compartilhamento. **Criar uma conta não envia seus dados automaticamente para o Firebase.**

[Abra o guia rápido, do primeiro cadastro à conexão com a nuvem →](docs/GUIA_RAPIDO.md)

## O que você pode fazer

| Área | Para que serve |
| --- | --- |
| **Estoque** | Cadastrar e editar produtos, registrar entradas e consultar quantidades e movimentações. |
| **Vendas** | Registrar os produtos e as quantidades vendidos a um cliente; consultar o histórico e corrigir registros com justificativa. |
| **Clientes** | Organizar o cadastro de clientes e consultar seu histórico de compras. |
| **Loja e equipe** | Configurar a loja, conectar ao Firebase e administrar o acesso das pessoas convidadas. |

O foco é o **controle de produtos, quantidades e histórico**. As permissões da equipe determinam quais ações cada pessoa pode executar.

## Comece localmente. Compartilhe quando precisar.

| | Uso local | Uso com Firebase |
| --- | --- | --- |
| **Onde ficam os registros** | No aparelho em que a loja foi criada. | No projeto Firebase da loja e nos aparelhos autorizados. |
| **Preciso criar um projeto Firebase?** | Não. | O proprietário configura um projeto para sua loja. |
| **Preciso de uma conta GiroStock?** | Não para começar a usar as funções locais. | Sim, para identificar o usuário e suas participações nas lojas. |
| **Mais de um aparelho ou equipe** | Os dados ficam restritos ao aparelho. | Pessoas autorizadas acessam a mesma loja, inclusive entre Android e iPhone. |
| **Internet** | As funções locais podem ser utilizadas sem conexão. | Necessária para configurar, sincronizar e confirmar vendas compartilhadas. |
| **Custo do aplicativo** | Gratuito. | Gratuito; os serviços de nuvem podem ser cobrados pelo Google. |

**No modo local, os dados não são enviados automaticamente para a nuvem.** Desinstalar o aplicativo, apagar seus dados ou perder o aparelho pode eliminar registros que não foram sincronizados.

## Conheça as telas

As imagens abaixo são **ilustrações baseadas na interface, com dados fictícios**, e não capturas de uma loja real. A aparência e os botões disponíveis podem variar conforme a versão e a permissão do usuário. Os números são explicados no guia.

<table>
  <tr>
    <td align="center"><strong>Estoque</strong><br><a href="docs/GUIA_DE_USO.md#1-estoque"><img src="docs/imagens/estoque.png" width="260" alt="Ilustração da tela Estoque: Conta, Produto, busca, lista, Nova venda e navegação numerados"></a></td>
    <td align="center"><strong>Nova venda</strong><br><a href="docs/GUIA_DE_USO.md#2-nova-venda"><img src="docs/imagens/venda.png" width="260" alt="Ilustração de uma venda: seleção de cliente, quantidade, remoção, produtos, confirmação e cancelamento"></a></td>
    <td align="center"><strong>Loja</strong><br><a href="docs/GUIA_DE_USO.md#4-loja-e-conta"><img src="docs/imagens/loja.png" width="260" alt="Ilustração da tela Loja com acesso à equipe, compartilhamento e configurações"></a></td>
  </tr>
</table>

### Como navegar

- **Estoque:** mostra seus produtos e quantidades. Deslize um produto para acessar **Editar**, **Entrada** e **Histórico**.
- **Vendas:** abre o histórico. Use **Ver venda** para consultar os itens e, com permissão, **Corrigir venda**.
- **Clientes:** abre a lista e o cadastro de clientes.
- **Loja:** reúne equipe, compartilhamento e configurações.
- **Conta**, no cabeçalho: reúne o acesso à conta GiroStock, **Minhas lojas**, convites e acessibilidade.
- A **seta para a esquerda** retorna de uma tela interna. Nas páginas principais, use a barra de navegação inferior.

Em Estoque, Clientes e histórico de Vendas, você pode puxar a lista para baixo para atualizar a tela. Com o Firebase ativo, o aplicativo consulta os dados correspondentes àquela página.

[Veja o guia ilustrado completo, com a função de cada botão →](docs/GUIA_DE_USO.md)

## Como conectar a loja ao Firebase

O proprietário precisa de uma **conta Google**, de um **projeto Firebase para a loja** e de uma **conta GiroStock com e-mail confirmado**. A conta Google e o e-mail da conta GiroStock podem ser diferentes.

1. Acesse o [console oficial do Firebase](https://console.firebase.google.com/), crie o projeto da loja, inicie o **Authentication** com e-mail/senha e habilite o plano **Blaze** na sua conta de faturamento.
2. No GiroStock, abra **Loja → Compartilhamento → Configurar compartilhamento**.
3. Siga o assistente: **Sua conta GiroStock → Seu projeto Firebase → Preparar sua loja → Servidor e proteção → Enviar os dados → Ativar compartilhamento**.
4. Autorize a conta Google que pode administrar o projeto escolhido e aguarde a confirmação das etapas.
5. Após a ativação, confira o estado da sincronização. Só então convide pessoas em **Loja → Equipe da loja**.

O assistente prepara os recursos necessários no projeto escolhido. **Seus dados continuam locais até a transferência e a ativação do compartilhamento.** Se uma etapa for interrompida, retome pelo próprio aplicativo.

**Quem recebe um convite não precisa criar outro projeto Firebase.** O membro entra com sua conta GiroStock, solicita participação e aguarda a aprovação para acessar a loja compartilhada. Cada loja mantém seus próprios dados e permissões.

## Quanto custa?

**O GiroStock é gratuito. O Firebase é um serviço contratado pelo proprietário diretamente com o Google.**

O compartilhamento usa serviços que exigem o plano **Blaze**, com cobrança conforme o uso. Há franquias sem custo para determinados serviços, mas isso **não garante uma conta de nuvem zerada**. Banco de dados, execução de funções, armazenamento, tráfego e recursos usados na preparação do projeto podem gerar cobranças, conforme o consumo e a região. Consulte os [planos oficiais do Firebase](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans) e a [tabela de preços do Google](https://firebase.google.com/pricing).

O GiroStock não recebe o pagamento desses serviços nem administra os dados do cartão do proprietário. Acompanhe o faturamento no Google Cloud e configure avisos de orçamento. **Alertas de orçamento, por si só, não são um bloqueio de gastos.** [Saiba como funcionam os alertas do Google Cloud](https://docs.cloud.google.com/billing/docs/how-to/budgets).

## Privacidade e contato

Os registros comerciais da loja ficam no aparelho e, quando compartilhados, no projeto Firebase do proprietário. A conta GiroStock identifica o usuário e seus acessos; ela não substitui a conta Google nem transfere a propriedade do projeto para o aplicativo.

Leia a [Política de Privacidade](POLITICA_DE_PRIVACIDADE.md) para conhecer o tratamento de dados e as formas de solicitar a exclusão da conta.

**Responsável pelo GiroStock:** Luciano Puzer.  
**Contato:** [lpuzer@yahoo.com.br](mailto:lpuzer@yahoo.com.br).

---

Este é o repositório de documentação pública do GiroStock. O código do aplicativo é mantido em repositório privado separado.
