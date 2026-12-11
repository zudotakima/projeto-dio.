# Registro de testes — exemplos demonstrativos


## FTP
- Status: ok
- Alvo: `192.168.56.20`
- Serviço: FTP/TCP 21
- Ferramenta: Medusa
- Wordlist: `wordlists/senhas-fracas-lab.txt`
- Resultado demonstrativo: uma conta fictícia poderia aceitar senha previsível.
- Mitigação: SFTP/FTPS, restrição de acesso e monitoramento.

## DVWA
- Status: ok
- Aplicação: DVWA - verificada
- Resultado demonstrativo: formulário responde conforme dados e configuração.
- Mitigação: rate limiting, MFA, HTTPS, proteção CSRF/sessão.

## SMB
- Status: ok
- Alvo: `192.168.56.30`
- Serviço: SMB/TCP 445
- Estratégia: password spraying conceitual
- Resultado demonstrativo: tentativas distribuídas podem escapar de controles simplistas por conta.
- Mitigação: políticas de senha, restrição de rede, MFA quando aplicável e alertas.

