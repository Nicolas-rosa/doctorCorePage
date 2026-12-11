# Doctor Core Page

Template de landing page em React para médicos, consultórios e clínicas. O exemplo demonstra como apresentar perfil profissional, serviços, conteúdo informativo, perguntas frequentes e canais de contato numa interface responsiva.

O conteúdo de demonstração fica centralizado em `src/data/siteContent.js`, separado dos componentes. A aplicação inclui versões em português e inglês e alternância de tema claro/escuro.

> **Antes de publicar:** substitua o nome, textos, imagens, depoimentos, contatos e textos legais de exemplo. O formulário é apenas de interface e não envia dados a um serviço ou backend.

## Tecnologias

- React e Vite
- JavaScript e CSS
- Componentes reutilizáveis e tokens visuais

## Executar localmente

Requisitos: Node.js 18+ e npm.

```bash
git clone https://github.com/Nicolas-rosa/doctorCorePage.git
cd doctorCorePage
npm install
npm run dev
```

Abra `http://localhost:5173`.

Para gerar e visualizar a versão de produção:

```bash
npm run build
npm run preview
```

## Personalização

1. Edite `src/data/siteContent.js` para ajustar identidade, navegação, textos em português/inglês, serviços, FAQ, artigos e contatos.
2. Ajuste `src/tokens/tokens.css` e `src/styles.css` para personalizar cores e estilos.
3. Atualize os componentes em `src/components/` apenas quando a estrutura da interface precisar mudar.

As rotas configuráveis incluem início, sobre, serviços, conteúdo, contato, FAQ e privacidade. O projeto é somente front-end: conecte o formulário a um backend ou serviço apropriado e publique uma política de privacidade revisada antes de coletar dados.