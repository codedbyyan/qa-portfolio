Título: Login com senha errada retorna 200 (deveria ser 401)
Ambiente: Postman, API restful-booker.herokuapp.com, 08/12/2026
Pré-condição: o usuário admin já existe (credencial da documentação)
Passos: 
1. Criar uma requisição POST em https://restful-booker.herokuapp.com/auth
2. No Body (raw, JSON), enviar {"username": "admin", "password": "senhaerrada"}
3. Clicar em Send
Resultado esperado: status 401 e nenhum token
Resultado obtido: status 200 OK e o conteúdo {"reason": "Bad credentials"}
Severidade: média. Nenhum token é entregue, mas quem confere só o status acha que o login deu certo.
Evidência: bug-001-evidencia.png (print com URL, Body e resposta)