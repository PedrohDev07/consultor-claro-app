# Consultor Claro — App do vendedor

Página pública para baixar o app **Consultor Claro** em celulares Android,
sem depender da Wi-Fi do computador.

Esta é a **versão de equipe (1.7)**: a tabela oficial é atualizada pelo
administrador e chega sozinha ao app quando o vendedor abre ou reabre com
internet. Cada vendedor edita apenas o próprio **nome e WhatsApp**.

## Link público

**https://pedrohdev07.github.io/consultor-claro-app/**

- Download testado: HTTP 200, 153.193 bytes.
- Tipo servido: `application/vnd.android.package-archive`.
- QR: `qr-download-publico.png` (1200x1200).
- Cartão A4 para imprimir: `cartao-download-publico.pdf`.

## Painel da tabela oficial (só o administrador)

**https://pedrohdev07.github.io/consultor-claro-tabela/**

O painel lê e publica o arquivo `tabela.json` do repositório
`github.com/PedrohDev07/consultor-claro-tabela`.

Para publicar, o administrador precisa de um **token fino do GitHub** com
permissão `Contents: Read and write` somente nesse repositório. O token fica
salvo apenas no navegador dele. O passo a passo aparece na própria página do
painel.

## Versão web para vendedor com iPhone

**https://pedrohdev07.github.io/consultor-claro-app/iphone/**

Abre no Safari, sem instalar nada. Tem a mesma tabela oficial, o mesmo
cadeado (só nome e WhatsApp são editáveis) e gera o link do cliente e o card.

No iPhone, o card pode ser compartilhado pelo botão **Compartilhar** ou
salvo como imagem e anexado manualmente no WhatsApp.

Dica: no Safari, toque em **Compartilhar → Adicionar à Tela de Início** para
ficar com um ícone parecido com um app.

## O que tem aqui

- `index.html` — página de download (GitHub Pages).
- `Consultor-Claro.apk` — app versão 1.7, tabela oficial travada, assinado.
- `iphone/index.html` — versão web para iPhone.
- `iphone/manifest.json` — configuração para adicionar à Tela de Início.
- `iphone/html2canvas.min.js` — geração do card no navegador.
- `app-icon.png` — ícone usado na página.
- `qr-download-publico.png` — QR que aponta para esta página.
- `cartao-download-publico.pdf` — cartão A4 com 2 QR codes.
- `LEIA-ME.txt` — instruções rápidas.

## Dados do app

- Pacote: `br.com.consultorclaropedro.app`
- Versão: `1.7` (versionCode 8)
- Tamanho: `153.193` bytes (149,6 KB)
- Android mínimo: 7.0 (API 24)
- SHA-256 do APK:
  `A83F6F516EC955FA6426AF4D50403C7E05001D5277CC7F0AEE1515E77EBAC6B8`
- Assinatura: v2 + v3, mesmo certificado do app original.

## Como a atualização da tabela funciona

1. O administrador publica no painel.
2. O painel grava o `tabela.json` no GitHub e confirma pelo commit.
3. Quando o vendedor abre ou reabre o app com internet, o app lê o commit
   mais recente e baixa a tabela daquele commit.
4. A tabela fica guardada no aparelho e continua valendo offline.
5. Se o vendedor estiver com uma proposta na tela, o preço dela não muda no
   meio da venda: a tabela nova passa a valer na próxima simulação.

O app também tem o botão **Verificar agora** em **Engrenagem → Meus dados**.

## O que é travado e o que é editável

Editável em **Engrenagem → Meus dados**:

- Seu nome
- Seu WhatsApp (com DDD)

Somente leitura:

- Planos, preços, selos e benefícios
- Título do simulador
- Frase da campanha
- Importação de outra tabela

O vendedor continua podendo gerar o link do cliente e enviar o card pelo
WhatsApp normalmente.

## Como atualizar o APK no futuro

1. Gere o novo APK de equipe na pasta `Consultor-Claro-Neutro-Build`.
2. Copie o APK para esta pasta como `Consultor-Claro.apk`.
3. Atualize a versão/tamanho/hash no `index.html`, no cartão e nos LEIA-ME.
4. Faça commit e envie para o GitHub:

```powershell
git add .
git commit -m "Atualiza app para a versao X.Y"
git push
```

O GitHub Pages publica em alguns minutos.

## Segurança

- Não coloque o arquivo `claro-release.jks` nem a senha neste repositório.
- O link é público: qualquer pessoa com o endereço pode baixar o APK.
- O app não tem login. Cada instalação começa neutra; o vendedor preenche
  nome e WhatsApp em **Engrenagem → Meus dados**.
- O token do painel não fica no APK nem neste repositório. Ele só existe no
  navegador do administrador.
- A tabela oficial é pública (preços não são segredo). O token tem acesso
  somente ao repositório da tabela, não ao APK.

## Aviso

Ferramenta de apoio à venda do consultor. Não é um aplicativo oficial da Claro.
