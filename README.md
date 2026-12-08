# Autenticação e autorização com Quarkus e Keycloak

Montei este lab para testar como duas pessoas autenticadas podem ter acesso diferente à mesma API. O frontend usa um cliente público do Keycloak. A API Quarkus recebe o token e aplica as roles configuradas no realm `meetup`.

## Arquitetura

O Nginx serve a interface e encaminha as chamadas para a API e para o Keycloak. O MySQL armazena os dados do Keycloak.

![Fluxo do frontend e da API Quarkus com Keycloak](flow/demo.PNG)

## Executar localmente

Com Docker e Docker Compose disponíveis, execute na raiz do repositório:

```sh
docker compose up --build
```

Abra [a interface do lab](http://gateway.docker.internal). A configuração usa o hostname `gateway.docker.internal` para o frontend e para o realm. Confira se ele resolve no seu ambiente Docker e se a porta 80 está livre. O primeiro build da API pode demorar alguns minutos.

Se o navegador não resolver esse hostname, confira primeiro com `docker compose ps` se o Nginx publicou a porta 80. O frontend e o emissor dos tokens OIDC usam o mesmo hostname, então qualquer adaptação precisa manter a configuração de ambos consistente.

## Verificar as permissões

Na interface, faça login com `user1` (senha `user1`) para testar a role `user`. Saia e repita com `user2` (senha `user2`) para testar a role `admin`. Essas contas são exclusivas da demonstração local.

| Rota | Acesso esperado |
| --- | --- |
| `/api/public/` | Qualquer pessoa, sem login. |
| `/api/users/` | Role `user`. |
| `/api/admins/` | Role `admin`. |
| `/api/users_admins/` | Role `user` ou `admin`. |
| `/api/authenticated/` | Qualquer pessoa autenticada. |

Para conferir a autorização, chame `/api/admins/` primeiro como `user1` e depois como `user2`. O resultado esperado é acesso negado no primeiro caso e sucesso no segundo.

![Interface de login e teste de chamadas à API](flow/tela_frontEnd_demo.PNG)

Para encerrar, execute `docker compose down`.

## Material de apoio

![Guia de escolha do fluxo de autorização](flow/como_escolher_fluxo_autorizacao.PNG)
