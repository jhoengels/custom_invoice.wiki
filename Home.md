Se agrega a la vista Qweb de la factura:

`<t t-set="get_fecha_emision" t-value="o.run_sql()"/>`
`<p > Fecha emision: <span t-esc="get_fecha_emision" /> </p>`
`<t t-set="get_transportista" t-value="o.run_sql1()"/>`
`<p > Método de Envío: <span t-esc="get_transportista" /> </p>`

los métodos están definidos en el modulo custom_invoice.