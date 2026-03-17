# KEEPHUB — Spec para Claude Code

## O que é
App single-file HTML (index.html) que funciona como hub de projetos + mini CRM de vendas. Sem framework, sem build. HTML + CSS + JS puro. Deploy no GitHub Pages e Netlify.

## Referência visual
Site: https://keepcoding.net.br/
- Fundo preto puro #000
- Accent laranja #f97316
- Fonte: Outfit (Google Fonts)
- Fonte mono: JetBrains Mono (Google Fonts)

## Logo
Ícone quadrado arredondado laranja #f97316 com letra "K" branca + texto "Keep" branco + "Hub" laranja. Tudo na fonte Outfit bold.

## Persistência
Firebase Realtime Database para dados compartilhados. Qualquer pessoa com o link vê os mesmos dados. Configurar um projeto Firebase gratuito e incluir o config diretamente no HTML.

Fallback: localStorage (caso Firebase esteja offline).

## Estrutura da página

```
HEADER (sticky, blur)
  [Logo K KeepHub] [Input busca] [Btn Exportar JSON] [Btn Importar JSON] [Btn + Novo Projeto]

BARRA STATUS
  [● Online] Último sync: HH:MM:SS

CONTADORES + FILTROS
  [N Projetos] [N Repos] [N Sites] [N Em Tratativa] | [Todos] [App] [Website] [...]

GRID DE CARDS (responsive, auto-fill minmax 320px)
  Cada card:
    - Banner (imagem logo ou gradiente gerado pelo nome)
    - Título do projeto
    - Categoria (uppercase, small)
    - Badge do pipeline (etapa atual, cor correspondente)
    - Links (GitHub, Site ao Vivo, etc)
    - Botões: [Editar] [📎 Tratativas] [Excluir]
```

## CRUD de Projetos (modal)

Campos:
- nome (text, obrigatório)
- categoria (text livre)
- logo (URL, opcional)
- links (array dinâmico, cada item: tipo select + URL input)
  - Tipos: GitHub, Site ao Vivo, Netlify, Outro

## CRM de Tratativas (drawer lateral direito)

Ao clicar "📎 Tratativas" abre painel lateral com pipeline vertical de 7 etapas. Cada etapa é clicável e expande um formulário. Os dados são salvos por etapa.

### Etapa 1: Prospecção 🔍 (cor: #3b82f6)
- dono: text "Nome do Dono"
- whatsapp: text "WhatsApp"
- cidade: text "Cidade/UF"
- cnpj: text "CNPJ"
- servicos: textarea "Serviços"
- obs: textarea "Observações"

### Etapa 2: 1º Contato 📞 (cor: #8b5cf6)
- data_contato: date
- canal: select [WhatsApp, Ligação, E-mail, Presencial, Instagram, Outro]
- resposta: select [Respondeu com interesse, Respondeu sem interesse, Sem resposta, Pediu pra ligar depois, Bloqueou]
- obs: textarea

### Etapa 3: Qualificação 🎯 (cor: #f97316)
- interesse: select [Alto, Médio, Baixo, Indefinido]
- capacidade_pgto: select [Sim tranquilo, Sim mas apertado, Não sei, Provavelmente não]
- usa_app: select [Não usa nada, Usa WhatsApp só, Usa outro app, Usa planilha]
- dor_principal: textarea
- obs: textarea

### Etapa 4: Demo 🖥️ (cor: #06b6d4)
- data_demo: date
- oque_mostrou: textarea
- reacao: select [Adorou, Gostou, Ficou em cima do muro, Não curtiu]
- objecoes: textarea
- obs: textarea

### Etapa 5: Negociação 🤝 (cor: #eab308)
- proposta_enviada: select [Sim, Não, Enviou por WhatsApp, Enviou por e-mail]
- valor_proposto: text
- contraproposta: text
- desconto: text
- obs: textarea

### Etapa 6: Fechamento ✅ (cor: #22c55e / #ef4444 se perdido)
- status_final: select [GANHO ✅, PERDIDO ❌, EM PAUSA ⏸️]
- data_fechamento: date
- valor_fechado: text
- forma_pagamento: select [Pix, Cartão, Boleto, Outro]
- motivo_perda: textarea
- obs: textarea

### Etapa 7: Pós-venda 🌟 (cor: #22c55e)
- onboarding: select [Sim, Parcial, Não]
- primeiro_mes: select [Satisfeito, Com ressalvas, Insatisfeito]
- renovacao: select [Sim, Provável, Incerto, Não]
- obs: textarea

## Modelo de dados (JSON)

```json
{
  "id": 1773686652562,
  "name": "ChegaLa",
  "category": "App",
  "logo": "https://url-logo.png",
  "links": [
    { "type": "live", "url": "https://site.com" }
  ],
  "pipeline": {
    "prospeccao": { "dono": "João", "whatsapp": "(32)99999-9999", "cidade": "JF/MG" },
    "contato": { "data_contato": "2026-03-15", "canal": "WhatsApp", "resposta": "Respondeu com interesse" }
  }
}
```

## Dados iniciais (pré-carregar no Firebase e no código)

```json
[
  {
    "id": 1773686652562,
    "name": "Borracharia Movel 24H JF",
    "category": "",
    "logo": "",
    "links": [{ "type": "live", "url": "https://ielgomesjf-web.github.io/suaempresaqui/#/provider" }],
    "pipeline": {}
  },
  {
    "id": 1773675677704,
    "name": "ChegaLa",
    "category": "App",
    "logo": "https://raw.githubusercontent.com/fabiocostaMKT/fabiohub/main/logoCHEGALA.png",
    "links": [{ "type": "live", "url": "https://h.app.chega.la/acessos" }],
    "pipeline": {}
  },
  {
    "id": 1773675433359,
    "name": "GS CLASSICS",
    "category": "",
    "logo": "https://raw.githubusercontent.com/fabiocostaMKT/keephub/main/logoGSCLASSICS.png",
    "links": [{ "type": "live", "url": "https://gsclassicos.riscozero.app/" }],
    "pipeline": {}
  },
  {
    "id": 1773675163023,
    "name": "GZR",
    "category": "App",
    "logo": "https://raw.githubusercontent.com/ielgomesjf-web/fabiohub/master/grz-logo.svg",
    "links": [{ "type": "live", "url": "https://fabio-ia-app.netlify.app/" }],
    "pipeline": {}
  },
  {
    "id": 1,
    "name": "Tiago Borracheiro",
    "category": "Website",
    "logo": "",
    "links": [
      { "type": "github", "url": "https://github.com/ielgomesjf-web/tiago-borracheiro" },
      { "type": "live", "url": "https://ielgomesjf-web.github.io/tiago-borracheiro/" }
    ],
    "pipeline": {}
  }
]
```

## Firebase setup (incluir no HTML)

```html
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-database-compat.js"></script>
```

Lógica:
1. Na init(), buscar dados do Firebase (`ref('projects')`)
2. Se Firebase vazio, gravar os dados iniciais
3. Toda operação de save() grava no Firebase E no localStorage
4. Usar `firebase.database().ref('projects').on('value', ...)` para ouvir mudanças em tempo real
5. O Claude Code deve criar um projeto Firebase e inserir o config no HTML

## Funcionalidades

- CRUD projetos (criar, editar, excluir com confirmação)
- Busca por nome/categoria/URL
- Filtro por categorias (tabs dinâmicas)
- Pipeline CRM por projeto (drawer lateral, 7 etapas)
- Badge colorido no card mostrando etapa atual
- Exportar JSON (download)
- Importar JSON (file picker)
- Sync Firebase em tempo real
- Responsivo (mobile OK)
- Atalhos: "/" busca, "Escape" fecha modais

## Paleta CSS completa

```
Fundo:      #000000, #0a0a0a, #161616, #1f1f1f
Cards:      #0d0d0d
Bordas:     #1e293b, #334155
Textos:     #e2e8f0, #94a3b8, #64748b
Accent:     #f97316 (laranja)
Sucesso:    #22c55e
Erro:       #ef4444
Info:       #3b82f6
Warning:    #eab308
Purple:     #8b5cf6
Cyan:       #06b6d4
```

## Deploy

- GitHub: https://github.com/fabiocostaMKT/keephub
- Ativar GitHub Pages (Settings > Pages > main > root)
- Netlify: drag & drop da pasta no https://app.netlify.com/drop

## Repositório

Owner: fabiocostaMKT
Repo: keephub
Arquivos: index.html + data.json (opcional, backup)
