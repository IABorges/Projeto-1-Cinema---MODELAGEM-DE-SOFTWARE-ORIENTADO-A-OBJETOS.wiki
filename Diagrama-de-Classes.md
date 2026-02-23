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
        <li>Sistema calcula valor total</li>
        <li>Cliente confirma compra</li>
        <li>Sistema solicita dados de pagamento</li>
        <li>Sistema envia dados para ator Pagamento</li>
        <li>Pagamento processa transação</li>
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