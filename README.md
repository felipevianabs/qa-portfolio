# qa-portfolio

Portfólio de estudos em QA e automação de testes.

## Restful-booker (testes manuais de API com Postman)

- POST /auth: retorna 200 com o token criado
- GET /booking/{id}: retorna 200 e os dados da reserva
- POST /booking: cria reserva, retorna 200 com bookingid
- Verificação: a reserva criada foi consultada e os dados conferem

## Restful-booker: testes de API com Postman

API de prática: https://restful-booker.herokuapp.com

### Como executar

1. Importe os arquivos da pasta `postman/` no Postman (collection e environment).
2. Selecione o environment no canto superior direito.
3. Clique em **Run collection** e execute na ordem.

As variáveis `token` e `booking_id` são preenchidas automaticamente pelos scripts.

### O que cada requisição valida

| Requisição | Método e rota | O que valida |
|---|---|---|
| POST Token request | POST /auth | Status 200; tempo de resposta menor que 1000 ms; resposta em formato JSON; presença do campo `token`; cria a variável `token` |
| POST Booking Felipe | POST /booking | Status 200; tempo de resposta menor que 1000 ms; presença de `bookingid` e dos dados enviados; cria a variável `booking_id` |
| GET Booking | GET /booking | Status 200; tempo de resposta menor que 1000 ms; resposta em formato de lista; itens da lista possuem `bookingid` |
| GET Booking Felipe ID | GET /booking/{id} | Status 200; tempo de resposta menor que 1000 ms; presença dos campos obrigatórios |
| PUT Booking Felipe | PUT /booking/{id} | Status 200; dado atualizado na resposta |
| DELETE Booking Felipe | DELETE /booking/{id} | Status 201 |

### Observações de QA

- `DELETE /booking/{id}` retorna 201, quando o esperado seria 204.

### Cenários a testar em seguida

- GET de ID inexistente (esperado: 404)
- PUT sem token (esperado: 403)
- POST sem campo obrigatório