# Consultor Claro — App do vendedor

Página pública para baixar o app **Consultor Claro** em celulares Android,
sem depender da Wi-Fi do computador.

Esta é a **versão de equipe (1.5)**: a tabela, os preços, os benefícios, o
título e a campanha são oficiais e ficam **somente leitura**. Cada vendedor
edita apenas o próprio **nome e WhatsApp**.

## Link público

**https://pedrohdev07.github.io/consultor-claro-app/**

- Download testado: HTTP 200, 149.097 bytes.
- Tipo servido: `application/vnd.android.package-archive`.
- QR: `qr-download-publico.png` (1200x1200).
- Cartão A4 para imprimir: `cartao-download-publico.pdf`.

## O que tem aqui

- `index.html` — página de download (GitHub Pages).
- `Consultor-Claro.apk` — app versão 1.5, tabela oficial travada, assinado.
- `app-icon.png` — ícone usado na página.
- `qr-download-publico.png` — QR que aponta para esta página.
- `cartao-download-publico.pdf` — cartão A4 com 2 QR codes.
- `LEIA-ME.txt` — instruções rápidas.

## Dados do app

- Pacote: `br.com.consultorclaropedro.app`
- Versão: `1.5` (versionCode 6)
- Tamanho: `149.097` bytes (145,6 KB)
- Android mínimo: 7.0 (API 24)
- SHA-256 do APK:
  `9AB552EFA1B0EBAED6AF356FB52F847913E521993D2E8235F3B53DCA5CD84D08`
- Assinatura: v2 + v3, mesmo certificado do app original.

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

## Como atualizar no futuro

1. Gere o novo APK neutro na pasta `Consultor-Claro-Neutro-Build`.
2. Copie o APK para esta pasta como `Consultor-Claro.apk`.
3. Atualize a versão/tamanho no `index.html` e no cartão.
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

## Aviso

Ferramenta de apoio à venda do consultor. Não é um aplicativo oficial da Claro.
