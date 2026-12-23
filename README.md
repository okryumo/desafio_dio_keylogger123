# Keylogger - laboratório educacional

Projeto desenvolvido para estudar o funcionamento de capturas de teclas em Python, no contexto de detecção e análise de segurança.

> **Somente para uso autorizado.** Execute em ambiente próprio e de testes. A captura de teclas pode acessar dados sensíveis e deve ser utilizada apenas com consentimento explícito.

## Estrutura

```text
keylogger/
├── keylogger.py       # registra eventos em um arquivo local
└── keylogger_email.py # demonstra envio periódico dos dados por e-mail
```

## Pré-requisitos

- Python 3
- Biblioteca `pynput`

```bash
python3 -m pip install pynput
```

## Execução

Não execute em máquinas de terceiros. Para teste local:

```bash
cd keylogger
python3 keylogger.py
```

O script `keylogger_email.py` contém campos de configuração e deve ser revisado antes do uso. Não coloque credenciais reais diretamente no código; prefira variáveis de ambiente ou um cofre de secrets.

## Segurança

- Não utilize o projeto para monitorar pessoas sem autorização
- Não armazene logs com informações pessoais
- Remova os arquivos de registro após os testes
- Pare o processo assim que o teste terminar

## Tecnologias

- Python
- pynput
- smtplib