# Teste da Clara no meu número

| Papel | Número |
|---|---|
| Clara | 98142-2707 (WhatsApp Business) |
| Doutora | 98214-7030 |
| Pacientes | celulares da família |

## Parte A — Celular (hoje)
- [ ] Instalar o **WhatsApp Business** no chip 98142-2707 (dá para migrar do WhatsApp comum sem perder conversas).
- [ ] Colocar nome do perfil: "Clara (teste)".

## Parte B — Meta (computador ou "site para computador" no celular)
- [ ] developers.facebook.com/apps → app **Clara** → WhatsApp → Configuração da API.
- [ ] Ver se a conta destravou (antes dizia "Conta restrita"). Se continuar travada: criar portfólio novo.
- [ ] **Adicionar número de telefone** → escolher a opção de **conectar um número do app WhatsApp Business** → seguir o QR code/código no próprio WhatsApp Business.
- [ ] Mandar para o Claude **só o Phone number ID** do número novo (não é segredo).
- [ ] Criar os 2 modelos de mensagem (textos em `docs/modelos-meta.md` no projeto): `aviso_dono` e `lembrete_cliente`.
- [ ] Nunca colar token nem chave secreta no chat.

## Parte C — Ligar a Clara no notebook (o Claude guia ao vivo)
- [ ] Baixar o projeto e instalar (`pip install -e .`).
- [ ] Colocar as variáveis WHATSAPP_TOKEN, WHATSAPP_APP_SECRET, WHATSAPP_VERIFY_TOKEN (no notebook, não no chat).
- [ ] Rodar `python -m atendente servidor`.
- [ ] Abrir um túnel grátis (cloudflared) para a Meta achar o notebook e colocar o endereço `.../webhook` na Meta.
- [ ] Família manda mensagem para o 98142-2707 → a doutora (98214-7030) recebe os pedidos.

## O que testar
- Preço, endereço, horário, marcar, horário ocupado, urgência ("dor no dente"), foto, áudio.
- Doutora responde SIM/NAO; assume a conversa e manda DEVOLVER.
- Lembrete 1 h antes; resumo das 19h.
- Anotar tudo que ficou estranho e mandar para o Claude.

## Onde paramos (01/01/2027)
- Portfólio antigo "Titan assistente pessoal" está **bloqueado** (não deixa adicionar número). Apps "Clara" e "Titan(01)" estão nele: não usar.
- Criado portfólio novo **Clara atendimento** (falta ligar a autenticação de dois fatores).
- Criado app novo **Clara atendimento** dentro dele.
- Ao pedir o código do 98142-2707 deu **"too_recent"** (cedo demais). Esperar algumas horas e tentar **uma vez** (SMS ou ligação). Não ficar repetindo.
- Próximo: código → Phone number ID → publicar o app (precisa do link de privacidade) → ligar a Clara no notebook.
- Para vender: Coexistência (app + Clara no mesmo número) exige virar Provedor de Tecnologia = verificar empresa (CNPJ).
