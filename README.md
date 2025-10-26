# Relatório de Manutenção Refratário (PWA)

App PWA para gerar relatórios de manutenção (caldeiraria / refratário) com upload de fotos antes/depois e exportação para PDF.

## Como usar (local)

1. Instale dependências:
```bash
npm install
```

2. Rode em desenvolvimento:
```bash
npm run dev
```

3. Abra o endereço mostrado (ex: http://localhost:5173) no seu celular ou computador.

4. Para instalar no Android: abra no Chrome e escolha **Adicionar à tela inicial**.

## Build e deploy

### Vercel (recomendado)
1. Crie um repositório no GitHub com este código.
2. Conecte o repositório no Vercel (https://vercel.com) e faça deploy.
3. Abra a URL pública no celular e use **Adicionar à tela inicial**.

### GitHub Pages
1. Faça o build: `npm run build`
2. Envie os arquivos da pasta `dist` para um repositório GitHub e habilite Pages — ou use um workflow de GitHub Actions para publicar `dist` automaticamente.

## Observações
- O app salva um rascunho localmente no `localStorage`.
- PDF é gerado localmente com `html2canvas` + `jsPDF`.
- Por segurança, não compartilhe este app publicamente se preferir uso pessoal.