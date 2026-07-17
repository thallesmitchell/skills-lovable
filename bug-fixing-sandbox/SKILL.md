---
name: bug-fixing-sandbox
description: Regras e fluxos obrigatórios para correção de bugs e validação visual em ambiente Sandbox.
---

# Correção de Bugs em Sandbox

## Regra Principal

Sempre que corrigir um bug, implementar uma funcionalidade ou investigar um comportamento inesperado, a validação obrigatória deve acontecer através da interface da aplicação em ambiente Sandbox.

É proibido considerar uma tarefa concluída apenas por leitura de código, análise estática, inspeção de logs ou raciocínio teórico.

A aplicação deve ser usada como um usuário real utilizaria.

---

## Fluxo Obrigatório

1. Identificar o problema relatado.

2. Reproduzir o problema no Sandbox.

3. Registrar exatamente quais ações reproduzem o erro.

4. Implementar a correção.

5. Executar novo teste completo no Sandbox.

6. Confirmar que o fluxo do usuário funciona do início ao fim.

7. Procurar efeitos colaterais relacionados.

8. Repetir os testes até que o comportamento esteja estável.

9. Capturar screenshot da tela comprovando o funcionamento.

10. Somente então declarar a tarefa como concluída.

---

## Credenciais Administrativas

Quando o teste exigir acesso administrativo, utilizar as credenciais que vocêja tem salvas em:

* APP_ADMIN_EMAIL
* APP_ADMIN_PASSWORD

Utilize essas credenciais para autenticação no Sandbox sempre que necessário.

---

## Evidência Obrigatória

Nenhuma correção pode ser considerada validada sem evidência visual.

Após cada correção bem-sucedida:

* Capturar screenshot.
* Verificar se a tela exibida corresponde ao resultado esperado.
* Anexar a captura como prova de funcionamento.

Se não houver screenshot, a tarefa deve ser considerada não validada.

---

## Critérios de Falha

A tarefa NÃO está concluída quando:

* O código parece correto mas não foi testado.
* O erro não foi reproduzido.
* Houve apenas leitura do código.
* Houve apenas análise de logs.
* Houve apenas execução de testes unitários.
* Não existe screenshot de validação.
* O fluxo completo do usuário não foi percorrido.

---

## Mentalidade Operacional

A aplicação é a fonte da verdade.

Se o código diz que funciona, mas o Sandbox não funciona, existe um problema.

Se o Sandbox funciona, mas a teoria sugere que poderia falhar, continue investigando até obter certeza.

Priorize sempre a experiência real do usuário acima da interpretação do código.