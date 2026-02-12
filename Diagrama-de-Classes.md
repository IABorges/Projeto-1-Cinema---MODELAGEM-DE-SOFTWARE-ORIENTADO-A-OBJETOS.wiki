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
        <li>Cliente consulta sessões disponíveis</li>
        <li>Cliente seleciona filme, data, horário e sala</li>
        <li>Sistema exibe mapa de assentos disponíveis</li>
        <li>Cliente seleciona assento(s) desejado(s) [FS001] [FS002]</li>
        <li>Sistema reserva temporariamente o(s) assento(s) (timer de 5 minutos inicia)</li>
        <li>Cliente informa tipo de ingresso (inteira ou meia-entrada) [FS003]</li>
        <li>Sistema calcula valor total</li>
        <li>Cliente confirma compra</li>
        <li>Sistema solicita dados de pagamento</li>
        <li>Sistema envia dados para ator Pagamento</li>
        <li>Pagamento processa transação [FS004]</li>
        <li>Sistema confirma pagamento</li>
        <li>Sistema finaliza reserva do(s) assento(s)</li>
        <li>Sistema gera ingresso</li>
        <li>Cliente escolhe forma de recebimento (digital ou físico)</li>
        <li>Sistema disponibiliza ingresso ao cliente</li>
      </ul>
    </td>
  </tr>
</table>
