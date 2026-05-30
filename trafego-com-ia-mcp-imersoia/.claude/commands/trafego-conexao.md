---
name: trafego-com-ia:trafego-conexao
description: Conectar o projeto com o Meta Ads (Facebook + Instagram). Pergunta se o aluno quer usar o conector MCP da Meta no Claude Desktop (recomendado, OAuth) ou criar um App via Facebook Developers (token permanente no .env). Salva o modo escolhido em META_AUTH_MODO. Skill reutilizável, é chamada por /trafego-criar-campanha quando META_AUTH_MODO ainda não está configurada.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion
model: sonnet
---

# Tráfego Conexão. Conectar Projeto com o Meta Ads

Orquestrador do fluxo de conexão. Pergunta o modo, executa o caminho escolhido e salva a preferência em `META_AUTH_MODO` no `.env`.

A especificação técnica completa está em `.claude/skills/trafego-conexao/SKILL.md`. Este command é o orquestrador.

Os dois modos suportados são:

- **`MCP_CONECTOR`**. Conector MCP da Meta no Claude Desktop. Login via OAuth. Recomendado para quem não quer mexer no Facebook Developers.
- **`APP`**. App via Facebook Developers + token permanente salvo no `.env`. Caminho técnico tradicional, portável entre máquinas.

---

## Pré-requisito do aluno (gate antes do Passo 0)

Antes de seguir, confirme com o aluno (se não tiver certeza) que ele já tem os 5 itens abaixo prontos no Meta. Se faltar qualquer um, **interromper aqui** e mandar para o **Bônus 2 do curso (Setup inicial do Meta)**, arquivo `docs/tutoriais/bonus-2-setup-meta.html`. Não tentar ensinar a configurar BM, Página ou Pixel pelo chat. O Bônus 2 cobre isso com prints e passo a passo.

Itens obrigatórios:

1. Business Manager (Portfólio Empresarial) criado em business.facebook.com
2. Página do Facebook (Fanpage) vinculada ao Business Manager
3. Conta de Anúncios ativa dentro do Business Manager (com moeda e fuso configurados)
4. Forma de pagamento cadastrada na Conta de Anúncios
5. Pixel (Conjunto de Dados) criado no Gerenciador de Eventos

Se o aluno não tem certeza, oferecer:

```
Antes de conectar com o Meta, você precisa ter 5 coisas
prontas no seu Business Manager:

1. Business Manager criado
2. Página do Facebook vinculada
3. Conta de Anúncios ativa
4. Forma de pagamento cadastrada
5. Pixel criado

Você já tem tudo isso?

1. Sim, pode continuar
2. Não sei / falta algo

Digite o número:
```

- Opção 1: seguir para o Passo 0.
- Opção 2: parar a skill e instruir: "Abra o Bônus 2 do curso (Setup inicial do Meta), arquivo `docs/tutoriais/bonus-2-setup-meta.html`. Ele tem o passo a passo para criar todos os 5 itens. Quando terminar, volte aqui e rode `/trafego-conexao` de novo."

---

## Passo 0. Verificar estado atual

Aplicar a seção **1. Passo 0. Verificar estado atual** do SKILL.md. Resumo:

- Se `META_AUTH_MODO` já existe com valor `MCP_CONECTOR` ou `APP`: oferecer manter, trocar ou apenas validar.
- Se existe com valor inválido: avisar e seguir para o Passo 1.
- Se não existe ou está vazio: seguir para o Passo 1 sem aviso.

---

## Passo 1. Escolher modo de conexão

Aplicar a seção **2. Passo 1. Escolher modo de conexão** do SKILL.md. O aluno escolhe:

1. MCP da Meta via Claude (recomendado).
2. App via Facebook Developers.

Encaminhar para o caminho escolhido.

---

## Passo 2A. Caminho MCP

🔍 Próximo passo: adicionar o MCP da Meta como conector personalizado no Claude Desktop. Tempo estimado: cerca de 60 segundos.

Aplicar a seção **3. Caminho A. MCP do Claude Desktop** do SKILL.md:

- 3.1. Adicionar o conector personalizado (URL `https://mcp.facebook.com/ads`, nome "Meta Ads").
- Aguardar a confirmação "conectei" do aluno.
- Seguir para o Passo 3.

---

## Passo 2B. Caminho App

🔍 Próximo passo: criar o aplicativo no Facebook Developers e gerar o token permanente. Tempo estimado: 8 a 12 minutos.

Aplicar a seção **4. Caminho B. App via Facebook Developer** do SKILL.md em sequência:

- 4.1. Criar o aplicativo no Facebook Developers (5 etapas + política de privacidade + publicar).
- 4.2. Gerar token permanente via Usuário do Sistema (criar usuário, atribuir ativos, gerar token).
- 4.3. Descobrir o ID da conta de anúncios via API (`/me/adaccounts`). **Nunca pedir o ID manualmente ao aluno.** Com o token em mãos, a skill lista automaticamente as contas que o token enxerga e oferece pro aluno escolher. Detalhes na seção 4.3 do SKILL.md.

Pedir ao aluno apenas **o token** nesse momento. O ID da conta é descoberto via API logo em seguida, não precisa ser colado manualmente.

Seguir para o Passo 3.

---

## Passo 3. Validar conexão

🔍 Próximo passo: validar a conexão. Tempo estimado: cerca de 20 segundos.

Aplicar a seção **5. Validação Final** do SKILL.md, conforme o modo:

- Modo MCP: aplicar 5.1 (tentar chamar uma tool de leitura do MCP).
- Modo APP: aplicar 5.2 (3 testes na Graph API) e, em caso de erro, 5.3 (mapa de erros).

Não salvar `META_AUTH_MODO` no `.env` antes da validação passar.

✅ Concluído: conexão validada.

---

## Passo 4. Salvar no `.env` (com listagem automática de contas no modo APP)

Aplicar a seção **6. Salvamento no `.env`** do SKILL.md, conforme o modo:

### Modo MCP

Salvar apenas `META_AUTH_MODO=MCP_CONECTOR`. Não é preciso listar contas (o MCP já gerencia internamente).

### Modo APP

**OBRIGATÓRIO** seguir esta sequência em ordem, sem pular nenhum item:

1. **Salvar** `META_AUTH_MODO=APP` e `FB_ACCESS_TOKEN_PERMANENTE={token}` no `.env`.
2. **Listar AUTOMATICAMENTE todas as contas que o token enxerga** chamando a Graph API. Esta etapa NUNCA pode ser pulada, mesmo se o aluno já informou um `FB_AD_ACCOUNT_ID`. Use exatamente:

   ```bash
   curl -s "https://graph.facebook.com/v25.0/me/adaccounts?fields=id,account_id,name,account_status,currency&limit=100&access_token=TOKEN"
   ```

3. **Processar a resposta conforme o número de contas retornadas**, seguindo a seção 6.3 do SKILL.md:

   - **Caso A (1 conta):** salvar `FB_AD_ACCOUNT_ID={id}` direto, sem perguntar. Avisar: "Conta única detectada: {nome} ({id}). Salva como padrão."
   - **Caso B (2 ou mais contas):** mostrar tabela completa, perguntar quais salvar, perguntar qual é a padrão, e salvar `FB_AD_ACCOUNT_ID={id_default}` + `FB_AD_ACCOUNT_IDS={id_1},{id_2},...`.
   - **Caso erro (0 contas ou erro 190/200):** consultar o Mapa de Erros (seção 5.3) e orientar o aluno a refazer o Passo 4.2.2 do SKILL.md (atribuir ativos).

A skill **nunca deixa o aluno digitar o ID da conta manualmente** quando a listagem automática está disponível. Manter consistência: sempre buscar e listar.

---

## Passo 5. Saída final

Aplicar a seção **7. Saída final** do SKILL.md. Mostrar o bloco de confirmação ao aluno com o modo salvo e o próximo passo recomendado (`/trafego-criar-campanha`).

---

## Princípios que este command nunca viola

Carregar e respeitar os 7 princípios da seção **9. Princípios que esta skill nunca viola** do SKILL.md. Em especial:

1. Nunca salvar `META_AUTH_MODO` antes da validação passar.
2. Nunca exibir o token no chat. Usar `***TOKEN_MASCARADO***` ou apenas confirmar com "salvo".
3. Cada chamada `curl` à Graph API é uma `Bash` independente, com o token inline. Nunca empacotar com `python3 << 'EOF'` nem com `curl | python3 -c`.
