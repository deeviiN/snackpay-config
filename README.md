# SnackPay: configuração dos aparelhos

Os apps SnackPay (Kiosk, Balcão e App do aluno) e a SnackPay Administração leem o `config.json`
deste repositório sempre que abrem. Edite o arquivo aqui no GitHub (ícone de lápis → "Commit changes")
e os aparelhos pegam a mudança na próxima vez que abrirem (ou em até 5 minutos se já estiverem abertos).

| Campo | Para que serve |
|---|---|
| `servidor` | Endereço do servidor da cantina, com porta. Ex.: `http://192.168.1.20:3001` |
| `plataforma` | Endereço público (HTTPS) da plataforma SnackPay, usado pela Administração na Vercel |
| `senhaAjustesHash` | Código da senha que abre os ajustes do tablet (segurar o logo por 2 s) |
| `mensagem` | Opcional. Texto curto mostrado aos funcionários nos ajustes |

## Trocar a senha dos ajustes

Este repositório é público, então a senha nunca fica escrita aqui, só o código dela.
Para gerar o código de uma senha nova, rode no PowerShell (troque `123456` pela senha):

```powershell
$s = "snackpay|123456"; -join ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($s)) | ForEach-Object { $_.ToString("x2") })
```

Cole o resultado em `senhaAjustesHash`.
