# Consultor Claro Pedro — Download público

Página pública para baixar o app **Consultor Claro Pedro** em celulares Android,
sem depender da Wi-Fi do computador.

## Link público

**https://pedrohdev07.github.io/consultor-claro-pedro-download/**

- Download testado: HTTP 200, 149.097 bytes.
- Tipo servido: `application/vnd.android.package-archive`.
- QR: `qr-download-publico.png` (1200x1200).
- Cartão A4 para imprimir: `cartao-download-publico.pdf`.

## O que tem aqui

- `index.html` — página de download (GitHub Pages).
- `Consultor-Claro-Pedro.apk` — app versão 1.4, assinado, pronto para instalar.
- `app-icon.png` — ícone usado na página.
- `qr-download-publico.png` — QR que aponta para esta página (gerado após publicar).
- `LEIA-ME.txt` — instruções rápidas para o consultor.

## Dados do app

- Pacote: `br.com.consultorclaropedro.app`
- Versão: `1.4` (versionCode 5)
- Tamanho: `149.097` bytes (145,6 KB)
- Android mínimo: 7.0 (API 24)
- SHA-256 do APK:
  `AFBFB1D7E7DC6C5E474F7676BE0495F2841AAADFBE94236C18646ABF55ED99EF`
- Assinatura: v2 + v3, certificado
  `f6f57b894baa597d2bacec4337b207ae5af058ebc6236f2aeaf41adc3a2fd482`

## Como atualizar no futuro

1. Gere o novo APK na pasta do projeto original (`Consultor-Claro-App`).
2. Copie o novo APK para esta pasta, mantendo o nome `Consultor-Claro-Pedro.apk`.
3. Atualize a versão/tamanho no `index.html`.
4. Faça commit e envie para o GitHub:

```powershell
git add .
git commit -m "Atualiza app para a versao X.Y"
git push
```

O GitHub Pages publica a nova versão em alguns minutos.

## Segurança

- Não coloque o arquivo `claro-release.jks` nem a senha neste repositório.
- O link é público: qualquer pessoa com o endereço pode baixar o APK.
- O app não tem login. Cada instalação começa com a tabela/contato atuais;
  o vendedor deve trocar em **Engrenagem → Meus dados**.

## Aviso

Ferramenta de apoio à venda do consultor. Não é um aplicativo oficial da Claro.
