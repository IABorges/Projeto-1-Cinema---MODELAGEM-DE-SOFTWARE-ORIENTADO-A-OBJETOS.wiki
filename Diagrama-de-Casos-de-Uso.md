Welcome to the Projeto-1-Cinema---MODELAGEM-DE-SOFTWARE-ORIENTADO-A-OBJETOS wiki!

# Diagrama de Casos de Uso
<img width="956" height="661" alt="Cópia do FEI - MODEL  SOFT  ORI  A OBJ drawio" src="https://github.com/user-attachments/assets/d4473ebd-abbc-4218-8290-86ddb33670e3" />

---

# Casos de Uso — Sistema de Cinema

---

## UC_01 - Comprar Ingresso

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_01</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Comprar Ingresso</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Cliente (Cliente Não Fidelidade ou Cliente Fidelidade)</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Cliente seleciona filme, data, horário e sala</li>
        <li>Sistema exibe mapa de assentos disponíveis</li>
        <li>Cliente seleciona assento(s) desejado(s) [FS001] [FS002]</li>
        <li>Sistema reserva temporariamente o(s) assento(s) (timer de 5 minutos inicia)</li>
        <li>Cliente informa tipo de ingresso (Inteira ou Meia-entrada) [FS003]</li>
        <li>Sistema calcula valor total [FS004]</li>
        <li>Cliente confirma compra</li>
        <li>Sistema solicita dados de pagamento</li>
        <li>Sistema envia dados para ator Pagamento</li>
        <li>Pagamento processa transação [FS005]</li>
        <li>Sistema confirma pagamento</li>
        <li>Sistema finaliza reserva do(s) assento(s)</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Cliente Fidelidade seleciona assento privilegiado

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Cliente Fidelidade seleciona assento privilegiado com antecedência</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema verifica se cliente possui fidelidade</li>
        <li>Sistema verifica se compra está sendo feita com 2 dias de antecedência</li>
        <li>Sistema libera assentos privilegiados para seleção, se disponíveis</li>
      </ul>
    </td>
  </tr>
</table>

### FS002 — Timer de 5 minutos expira

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS002</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Timer de 5 minutos expira</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema aguarda 5 minutos</li>
        <li>Sistema verifica se compra foi feita; caso não tenha sido feita, ele segue</li>
        <li>Sistema cancela reserva temporária</li>
        <li>Sistema libera assento(s) para outros clientes</li>
        <li>Sistema notifica cliente sobre expiração</li>
      </ul>
    </td>
  </tr>
</table>

### FS003 — Cliente solicita meia-entrada

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS003</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Cliente solicita meia-entrada</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema solicita CPF do cliente</li>
        <li>Se validado com sucesso, sistema aplica desconto de 50%</li>
        <li>Se não validado, sistema mantém valor de inteira</li>
      </ul>
    </td>
  </tr>
</table>

### FS004 — Sistema calcula valor total

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS004</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Sistema calcula valor total dos ingressos, aplicando descontos e benefício de ingresso gratuito do programa de fidelidade</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema recupera o valor base dos ingressos conforme a sessão selecionada</li>
        <li>Sistema aplica desconto de meia-entrada nos ingressos validados em [FS003]</li>
        <li>Sistema verifica se cliente possui fidelidade ativa com benefício de ingresso gratuito disponível no mês de aniversário [UC_02 FS001]</li>
        <li>Caso possua o benefício, sistema subtrai o valor de 1 ingresso do total</li>
        <li>Sistema soma os valores de todos os ingressos após aplicação dos descontos</li>
        <li>Sistema exibe o valor total ao cliente</li>
      </ul>
    </td>
  </tr>
</table>

### FS005 — Pagamento processa transação

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS005</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Ator Pagamento processa a transação financeira do pedido, com tratamento de recusa e nova tentativa</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema envia dados do pedido e valor total ao ator Pagamento</li>
        <li>Pagamento valida os dados do meio de pagamento informado pelo cliente</li>
        <li>Se pagamento aprovado, Pagamento retorna confirmação ao sistema</li>
        <li>Se pagamento recusado, Pagamento retorna motivo da recusa ao sistema</li>
        <li>Sistema notifica o cliente sobre a recusa e oferece as opções: tentar novamente ou escolher outro meio de pagamento</li>
        <li>Caso o cliente tente novamente, sistema reapresenta o formulário de pagamento mantendo a reserva ativa, desde que o timer de [FS002] não tenha expirado</li>
        <li>Caso o timer expire durante as tentativas, a reserva é cancelada conforme [FS002] e o fluxo de compra é encerrado</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_02 - Receber Ingresso

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_02</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Cliente recebe ingresso após conclusão da compra ou através do benefício de aniversário do programa de fidelidade.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Cliente (Cliente Não Fidelidade ou Cliente Fidelidade)</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Cliente logado [FS001]</li>
        <li>Sistema confirma pagamento aprovado (vindo de Comprar Ingresso)</li>
        <li>Sistema gera código único do ingresso</li>
        <li>Sistema registra dados da compra (sessão, assento, cliente, valor)</li>
        <li>Sistema solicita formato de recebimento</li>
        <li>Cliente escolhe formato (digital ou físico) [FS002] [FS003]</li>
        <li>Sistema disponibiliza ingresso no formato escolhido</li>
        <li>Cliente recebe ingresso</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Cliente Fidelidade no mês de aniversário

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Sistema verifica elegibilidade e concede ingresso gratuito de aniversário para cliente fidelidade.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema verifica que cliente possui fidelidade ativa</li>
        <li>Sistema verifica que está no mês de aniversário do cliente</li>
        <li>Sistema verifica que cliente ainda não utilizou benefício do mês</li>
        <li>Sistema gera ingresso gratuito</li>
        <li>Sistema registra utilização do benefício mensal</li>
      </ul>
    </td>
  </tr>
</table>

### FS002 — Cliente escolhe ingresso digital

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS002</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Sistema disponibiliza ingresso em formato digital com QR Code.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema gera QR Code do ingresso</li>
        <li>Sistema envia ingresso por email do cliente</li>
        <li>Sistema disponibiliza ingresso no aplicativo/site</li>
      </ul>
    </td>
  </tr>
</table>

### FS003 — Cliente escolhe ingresso físico

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS003</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Sistema disponibiliza ingresso para impressão e retirada física no cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema registra necessidade de impressão</li>
        <li>Sistema disponibiliza ingresso para retirada no cinema</li>
        <li>Cliente retira ingresso físico no balcão</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_03 - Consultar Sessão

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_03</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Cliente consulta filmes em cartaz e sessões disponíveis em diferentes salas e locais (cinemas) da rede.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Cliente (Cliente Não Fidelidade ou Cliente Fidelidade)</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Cliente seleciona estado (região)</li>
        <li>Cliente seleciona cidade</li>
        <li>Cliente seleciona cinema</li>
        <li>Sistema exibe lista de filmes em cartaz</li>
        <li>Cliente seleciona filme desejado</li>
        <li>Sistema exibe sessões disponíveis para o filme no local selecionado</li>
        <li>Sistema exibe informações da sessão (horário, sala, tipo de áudio, legendas)</li>
        <li>Sistema redireciona para caso de uso "Comprar Ingresso"</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_04 - Comprar Fidelidade

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_04</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Cliente recebe ingresso após conclusão da compra ou através do benefício de aniversário do programa de fidelidade.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Cliente (Cliente Não Fidelidade ou Cliente Fidelidade)</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Cliente logado [FS001]</li>
        <li>Sistema confirma pagamento aprovado (vindo de Comprar Ingresso)</li>
        <li>Sistema gera código único do ingresso</li>
        <li>Sistema registra dados da compra (sessão, assento, cliente, valor)</li>
        <li>Sistema solicita formato de recebimento</li>
        <li>Cliente escolhe formato (digital ou físico) [FS002] [FS003]</li>
        <li>Sistema disponibiliza ingresso no formato escolhido</li>
        <li>Cliente recebe ingresso</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Cliente Fidelidade no mês de aniversário

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Sistema verifica elegibilidade e concede ingresso gratuito de aniversário para cliente fidelidade.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema verifica que cliente possui fidelidade ativa</li>
        <li>Sistema verifica que está no mês de aniversário do cliente</li>
        <li>Sistema verifica que cliente ainda não utilizou benefício do mês</li>
        <li>Sistema gera ingresso gratuito</li>
        <li>Sistema registra utilização do benefício mensal</li>
      </ul>
    </td>
  </tr>
</table>

# Casos de Uso — Administrador

---

## UC_05 - Gerenciar Salas

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_05</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Permite ao administrador visualizar, adicionar, editar e remover salas de um cinema da rede.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Administrador</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona a opção "Gerenciar Salas"</li>
        <li>Sistema exibe lista de cinemas disponíveis</li>
        <li>Administrador seleciona um cinema</li>
        <li>Sistema exibe lista de salas do cinema selecionado</li>
        <li>Administrador escolhe uma ação:
          <ul>
            <li>Adicionar sala [FS004]</li>
            <li>Remover sala [FS005]</li>
            <li>Editar sala [FS006]</li>
          </ul>
        </li>
      </ul>
    </td>
  </tr>
</table>

### FS004 — Adicionar Sala

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS004</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador cadastra uma nova sala em um cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema verifica se é possível cadastrar novas salas no cinema selecionado</li>
        <li>Caso seja possível, administrador preenche o nome da sala e uma breve descrição para identificação</li>
        <li>Sistema salva os dados da nova sala</li>
        <li>Sistema inicia o gerenciamento de assentos [FS007]</li>
        <li>Caso não seja possível, sistema exibe mensagem de erro e retorna para o gerenciamento de salas [UC_05]</li>
      </ul>
    </td>
  </tr>
</table>

### FS005 — Remover Sala

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS005</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador remove uma sala e todos os seus registros do sistema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema exibe a mensagem: "Remover a sala fará com que todas as informações existentes sejam apagadas. Tem certeza?" com as opções "Continuar" e "Cancelar"</li>
        <li>Caso o administrador clique em "Continuar", o sistema remove todos os registros daquela sala (assentos, sessões e histórico) e apaga a sala do banco de dados</li>
        <li>Caso o administrador clique em "Cancelar", a remoção não é iniciada</li>
        <li>Sistema retorna para o gerenciamento de salas [UC_05]</li>
      </ul>
    </td>
  </tr>
</table>

### FS006 — Editar Sala

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS006</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador edita as informações de uma sala existente.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema exibe os dados atuais da sala (nome e descrição)</li>
        <li>Administrador altera o nome da sala e/ou a descrição</li>
        <li>Sistema salva as alterações</li>
        <li>Sistema inicia o gerenciamento de assentos [FS007]</li>
      </ul>
    </td>
  </tr>
</table>

### FS007 — Gerenciar Assentos

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS007</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador gerencia os assentos de uma sala específica.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema exibe o mapa de assentos da sala</li>
        <li>Administrador escolhe uma ação:
          <ul>
            <li>Adicionar assentos [FS008]</li>
            <li>Editar assentos [FS009]</li>
            <li>Remover assentos [FS010]</li>
          </ul>
        </li>
        <li>Administrador pode retornar para o gerenciamento de salas [UC_05]</li>
      </ul>
    </td>
  </tr>
</table>

### FS008 — Adicionar Assento

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS008</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador adiciona um ou mais assentos em uma sala de cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador define a quantidade de assentos a serem adicionados, respeitando a capacidade máxima da sala</li>
        <li>Administrador marca quais assentos serão considerados assentos privilegiados</li>
        <li>Sistema adiciona os assentos ao mapa da sala, notifica o cinema e atualiza o banco de dados</li>
        <li>Sistema retorna para o gerenciamento de assentos [FS007]</li>
      </ul>
    </td>
  </tr>
</table>

### FS009 — Editar Assento

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS009</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador edita um ou mais assentos em uma sala de cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona um ou mais assentos no mapa da sala</li>
        <li>Administrador marca ou desmarca os assentos selecionados como privilegiados</li>
        <li>Administrador altera a numeração/identificação dos assentos, se necessário</li>
        <li>Sistema notifica o cinema e atualiza o mapa de assentos no banco de dados</li>
        <li>Sistema retorna para o gerenciamento de assentos [FS007]</li>
      </ul>
    </td>
  </tr>
</table>

### FS010 — Remover Assento

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS010</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador remove um ou mais assentos de uma sala de cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona um ou mais assentos no mapa da sala</li>
        <li>Sistema exibe a mensagem: "Tem certeza que deseja remover os seguintes assentos?" com as opções "Continuar" e "Cancelar"</li>
        <li>Caso o administrador clique em "Continuar", o sistema remove os assentos selecionados do mapa da sala, notifica o cinema e atualiza o banco de dados</li>
        <li>Caso o administrador clique em "Cancelar", a remoção não é iniciada</li>
        <li>Sistema retorna para o gerenciamento de assentos [FS007]</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_06 - Gerenciar Sessão

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_06</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Permite ao administrador cadastrar, visualizar, editar e remover sessões de filmes nas salas de cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Administrador</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona a opção "Gerenciar Sessões"</li>
        <li>Sistema exibe lista de cinemas disponíveis</li>
        <li>Administrador seleciona um cinema</li>
        <li>Sistema exibe lista de salas do cinema selecionado</li>
        <li>Administrador seleciona uma sala</li>
        <li>Sistema exibe as sessões cadastradas para a sala</li>
        <li>Administrador escolhe uma ação:
          <ul>
            <li>Adicionar sessão [FS011]</li>
            <li>Editar sessão [FS012]</li>
            <li>Remover sessão [FS013]</li>
          </ul>
        </li>
        <li>Sistema confirma a operação realizada e atualiza a lista de sessões</li>
      </ul>
    </td>
  </tr>
</table>

### FS011 — Adicionar Sessão

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS011</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Permite ao administrador criar uma nova sessão para uma sala.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Sistema exibe lista de filmes disponíveis no acervo</li>
        <li>Administrador seleciona um filme</li>
        <li>Sistema solicita informações da sessão (data, horário, tipo de áudio e legendas)</li>
        <li>Administrador insere os dados</li>
        <li>Sistema valida se não há conflito de horário na sala</li>
        <li>Sistema valida se o horário está dentro do funcionamento do cinema</li>
        <li>Caso haja conflito, sistema exibe mensagem de erro e solicita nova data/horário</li>
        <li>Sistema salva a nova sessão</li>
        <li>Sistema retorna ao gerenciamento de sessões [UC_06]</li>
      </ul>
    </td>
  </tr>
</table>

### FS012 — Editar Sessão

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS012</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador edita as informações de uma sessão existente.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona uma sessão existente</li>
        <li>Administrador seleciona "Editar Sessão"</li>
        <li>Sistema exibe os dados atuais da sessão (filme, data, horário, sala, tipo de áudio e legendas)</li>
        <li>Administrador modifica as informações desejadas</li>
        <li>Sistema valida se as alterações não geram conflito de horário na sala</li>
        <li>Caso haja conflito, sistema exibe mensagem de erro e solicita nova data/horário</li>
        <li>Sistema atualiza os dados da sessão</li>
        <li>Sistema retorna ao gerenciamento de sessões [UC_06]</li>
      </ul>
    </td>
  </tr>
</table>

### FS013 — Remover Sessão

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS013</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Administrador remove uma sessão do sistema.</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona uma sessão existente</li>
        <li>Administrador seleciona "Remover Sessão"</li>
        <li>Sistema verifica se a sessão possui ingressos vendidos</li>
        <li>Caso existam ingressos vendidos, sistema exibe aviso informando que os clientes afetados serão notificados</li>
        <li>Sistema solicita confirmação da exclusão com as opções "Confirmar" e "Cancelar"</li>
        <li>Caso o administrador confirme, sistema remove a sessão, notifica os clientes com ingressos adquiridos e realiza o estorno dos pagamentos, se aplicável</li>
        <li>Caso o administrador cancele, a remoção não é iniciada</li>
        <li>Sistema retorna ao gerenciamento de sessões [UC_06]</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_07 - Cadastrar Filmes

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_07</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Permite ao administrador importar filmes homologados pela ANCINE e adicioná-los ao acervo do cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Administrador</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona a opção "Cadastrar Filmes"</li>
        <li>Sistema se conecta com a ANCINE</li>
        <li>Sistema obtém a lista homologada de filmes disponíveis</li>
        <li>Caso a conexão falhe, sistema exibe mensagem de erro e encerra o fluxo</li>
        <li>Administrador seleciona um ou mais filmes para cadastro no cinema</li>
        <li>Sistema valida se os filmes selecionados já estão cadastrados no acervo</li>
        <li>Sistema cadastra os filmes novos e os adiciona ao acervo do cinema</li>
        <li>Sistema exibe confirmação dos filmes cadastrados com sucesso</li>
      </ul>
    </td>
  </tr>
</table>
<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_08</td>
  </tr>
  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Permite ao administrador importar filmes homologados pela ANCINE e adicioná-los ao acervo do cinema.</td>
  </tr>
  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Administrador</td>
  </tr>
  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Administrador seleciona a opção "Cadastrar Filmes"</li>
        <li>Sistema se conecta com a ANCINE</li>
        <li>Sistema obtém a lista homologada de filmes disponíveis</li>
        <li>Administrador seleciona um ou mais filmes para cadastro no cinema</li>
        <li>Sistema cadastra os filmes selecionados e os adiciona ao acervo do cinema</li>
      </ul>
    </td>
  </tr>
</table>
---

# Casos de Uso — ANCINE

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;"> <tr> <th style="width: 200px; text-align: left;">Identificação</th> <td>UC_09</td> </tr> <tr> <th style="text-align: left;">Descrição Breve</th> <td>Permite que o sistema gere relatórios de vendas, renda e ingressos de meia-entrada, consolidados por diferentes critérios, e os envie automaticamente para a ANCINE.</td> </tr> <tr> <th style="text-align: left;">Ator</th> <td>ANCINE</td> </tr> <tr> <th style="text-align: left; vertical-align: top;">Fluxo Principal</th> <td> <ul> <li>Sistema aguarda finalizar sessão</li> <li>Sistema busca os dados de vendas e reservas</li> <li>Sistema calcula a quantidade de ingressos vendidos por sessão</li> <li>Sistema calcula a renda obtida por sessão</li> <li>Sistema calcula a quantidade de ingressos de meia-entrada por categoria (estudantes, maiores de 65 anos, professores)</li> <li>Sistema gera o relatório consolidado</li> <li>Sistema envia automaticamente o relatório para a ANCINE</li> </ul> </td> </tr> </table>