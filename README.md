# Landing page: Barbearia Alinhado

Landing page de uma barbearia, feita com **HTML, CSS e JavaScript puro** (sem frameworks). A marca é fictícia e o projeto serve como demonstração de portfólio.

## O que tem na página

- Poste de barbeiro animado como identidade visual
- Lista de serviços e preços; cada serviço abre o WhatsApp com a mensagem já preenchida
- Indicador "Aberto agora / Fechado" calculado pelo horário de atendimento
- Horários e endereço com botão para o mapa
- Layout responsivo e navegação por teclado; a animação respeita a preferência "reduzir movimento"

## Como adaptar para um cliente

Tudo o que muda de cliente para cliente fica no bloco `CONFIG` no fim do `index.html`:

- `whatsapp`: número com DDI e DDD, só dígitos (ex.: `5561999999999`)
- `hours`: horário de abertura e fechamento de cada dia da semana

Depois, troque no HTML o nome da barbearia, os serviços, os preços e o endereço.

## Como ver

Abra o `index.html` no navegador. Não precisa instalar nada.

## Como publicar de graça

**GitHub Pages:** em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`.

**Vercel ou Netlify:** conecte o repositório e publique, sem nenhuma configuração extra.
