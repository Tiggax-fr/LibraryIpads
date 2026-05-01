# landing-ipad-library

Landing page estática para a "Biblioteca de iPads" — projeto simples para apresentar planos, contato e formulário de solicitação de orçamento.

Conteúdo desta pasta
- `index.html` — página principal (layout, hero, planos, FAQ, CTA);
- `contato.html` — formulário de solicitação de orçamento com feedback (mock);
- `styles.css` — estilos globais e responsivos (CSS moderno com variáveis);
- `package.json` — script de conveniência para iniciar servidor local;
- `README.md` — este arquivo.

Quick start

1) Usando Python (recomendado, sem dependências):

```bash
python -m http.server 5500
```

Abra http://localhost:5500/ no navegador.

2) Usando npm (se preferir o `http-server`):

```bash
npx http-server -c-1 . -p 5500
```

Notas de desenvolvimento
- Porta padrão: `5500` (alterável nas linhas de comando acima).
- O projeto é estático — para tornar o formulário funcional, integre um endpoint (ex.: Formspree, Netlify Forms, Zapier, ou um pequeno backend em Node/Python).
- Tipos de melhoria comuns:
  - Substituir a imagem do Unsplash por imagens próprias em `assets/`;
  - Conectar o formulário em `contato.html` a uma API ou serviço de e-mail;
  - Internacionalizar (i18n) textos e acessibilidade (aria-labels);
  - Otimizar performance e imagens (servir WebP, lazy-loading).

Estrutura sugerida (próximos passos)
- Criar pasta `assets/` para imagens e favicons.
- Adicionar `LICENSE` (ex.: MIT) se quiser publicar.
- Adicionar `CONTRIBUTING.md` com guia de commits e PRs.

Testando localmente
- Abra o navegador em `http://localhost:5500/index.html` ou use o caminho raiz.
- O botão do formulário em `contato.html` exibe uma mensagem de sucesso (simulação) — para testar integração, altere o handler no script do formulário.

Comandos úteis

```bash
# iniciar com Python
python -m http.server 5500

# iniciar com http-server (npm)
npx http-server -c-1 . -p 5500
```

Licença e contato
- Licença: escolha a licença desejada (por padrão, adicione um arquivo `LICENSE` — ex.: MIT).
- Dúvidas / mudanças: edite os arquivos diretamente e reabra o servidor local para ver as alterações.

O que posso fazer a seguir
- Posso adicionar `assets/` e mover a imagem do hero para lá.
- Posso integrar o formulário com Formspree ou implementar um endpoint simples em Node/Python.

Obrigado — diga qual tarefa quer que eu faça depois: otimizar layout, adicionar imagens, ou integrar o formulário.
