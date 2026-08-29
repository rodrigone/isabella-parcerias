# Quiz Yamas e Niyamas · Myself Academy

Teste em formato de swipe (estilo Tinder) com 30 cards. No final a pessoa
descobre qual **Yama** e qual **Niyama** mais falam sobre a vida dela agora,
recebe uma leitura curta de graça e libera o mapa completo deixando nome,
e-mail e WhatsApp.

Referência de conteúdo: *Yamas e Niyamas: A Ética do Yoga*, de Deborah Adele.
As leituras de perfil são interpretação da Myself Academy, não texto do livro.

Página: `quiz/index.html`. Arquivo único, sem build e sem dependência.
No GitHub Pages ele fica em `/quiz/`.

## O que editar

Todo o ajuste fica no bloco `CONFIG`, no começo do `<script>`:

| Campo | Para que serve |
|---|---|
| `LEAD_ENDPOINT` | URL que recebe os leads. Vazio = nada é enviado, os dados só aparecem no console e no `localStorage`. |
| `LEAD_MODE` | `"cors"` para a maioria dos serviços. `"no-cors"` para Google Apps Script. |
| `CTA_URL` | Destino do botão final. Hoje aponta para a Myself Academy no Hotmart. |
| `WHATSAPP_MSA` | Reservado para o WhatsApp da Myself, só dígitos com DDI. |
| `SHARE_URL` | Endereço usado no compartilhamento. Por padrão, o endereço da própria página. |

Os textos ficam logo abaixo, em três blocos:

- `V` · os dez princípios, com essência, comportamento, o que nutre, sombra,
  prática de 7 dias e a frase de fechamento.
- `CARDS` · os 30 cards. Cada um tem o texto (`t`), o princípio (`v`) e o peso (`w`).
- `COMBOS` · os 25 pares Yama x Niyama, com nome do arquétipo e descrição.

Para trocar uma pergunta, edite só o `t`. Para mudar o resultado de um par,
edite o `COMBOS` correspondente. Mantenha três cards por princípio, senão a
pontuação fica torta.

## Como a pontuação funciona

Cada card pertence a um princípio. **Sou eu** soma o peso do card, **não sou eu**
subtrai 40% dele. No fim, o princípio com mais pontos entre os cinco Yamas e o
princípio com mais pontos entre os cinco Niyamas formam o par. O percentual do
ranking é a nota normalizada de 0 a 100 dentro do máximo possível de cada
princípio.

## Captação de leads

Os dados são enviados **duas vezes**:

1. `status: "parcial"` · 800ms depois de a pessoa parar de digitar, a cada
   alteração. Serve para não perder quem desiste no meio. Também dispara quando
   a aba é fechada ou vai para segundo plano.
2. `status: "completo"` · quando ela clica em abrir o mapa completo, já com
   nome, e-mail e WhatsApp validados e o consentimento marcado.

Os dois envios carregam o mesmo `id`, então é só sobrescrever o registro
antigo pelo mais recente na hora de consolidar.

Formato enviado (POST, `Content-Type: text/plain`, corpo em JSON):

```json
{
  "id": "uuid do lead, estável entre os envios",
  "status": "parcial | completo",
  "origem": "quiz-yamas-niyamas",
  "enviado_em": "2026-08-29T12:00:00.000Z",
  "nome": "Marina",
  "email": "marina@email.com",
  "whatsapp": "(11) 98765-4321",
  "whatsapp_e164": "5511987654321",
  "consentimento": true,
  "yama": "Asteya",
  "yama_traducao": "não roubar",
  "niyama": "Santosha",
  "niyama_traducao": "contentamento",
  "arquetipo": "O suficiente já está aqui",
  "ranking": [{ "principio": "Asteya", "grupo": "yama", "pontos": 2.1, "percentual": 78 }],
  "respostas": [{ "card": "...", "principio": "Asteya", "resposta": "sou eu" }],
  "pagina": "https://...",
  "referrer": "",
  "utm": { "utm_source": "instagram" }
}
```

O envio usa `Content-Type: text/plain` de propósito: assim o navegador não faz
requisição de verificação (preflight) e a maioria dos serviços aceita direto.

### Opção 1 · Google Sheets (grátis)

1. Crie uma planilha, abra **Extensões → Apps Script** e cole:

```javascript
const ABA = 'leads';

function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  const sh = SpreadsheetApp.getActive().getSheetByName(ABA)
          || SpreadsheetApp.getActive().insertSheet(ABA);

  if (sh.getLastRow() === 0) {
    sh.appendRow(['id','status','enviado_em','nome','email','whatsapp',
                  'whatsapp_e164','consentimento','yama','niyama','arquetipo',
                  'utm_source','utm_campaign','pagina']);
  }

  // atualiza a linha do mesmo id, se já existir
  const ids = sh.getRange(1, 1, Math.max(sh.getLastRow(), 1), 1).getValues().flat();
  const linha = ids.indexOf(d.id) + 1;
  const dados = [d.id, d.status, d.enviado_em, d.nome, d.email, d.whatsapp,
                 d.whatsapp_e164, d.consentimento, d.yama, d.niyama, d.arquetipo,
                 (d.utm || {}).utm_source || '', (d.utm || {}).utm_campaign || '', d.pagina];

  if (linha > 1) sh.getRange(linha, 1, 1, dados.length).setValues([dados]);
  else sh.appendRow(dados);

  return ContentService.createTextOutput('ok');
}
```

2. **Implantar → Nova implantação → App da Web**, executar como você, com acesso
   para **qualquer pessoa**.
3. Copie a URL `/exec` para `LEAD_ENDPOINT` e troque `LEAD_MODE` para `"no-cors"`.

### Opção 2 · Formspree, Zapier, Make, n8n ou ManyChat

Cole a URL do webhook em `LEAD_ENDPOINT` e mantenha `LEAD_MODE: "cors"`.

## LGPD

O formulário traz o aviso de que o texto é salvo enquanto a pessoa digita, um
checkbox de consentimento obrigatório para receber conteúdo e a informação de
como pedir a exclusão. Se a Myself tiver uma política de privacidade publicada,
vale trocar esse trecho por um link para ela.

## Teste local

```bash
npx http-server . -p 8080     # depois abra http://localhost:8080/quiz/
```

Com `LEAD_ENDPOINT` vazio, cada envio aparece no console do navegador com o
prefixo `[Myself · lead ...]`, então dá para conferir o payload sem configurar
nada.
