# Planos da Clara (decidido em dez/2026)

Igual plano de celular, mas a Clara **nunca corta** o atendimento.

| Plano | Preço (a testar) | Limite por mês |
|---|---|---|
| Básico | R$ 149 | 300 conversas |
| Profissional | R$ 249 | 800 conversas + lembretes |
| Clínica | R$ 399 | 2.000 conversas, vários profissionais |
| Pacote extra | R$ 39 | +200 conversas |

- **Conversa** = um paciente falando com a Clara num dia (não importa quantas mensagens).
- Aviso ao dono com 80% usado, oferecendo pacote extra.
- Passou do limite: a Clara **continua atendendo**; cobra o extra depois ou sobe de plano.
- Urgência nunca conta nem para.
- Quadro **"Meu plano"** na agenda online (barrinha tipo "gigas" + botão comprar mais).
- Painel do administrador: uso e custo de cada cliente.
- Pagamento depois: Asaas ou Mercado Pago (Pix, cartão, boleto).
- Custo estimado: ~R$ 0,05–0,08 por conversa (IA + lembretes) + servidor.
- **Antes de construir:** medir conversas e custo reais no piloto do consultório para acertar os limites.

## Cobrança (decidido)
- No começo: **Pix direto** na conta do Luiz (sem taxa). Controle manual de quem pagou.
- Com uns 15–20 clientes: avaliar cobrança automática (Asaas ou Mercado Pago, ~R$ 1–3 por boleto/Pix; cartão ~3–5%).

## Regra de pagamento (decidido e já no sistema)
- Pagou, funciona. Não pagou, a assistente pausa.
- Aviso ao dono 3 dias antes e no dia do vencimento.
- 3 dias de tolerância; depois disso a assistente para de responder os clientes (as mensagens continuam chegando no WhatsApp do negócio).
- Marcou como pago no painel do administrador: ela volta na hora e o dono recebe "Pagamento confirmado".
- Cliente novo: o primeiro mês vence no dia em que entrou.
- Cortesia (como o consultório da mãe) nunca pausa.
- Falta: colocar sua chave Pix em `negocio.yaml` para ir junto nos avisos.
