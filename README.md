# Resultados demonstrativos

## FTP — exemplo fictício
- Alvo ilustrativo: `192.168.56.20`
- Serviço hipotético: FTP/TCP 21
- Conta fictícia: `ftp_teste`
- Resultado hipotético: uma senha fraca de laboratório seria aceita.
- Interpretação: credenciais previsíveis representam risco.

Cenário: auditoria FTP em laboratório
Host ilustrativo: 192.168.56.20
Serviço ilustrativo: FTP/21
Conta: ftp_teste
Resultado hipotético: credencial fraca aceita


## DVWA — exemplo fictício
- Aplicação: DVWA
- Protocolo: HTTP em laboratório isolado
- Resultado hipotético: formulário retorna sucesso ou falha conforme dados/configuração.
- Controles: limitação de tentativas, proteção de sessão, CSRF e HTTPS.

[SIMULAÇÃO — OBSERVAÇÃO FICTÍCIA]
Método: POST de formulário de autenticação
Campos conceituais: usuário e senha
Resposta hipotética: falha para credencial inválida


## SMB / password spraying — exemplo fictício
- Alvo ilustrativo: `192.168.56.30`
- Serviço hipotético: SMB/TCP 445
- Contas fictícias: `aluno_lab`, `operador_demo`, `conta_smb_demo`
- Controles: política de senhas, restrição de rede, MFA quando aplicável e monitoramento.

[SIMULAÇÃO — REGISTRO FICTÍCIO]
Serviço: SMB
Estratégia estudada: password spraying
Escopo: contas fictícias em ambiente isolado
Resultado: sem autenticação real verificada

| Cenário | Risco | Mitigação |
|---|---|---|
| FTP | Senha fraca e tráfego sem criptografia | SFTP/FTPS, restrição de rede |
| DVWA | Tentativas automatizadas | Rate limiting, MFA, proteção de sessão |
| SMB | Senhas previsíveis e tentativas distribuídas | Restringir SMB, política de senha, logs |
