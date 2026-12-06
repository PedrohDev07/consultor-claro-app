# Versão web para iPhone

Página: **https://pedrohdev07.github.io/consultor-claro-app/iphone/**

Abre no Safari, sem instalar. Usa a mesma tabela oficial do APK e o mesmo
cadeado: o vendedor edita apenas nome e WhatsApp.

## Diferenças em relação ao APK

- `index.html` é uma cópia do `index-source.html` do build de equipe.
- `window.APP_SHARE_BASE` aponta para a página de cliente já existente
  (`consultor-claro-pedro.netlify.app`).
- O `html2canvas.min.js` é local, para o card funcionar sem CDN.
- A sincronização consulta CDN, raw e Pages em paralelo e usa a tabela
  válida com `updatedAt` mais recente. O painel faz purge do CDN ao publicar.
- `manifest.json`, `icon-180.png`, `icon-192.png` e `icon-512.png` permitem
  **Adicionar à Tela de Início** no Safari.

## Como atualizar no futuro

1. Gere o novo `index-source.html` no `Consultor-Claro-Neutro-Build`.
2. Copie para `iphone/index.html`.
3. Reaplique as alterações:
   - meta tags de PWA e `manifest.json`;
   - `window.APP_SHARE_BASE`;
   - `<script src="html2canvas.min.js"></script>`;
   - timeout e busca paralela das três fontes em `fetchOfficialTable`.
4. Se o ícone mudar, gere novamente `icon-180.png`, `icon-192.png` e
   `icon-512.png` a partir do novo ícone.
5. Faça commit e push. O GitHub Pages publica em alguns minutos.

## Limitações no iPhone

- Não é um app da App Store; é uma página web que pode ser adicionada à
  Tela de Início.
- O envio do card depende da Web Share API do Safari. Se ela não anexar a
  imagem, o app baixa o card e abre o WhatsApp para anexar manualmente.
- A tabela atualiza ao abrir ou atualizar a página, não em tempo real
  enquanto a página está parada.
