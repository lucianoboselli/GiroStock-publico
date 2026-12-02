# GiroStock — baixei o app. E agora?

[← Voltar à apresentação](../README.md) · [Guia ilustrado dos botões](GUIA_DE_USO.md)

**Você não precisa criar uma conta GiroStock nem configurar o Firebase para começar a usar o app localmente.** Na primeira abertura, o GiroStock já prepara uma loja no próprio aparelho, inicialmente exibida como **Minha loja**.

## 1. Comece pela sua loja local

Abra o aplicativo. Você já pode usar as áreas **Estoque**, **Vendas**, **Clientes** e **Loja**, pela barra inferior.

Se quiser personalizar o nome, abra **Loja → Configurações da loja → Alterar nome da loja**, digite o nome do seu negócio e toque em **Salvar nome da loja**. Essa personalização é opcional.

## 2. Cadastre seu primeiro produto

1. Na aba **Estoque**, toque em **+ Produto**.
2. Informe uma descrição, por exemplo, **Café moído 250 g**.
3. Toque em **Salvar produto**.

O cadastro identifica o produto. Para informar quantas unidades você possui, registre uma entrada no próximo passo.

## 3. Informe a quantidade disponível

1. Deslize a linha do produto para revelar as ações.
2. Toque em **Entrada**.
3. Informe uma quantidade inteira positiva, por exemplo, **10** unidades.
4. Toque em **Registrar entrada**.

Pronto: o produto já tem unidades em estoque. Se preferir usar botões visíveis em vez de deslizar, consulte **Conta → Acessibilidade**.

## 4. Cadastre um cliente

1. Abra **Clientes → Cadastrar cliente**.
2. Informe o nome e os demais dados necessários ao atendimento da sua loja.
3. Toque em **Salvar cliente**.

## 5. Registre sua primeira venda

1. Volte ao **Estoque** e toque em **Nova venda**.
2. Toque em **Selecionar cliente** e escolha o cliente cadastrado.
3. Use **Adicionar à venda** no produto desejado e ajuste a quantidade.
4. Revise os itens e toque em **Confirmar venda**.

As unidades vendidas são descontadas do estoque. Abra **Vendas → Ver venda** para consultar o registro.

**Você já está usando o GiroStock localmente.** Não foi necessário criar conta GiroStock, conta Google ou projeto Firebase para esses passos. As funções locais podem ser usadas sem conexão com a internet.

## Quando preciso criar uma conta GiroStock?

Quando quiser conectar sua loja à nuvem, acessar uma loja compartilhada ou participar de uma equipe.

Abra **Conta → Entrar ou criar conta**. Informe seu e-mail e uma senha e toque em **Criar conta GiroStock**. Depois abra o e-mail recebido e conclua a verificação para acessar as funções de compartilhamento.

**Criar a conta não envia automaticamente os registros da loja para a nuvem.** Entrar na conta, conectar o projeto Firebase e ativar o compartilhamento são etapas diferentes.

| Seu objetivo | O que precisa fazer |
| --- | --- |
| **Usar apenas neste aparelho** | Começar os cadastros na loja local. A conta GiroStock é opcional. |
| **Guardar e compartilhar sua loja no seu Firebase** | Criar e confirmar a conta GiroStock; preparar seu projeto Firebase e concluir o assistente de compartilhamento. |
| **Entrar na loja de outra pessoa** | Criar e confirmar a conta GiroStock; abrir o convite, solicitar participação e aguardar aprovação. Não precisa criar um projeto Firebase próprio. |

## Quero conectar minha loja ao Firebase

1. Crie e confirme sua **conta GiroStock**.
2. No [console oficial do Firebase](https://console.firebase.google.com/), prepare um projeto para sua loja, inicie o Authentication com e-mail/senha e habilite o plano Blaze pela sua conta de faturamento.
3. No app, abra **Loja → Compartilhamento → Configurar compartilhamento**.
4. Siga as seis etapas até **Enviar os dados** e **Ativar compartilhamento**. Confira a confirmação no aplicativo antes de considerar seus registros sincronizados.

O aplicativo é gratuito. O uso do Firebase/Google Cloud pode gerar custos, **pagos diretamente ao Google pelo proprietário do projeto**. Veja os [custos da nuvem e as fontes oficiais](../README.md#quanto-custa).

Se você recebeu um convite para uma loja já compartilhada, não configure outro projeto: use a conta GiroStock para solicitar o acesso e, após a aprovação, siga o download dos dados daquela loja.

## Antes de trocar ou apagar o aparelho

No modo local, seus registros ficam naquele aparelho. Criar uma conta GiroStock, por si só, **não cria uma cópia na nuvem**. Desinstalar o app, apagar seus dados ou perder o aparelho pode eliminar informações que não tenham sido sincronizadas.

Se usar Firebase, confira a conclusão da sincronização antes de apagar o app ou mudar de aparelho. Em lojas compartilhadas, confirmar uma venda exige conexão com o servidor.

---

Dúvidas sobre os controles? Consulte o [guia ilustrado das telas e dos botões](GUIA_DE_USO.md).  
Privacidade e exclusão de conta: [Política de Privacidade](../POLITICA_DE_PRIVACIDADE.md).  
Contato: [lpuzer@yahoo.com.br](mailto:lpuzer@yahoo.com.br).
